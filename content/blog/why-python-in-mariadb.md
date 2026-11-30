---
title: Why I put Python inside MariaDB
date: 2026-11-29
draft: false
series_name: Beyond SQL
series_part: 1
tags: [mariadb, python, lang_python]
authors:
  - name: Olaf Razzoli
    link: https://github.com/OlafRocket
    image: /images/authors/olaf.png
---
I set out to write a handful of analysis functions for MariaDB as a way to learn about extensions. One thing led to another, and I ended up with Python inside the server.

<!--more-->

## A few free months: how to avoid the void

More than a year ago I suddenly found myself with some free time on my hands. It was not a choice, but I decided to make the most out of it. For a new project, I wanted something different from the technology I was working with every day.

Thinking about a project, I wanted something interesting to build, and also useful to someone other than me. This is often what drives me: a toy that only I would ever run, or a pure R&D project, soon becomes boring.

Around that time the `VECTOR` column type, the vector indexes and the distance functions started to surface in MariaDB. I began to wonder what it would take to use machine learning from MariaDB itself, without shipping the data back and forth to a separate process.

To break the ice, starting with data analysis felt natural. The analysis side of MariaDB is a bit thin: `AVG`, `STDDEV` and `VARIANCE` are there, but not much beyond them. I wanted more: regressions and correlations. And then, functions over several variables at once: a regression on many columns, a clustering, a prediction from a trained model.

The two ideas fitted together nicely: analysis functions first, machine learning on top. So I started where anyone would: writing UDFs.

## A function is not enough

Quite soon, I found that UDFs target a limited scope compared to what I was envisioning. The narrow space of a function signature is not a good place to define a model and its use: where does it come from? Where does it live? How are the hyperparameters configured? How long should it stay in memory?

Each answer meant another function, another parameter, another convention. I looked at how others had solved it, and PostgresML is a
good example of where this road leads. `pgml.train()` takes a project name, a task, a relation, a target column, an algorithm name and a JSON
document of hyperparameters; `pgml.predict()` takes the project name and the features. It works, but when I looked at it closely I realised what it really is: a small language, written in strings and JSON and passed through SQL function calls, with its own vocabulary, its own rules and its own lifecycle for models.

I was designing a similar language for MariaDB, reinventing the wheel with my own opinions. And after inventing it, I would have to document it, extend it with every new algorithm, and explain to every user why their favourite option was missing.

## Hello world in your favourite language

The language I was about to invent already exists, and for me it is called Python.

Data analysis and machine learning already happen in Python: numpy, pandas and scikit-learn are what people use and what they know. A model is just a Python object, preprocessing is a few lines of code, and nobody has to learn a new vocabulary to use them.

So the question became a different one: how do I let Python run where the data already is?

## A few generations later

The answer turned into lang_python, a MariaDB plugin that embeds CPython 3.14 and numpy in the server process. It started small, with
Python expressions inline in a query:

```sql
SELECT py_eval('args[0] * args[1]', 'DOUBLE', price, quantity)
FROM orders;
```

The scope of `py_eval` is obviously limited: you cannot write a large piece of code inline. Still, it can be very useful. It is not fast, because the expression is compiled again for every row, but for a small one-off calculation it is simple and readable.

For longer code there is a companion function: `py_exec`, which runs a whole block of Python. And for code you want to keep, or for more complex tasks, functions can be stored in a table under a name with `py_create_function`, and called with `py_call`.
For example, sending a message (email, logging events, even SMS texts) is a short call to a function that can hold much longer code.

## Nothing is free, but sharing helps

Python inside the server has its price, and I measured it. A scalar Python call costs about 0.55 µs per row; native SQL costs about 0.13 µs, so Python costs four times more. There is still room for improvement: after all, this is still an alpha version.
Time is consumed at the interface: packing and unpacking parameters and creating Python objects. Working with larger batches of data dilutes the time spent at the interface.

The part I was really after came next: aggregates. Thanks to the work done in MariaDB 13.3, aggregate functions are now first-class citizens in the plugin world. `py_agg` hands a whole group of rows to Python as numpy arrays, one array per column, with one call per group instead of one per row. The regression on several variables I had wanted at the very beginning became a few lines of numpy:

```sql
SELECT py_create_function('ols', 'VARCHAR', 'y,x1,x2', '
import numpy as np
X = np.column_stack([np.ones_like(x1), x1, x2])
coef, *_ = np.linalg.lstsq(X, y, rcond=None)
result = ",".join(f"{c:.4f}" for c in coef)
');

SELECT region, py_agg('ols', sales, price, ad_spend)
FROM weekly GROUP BY region;
```

The same function works as a window function with `OVER (...)`. And the vector columns that started it all arrive in Python as numpy
arrays, ready for a model.

## Hello Iris

If you ever read about ML, you have probably met Iris, the classic beginner's machine learning dataset published by the statistician Ronald Fisher in 1936.

It has 150 rows, one per flower: four measurements in centimetres and the species, one of three kinds of iris. The task is to predict the species from the four numbers. It is the "Hello, world" of machine learning, so it is a good first test for the questions I asked earlier: where does the model come from, where does it live, and when is it loaded?

The model comes from outside. I trained a small classifier with scikit-learn on my laptop and exported it to ONNX, a standard file format for models. The whole file is 554 bytes. And it lives where everything else lives in a database: in a table.

```sql
CREATE TABLE models (
    name VARCHAR(64) NOT NULL,
    model MEDIUMBLOB NOT NULL,
    PRIMARY KEY (name)
);

INSERT INTO models (name, model) VALUES ('iris', x'0808120873...');
```

