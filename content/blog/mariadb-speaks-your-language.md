---
title: MariaDB speaks your language
date: 2026-11-30
draft: false
series_name: Beyond SQL
series_part: 2
tags: [mariadb, python, javascript, lang_python, lang_js]
authors:
  - name: Olaf Razzoli
    link: https://github.com/OlafRocket
    image: /images/authors/olaf.png
---
MariaDB has always let you write `LANGUAGE SQL` in `CREATE FUNCTION` and `CREATE PROCEDURE`: a choice with exactly one option. [Part 1](/blog/why-python-in-mariadb/) ended with a promise to give that clause a reason to exist. One thing led to another again, and I ended up with a pluggable interface, because Python might not be the right choice for everyone.

<!--more-->

## A function without a name

With the plugin of the previous post, a Python function is created and called like this:

```sql
SELECT py_create_function('multiply', 'INT', 'x,y', 'result = x * y');
SELECT py_call('multiply', price, quantity) FROM orders;
```

For MariaDB it's a function called `py_call` whose first argument is a string. The server does not know that `multiply` is a Python function name. It cannot check who is allowed to call it, it does not replicate it, and a dump of the database does not contain it.

Ideally, I wanted something that looked like a native function in SQL:

```sql
SELECT multiply(price, quantity) FROM orders;
```

In MariaDB there are essentially two ways to declare a function that feels and looks native and can be added as an extension.

* The function plugins, which I have used to implement the Python extension, have names that are registered when the plugin is installed: one plugin, one name.
* UDFs, that can also be added while the server runs, but each UDF name is bound to a C symbol in a library.

Neither has room for an extension mechanism where MariaDB asks Python whether it knows a function name.

So the function has to come in through the main portal: the parser, and the part of the server that already knows everything about named code, the stored routines.

## The portal

To implement this level of integration, I had to dig my hands into MariaDB itself. The changes to the server source code live in the branch [`lang-ext`](https://github.com/OlafRocket/server/tree/lang-ext) of my fork, and there are four of them.

**An enum with a single value.** MariaDB stores every routine in the system table `mysql.proc`, and that table has had a `language` column all along. It was an ENUM with a single member: SQL. Now it is a text column that holds the name of the language plugin.

**Routines that are not SQL.** Since MariaDB already supports functions and procedures defined with SQL, I have completed the parser implementation to acknowledge languages other than SQL. The server stores the body, and when the routine is called, it hands it to the plugin.

**Dollar quotes.** Writing Python code inside an SQL string is a small torture: every quote in the code has to be escaped, and the code you read is not the code that runs. I have borrowed the inline body definition from PostgreSQL, which solved this long ago with `$$ ... $$`. The text between the dollars is taken as it is, with no escaping, in any `sql_mode`. When the code itself contains `$$`, a tag such as `$py$ ... $py$` comes to the rescue. The command line client knows about this rule too, so a body with semicolons doesn't need a `DELIMITER` dance.

**A new type of plugin.** MariaDB has plugin types for storage engines, authentication, functions and many more. I have humbly added a new one for languages, `MariaDB_LANGUAGE_PLUGIN`. The name of the plugin is the name of the language: the word after `LANGUAGE` in the definition of a routine is looked up among the installed language plugins.

This is what it looks like:

```sql
CREATE FUNCTION multiply(x INT, y INT) RETURNS INT
  LANGUAGE PYTHON DETERMINISTIC NO SQL AS $$
    return x * y
$$;

SELECT multiply(price, quantity) FROM orders;
```

And a procedure, with parameters that travel in both directions:

```sql
CREATE PROCEDURE split_name(IN full VARCHAR(100), OUT first VARCHAR(100),
                            OUT rest VARCHAR(100))
  LANGUAGE PYTHON AS $$
    first, _, rest = full.partition(' ')
$$;

CALL split_name('Ada Lovelace', @first, @rest);
```

The body is the body of a Python function. The parameters are the SQL parameters, under the names of the declaration. `return` gives the result of a function; an `OUT` parameter is simply assigned.

## Draw the line

One important aspect is to decide who does what (separation of concerns, they say). I drew a line where the server keeps everything that is SQL, and the plugin is responsible only for the last mile.

The server keeps:

- the definition, in `mysql.proc`, like any other routine;
- the name and how it is resolved;
- the privileges, the definer and `SQL SECURITY`;
- the types: it converts the arguments to the declared types in the signature before the call and the result after it, under the `sql_mode` the routine was created with;
- the binary log, the replication and the dump support.

The plugin does two things: it compiles a body, and runs it.

That is why the Python side has no say on what happens when `multiply` returns a value too large for an `INT`. The plugin stores what Python returned, and the server applies the rules it would apply to every routine: an error in strict mode, a warning otherwise.

## Two classes

The whole interface is one header file, [`plugin_language.h`](https://github.com/OlafRocket/server/blob/lang-ext/include/mysql/plugin_language.h), under 200 lines with the comments, with two simple classes. This is nearly all of it:

```cpp
class Language_handler
{
public:
  virtual Language_routine *compile(THD *thd,
                                    const Language_routine_def &def)= 0;
};

class Language_routine
{
public:
  virtual bool call_function(THD *thd, const Language_call &call);
  virtual bool call_procedure(THD *thd, const Language_call &call);
};
```

A `Language_handler` is the language; there is one per plugin. `compile()` receives the definition of a routine (name, parameters, return type, and the body as text) and returns a `Language_routine`, the compiled form. The server keeps that object for as long as it needs the routine, and calls it with the arguments already stored in typed fields and a field for the result.

To test the server without Python, the branch contains the simplest and most useless language I could think of. It is called `TEST`: a body is a text, and the function returns it.

```sql
CREATE FUNCTION hello() RETURNS VARCHAR(20) LANGUAGE TEST AS $$hello$$;
SELECT hello();
```

The complete plugin is [136 lines](https://github.com/OlafRocket/server/blob/lang-ext/plugin/lang_test/plugin.cc), licence header included. If you ever wanted to see your favourite language after the word `LANGUAGE`, that file is the place to start.

## Does it really speak your language?

To find out whether the interface is general enough, I wrote a second language against it: [lang_js](https://github.com/OlafRocket/lang_js), JavaScript on the small QuickJS-ng engine.

```sql
CREATE FUNCTION discount(price DECIMAL(10,2), percent INT) RETURNS DECIMAL(10,2)
  LANGUAGE JAVASCRIPT DETERMINISTIC NO SQL AS $$
    const p = Number(price);
    return (p - p * percent / 100).toFixed(2);
$$;

SELECT discount(price, 15) FROM products;
```

Same statements, same catalog, same privileges, another language. The two plugins could hardly be more different inside. Python is one large interpreter shared by all sessions, behind its global lock. JavaScript gets a tiny engine of its own for every routine in every session, with a memory limit, and `KILL` stops a running body. The server does not care.

Writing the second plugin was also an excellent testing ground. It left a list of findings about the interface, and the Python plugin benefited from them.

One more thing: you can load different plugins at the same time, define routines in each of them and mix and match calls in a single SQL query. Python and JavaScript for now, but perhaps Lua and R in the future.

```sql
SELECT multiply(price, quantity), discount(price, 15) FROM orders;
```

## What came for free

As a bonus, because a routine in Python looks like any other routine, a lot of things just worked:

- `GRANT EXECUTE` decides who can call it.
- `SHOW CREATE FUNCTION` and `INFORMATION_SCHEMA.ROUTINES` show it.
- It is written to the binary log and arrives on the replicas.
- `mariadb-dump` saves it, and the restore brings it back.

None of this needed a line of code in the plugins. The function plugin cannot reach the same level of integration.

One thing does not come for free: the replica needs the plugin as well, and for Python the same packages.


## What is still missing

As in the previous post, there is a long list of things that don't work (yet).

**No SQL from the body.** In SQL, a procedure can run a query, but there is not a proper facility to do this in the embedded Python. The `inhost.sql` module can be imported in a body, but is seriously crippled: it runs in a session of its own, without privilege checks, outside the transaction of the caller and outside the binary log. A proper SQL interface on the calling session is the next BIG piece of work.

**No result sets.** A procedure cannot return rows, and there are no functions that return a table.

**Python does not stop.** `KILL` and `max_statement_time` end a Python body only when the code asks whether it should stop. JavaScript does better here, because its engine can be interrupted.

**No aggregates.** The function based plugin can batch in a set of rows using `py_agg`, so I would expect for the tighter integration to offer the same. MariaDB already has `CREATE AGGREGATE FUNCTION` for routines in SQL, but for an external language it is refused for now. That deserves a post of its own.

**No triggers or events.** A *trigger* in Python would see the old and the new row as Python values and could do what SQL is bad at: validate an address, compute an embedding for a text column, notify another system when an order changes. An *event* in Python would turn the scheduler of the server into something that retrains a model every night, without a cron job and without a second machine. Today the closest thing is a trigger written in SQL that calls a Python function: the [Slack demo](/demos/slack-send/) works this way. It is a workaround: every column has to be passed by hand, and the body of the trigger is still SQL. The real thing needs the same piece that procedures are waiting for: SQL from the body.

**Defaults are ignored.** A parameter declared with `DEFAULT` is accepted, but a call that leaves it out passes NULL. It is simple to fix, stay tuned.

**It costs more per call.** The path through the routine layer is longer than the one of `py_call`, and Python sets up its thread state for every call. There is room for optimisations in this area, especially the environment setup. Data transfer has not been really optimised in the routine path, at this point. A larger optimisation possibly bringing in batch transfer would open the doors to many interesting applications in data analysis and machine learning. Indeed, one of the initial goals of the project was to take advantage of the close proximity of data to the consuming algorithm.

**It needs my server.** Last but not least, no MariaDB release has the language plugin type: it exists only in my `lang-ext` branch.

## Where it goes from here

Solving the last point would be a great step forward for the project. The changes are written to be general, with nothing about a specific language in the server. A curated list of PRs could land in the MariaDB repo, sooner or later.

On my side the next stop is aggregates, so the integration will be on par with the function based plugin. Then, the BIG chapter: SQL from inside a routine, queries that run in the session of the caller, see its transaction, respect its privileges and end up in the binary log.

After that come faster data transfer, result sets and an ML-ready API, so that developers who are not AI-savvy can use machine learning models from SQL.

For my own goals, triggers and events can wait, but you are free to help implement them.

I went down this path because I wanted `multiply(3, 4)` in place of `py_call('multiply', 3, 4)`. I ended up with a server that does not mind which language a routine is written in. Python and JavaScript are the first two. Fork it, and have fun implementing yours.