Loading it is a query. The function behind it is a few lines of Python that hand the bytes of the column to ONNX Runtime and keep the result in memory, under the name of the model:

```sql
SELECT py_call('example_onnx_load', name, model) AS loaded
    FROM models WHERE name = 'iris';
```

From here on, a prediction is an ordinary SQL value. It can be selected, compared and filtered like any column. This query lists the flowers that the model gets wrong:

```sql
SELECT id, species,
       py_call('example_onnx_predict', 'iris',
               sepal_len, sepal_wid, petal_len, petal_wid) AS predicted
    FROM iris
    HAVING predicted <> species;
```

```
+-----+------------+------------+
| id  | species    | predicted  |
+-----+------------+------------+
|  71 | versicolor | virginica  |
|  78 | versicolor | virginica  |
|  84 | versicolor | virginica  |
| 107 | virginica  | versicolor |
+-----+------------+------------+
```

That is one call of the model per row. With `py_agg`, a whole group goes through the model in a single call, and `GROUP BY` decides what a group is:

```sql
SELECT species, COUNT(*) AS flowers,
       py_agg('example_onnx_accuracy', 'iris',
              sepal_len, sepal_wid, petal_len, petal_wid, species) AS accuracy
    FROM iris GROUP BY species;
```

```
+------------+---------+----------+
| species    | flowers | accuracy |
+------------+---------+----------+
| setosa     |      50 |        1 |
| versicolor |      50 |     0.94 |
| virginica  |      50 |     0.98 |
+------------+---------+----------+
```

The function behind that query is the whole "machine learning API" of the example:

```python
x = numpy.column_stack([sepal_len, sepal_wid, petal_len, petal_wid])
x = x.astype(numpy.float32)
label = session.run(["label"], {"input": x})[0]
result = float((label == species).mean())
```

Four columns become a matrix, the matrix goes through the model, and the answer is compared with the known species. No `train()`, no `predict()`, no JSON of options: just Python that anyone who has used numpy can read and change.

Nobody needs to classify flowers in a database, of course. But replace the 554 bytes with a fraud score or a demand forecast, and the queries stay the same. The complete example, with the script that trained the model, is in the repository: [examples/onnx_iris](https://github.com/OlafRocket/mariadb-lang-python/blob/main/examples/onnx_iris).


## Drawbacks

Running Python in the server process also means taking care of memory, threads, and code that misbehaves. It would be dishonest to show only the nice queries, so here is what I know is wrong or missing today.

**There is no sandbox.** Python code runs inside the server process, with the rights of the server: it can read files, open network connections, and do anything else the server user can do. Whoever is allowed to call the functions is allowed to run arbitrary code.

**A crash is the server's crash.** The interpreter and every C extension it loads share the address space of the database. A segmentation fault in a Python package does not end the session of one client: it takes the whole server down.

**One lock for everybody.** Python has its famous global interpreter lock, and all sessions share one interpreter. SQL runs in parallel, but the Python part of every query passes through that single lock. I measured it: a query that calls Python once per row processes 1.3 million rows per second in one session, and with eight sessions the total drops to about 0.22 million. Batches suffer much less, because they take the lock once per group.

**Code that does not stop.** For the same reason, an endless loop in one session stalls the Python of all the others. `KILL` only works if the Python code cooperates and asks from time to time whether it should stop.

**Memory is nobody's and everybody's.** There is no limit on what Python allocates, and what one session leaves in memory is visible to all the others. The Iris example uses this on purpose, to keep the loaded model. It also means that the model is gone after a restart and has to be loaded again.

**It is a moving target.** The full version needs MariaDB 13.3, which is itself an alpha. Functions created with `py_create_function` are not replicated, and packages are installed with pip into the one interpreter that everybody shares.

Some of them are the reason the project exists: I wanted to find out where the limits are. Each one deserves a post of its own.

## Where it goes from here

The project lives in two versions, both in the same repository, [mariadb-lang-python](https://github.com/OlafRocket/mariadb-lang-python).

The first is version 0.5, in the branch [`0.5`](https://github.com/OlafRocket/mariadb-lang-python/tree/0.5). It runs on MariaDB 12.3, the current long term release, and it is a pure plugin: it uses only the plugin interfaces of an unmodified server, and it is installed like any other plugin. It has the inline code and the named functions, so `py_eval`, `py_exec` and `py_call` are all there.

One part of it is switched off unless you ask for it when you build: `inhost.sql`. It is a module that lets Python code run SQL on the very server it is running in, with no client and no network in between. It is powerful and tempting, but it has to be used carefully, because a query that starts another query inside the same server raises questions about locks, transactions and privileges that do not have simple answers. It will be the subject of a post of its own.

Without it, version 0.5 is a legitimate plugin. It is still an alpha, but its drawbacks are the manageable ones of the list above: you decide who can connect to the server, and you know that the Python code shares one interpreter.

The second version is the main branch, for MariaDB 13.3. It adds what a plugin cannot do on 12.3: aggregate and window functions written in Python. That is where `py_agg` lives, and with it the batches of rows as numpy arrays and the second half of the Iris example. MariaDB 13.3 is itself an alpha, so this is the version for experiments, and the one where the next steps happen.

Next stop, integration: teaching MariaDB's `CREATE FUNCTION` and `CREATE PROCEDURE` to accept something other than SQL, and adding a new type of plugin. That is part 2: [MariaDB speaks your language](/blog/mariadb-speaks-your-language/).

I started out wanting a handful of analysis functions. In the end I didn't write any: with Python in the server, anyone can write their own!
