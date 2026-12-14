---
layout: post
title: "Polars 2.2: Check These Six Breaking Changes, Then Try SQL Writes and Out-of-Core Joins"
date: 2026-12-07
categories: [big-data, Data-Engineering, Polars]
tags: [Polars, Apache Iceberg, SQL, out-of-core, streaming engine, DataFrame, data engineering]
description: "Polars 2.2 changes str.find, SQL DELETE, mean and sum, and adds SQL writes and spilling joins. Real 2.1 vs 2.2 output for the breaking changes."
---

## A Release Where the Upgrade Notes Matter More Than the Headline

**Polars 2.2 has a headline feature, out-of-core joins. The part that can break your pipeline is the short list at the top of the release post.**

Polars 2.2 was released on November 24, 2026. The [announcement](https://pola.rs/posts/polars-2-2/) leads with a section called "Before you upgrade", which lists six behavior changes. Then it covers out-of-core joins, a much larger SQL surface that can now change tables, Iceberg writes from SQL, and `scan_database`.

I did something simple for this post. I installed Polars 2.1.0 and 2.2.0 side by side and ran the same small script on both. Every before and after output below is real output from those two versions. Where a claim comes only from the release notes, the text says so.

<!--more-->

If you also work with Iceberg tables, my posts on the [Iceberg REST catalog across Spark, Trino, Flink and PyIceberg](https://saurzcode.in/big-data/apache-iceberg/data-engineering/iceberg-rest-catalog-one-catalog-many-engines/) and [Iceberg 1.12 deletion vectors](https://saurzcode.in/big-data/apache-iceberg/data-engineering/apache-iceberg-1-12-deletion-vectors/) give the background for the Iceberg section.

## Test Setup

Polars 2.2.0 requires Python 3.11 or newer. On my Python 3.10 machine, `pip` reported that 2.1.0 and 2.2.0 were ignored for that reason and offered only 2.0.0, so check `python --version` first. I used `uv` to create two Python 3.12 virtual environments:

```bash
uv venv -p 3.12 v21 && uv pip install -p v21/bin/python polars==2.1.0
uv venv -p 3.12 v22 && uv pip install -p v22/bin/python polars==2.2.0
```

## The Six Breaking Changes, Run on Both Versions

This script checks the changes that are easy to reproduce in a few lines. The `DELETE` and SQL integer type changes are at the end.

```python
import polars as pl, datetime

print(pl.__version__)

# 1. str.find now returns character offsets, not byte offsets
print("str.find", pl.Series(["héllo"]).str.find("l").to_list())

# 2. function arguments such as head(n) must be scalar at plan time
df = pl.DataFrame({"a": [1, 2, 3], "n": [1, 1, 1]})
try:
    print("head", df.select(pl.col("a").head(pl.col("n").head(1))).to_series().to_list())
except Exception as e:
    print("head ERR", type(e).__name__)

# 3. mean on a String Series
try:
    print("mean", pl.Series(["a", "b"]).mean())
except Exception as e:
    print("mean ERR", type(e).__name__)

# 4. sum of a Date column inside group_by
try:
    out = pl.DataFrame({"g": [1, 1], "d": [datetime.date(2026, 1, 1)] * 2})
    print("sum", out.group_by("g").agg(pl.col("d").sum()).to_dicts())
except Exception as e:
    print("sum ERR", type(e).__name__)

# 5. extra keys in from_dicts after infer_schema_length
try:
    print("from_dicts", pl.from_dicts([{"a": 1}, {"a": 2, "b": 3}], infer_schema_length=1).columns)
except Exception as e:
    print("from_dicts ERR", type(e).__name__)

# 6. SQL DELETE on a registered table, and the dtype of SQL length()
ctx = pl.SQLContext(orders=pl.DataFrame({"id": [1, 2, 3]}), eager=True)
ctx.execute("DELETE FROM orders WHERE id = 2")
print("rows after DELETE", ctx.execute("SELECT count(*) AS c FROM orders").item())
print("sql length dtype", ctx.execute("SELECT length('abc') AS l").schema)
```

Output on Polars 2.1.0:

```
2.1.0
str.find [3]
head [1]
mean None
sum [{'g': 1, 'd': None}]
from_dicts ['a']
rows after DELETE 3
sql length dtype Schema({'l': UInt32})
```

Output on Polars 2.2.0:

```
2.2.0
str.find [2]
head ERR ShapeError
mean ERR InvalidOperationError
sum ERR InvalidOperationError
from_dicts ERR ComputeError
rows after DELETE 2
sql length dtype Schema({'l': Int64})
```

Read these as a checklist for your own code:

- **`str.find` (#31026).** `"héllo"` has the letter `l` at character position 2 and byte position 3, because `é` takes two bytes. 2.1 returned 3, 2.2 returns 2. If you used the result to slice bytes, switch to the new `bin.find`. On 2.2.0, `pl.Series(["héllo".encode()]).bin.find(b"l")` returned `[3]`.
- **Scalar arguments (#30914).** An expression argument like the `n` in `head(n)` must now be a scalar when the query is planned. The error message points you to `.first()` or `.item()`, and `.first()` returned `[1]` in my run.
- **`mean`, `median`, `sum` (#30942).** What used to be a silent `None` is now an error. This one is good news for correctness, and bad news for a pipeline that was quietly producing nulls. The `sum` of a `Date` column in a `group_by` is the example from the release notes, and it raised on 2.2.0.
- **`from_dicts` (#30243).** Extra keys beyond `infer_schema_length` used to be dropped silently. Now they raise. Increase `infer_schema_length` or pass a `schema`. With `infer_schema_length=None`, 2.2.0 returned both columns, with `b` null in the first row.
- **SQL `DELETE` (#30869).** On 2.1.0 the registered table still had 3 rows after `DELETE`. On 2.2.0 it has 2. Any code that relied on the old behavior for "what-if" deletes will now change the table for real.
- **SQL integer types (#30493).** `length` and similar SQL functions return `Int64` now, not `UInt32` or `Int32`. If you write the result to a typed sink, check the schema.

## SQL That Changes Tables

Per the release notes, tables registered in a `SQLContext` can now be changed with `INSERT`, `UPDATE`, `DELETE` and `COPY`. This ran on Polars 2.2.0:

```python
import polars as pl

ctx = pl.SQLContext(
    orders=pl.DataFrame({"id": [1, 2, 3], "amt": [10, 20, 30], "st": ["new", "new", "old"]}),
    eager=True,
)
ctx.execute("INSERT INTO orders VALUES (4, 40, 'new')")
ctx.execute("UPDATE orders SET st = 'done' WHERE id = 1")
ctx.execute("DELETE FROM orders WHERE id = 2")
print(ctx.execute("SELECT * FROM orders ORDER BY id"))

# query parameters (#30840) and new aggregate functions (#30763)
print(ctx.execute("SELECT * FROM orders WHERE amt > $min", params={"min": 15}))
print(ctx.execute("SELECT max_by(id, amt) AS m, count_if(amt > 15) AS c, bool_and(amt > 5) AS b FROM orders"))
```

Real output of the final `SELECT` (the other two results are described below it):

```
shape: (3, 3)
┌─────┬─────┬──────┐
│ id  ┆ amt ┆ st   │
╞═════╪═════╪══════╡
│ 1   ┆ 10  ┆ done │
│ 3   ┆ 30  ┆ old  │
│ 4   ┆ 40  ┆ new  │
└─────┴─────┴──────┘
```

The `$min` query returned rows 3 and 4. The aggregate query returned `m=4`, `c=2` and `b=true`.

The release notes also list `PIVOT`, `UNPIVOT`, `POSITIONAL JOIN`, SQL macros, `CREATE VIEW` and `LATERAL`. I did not run those, so I am not vouching for them here.

One safety flag from the release notes (#30825): `SQLContext(allow_file_reads=False)` turns off reading files from SQL. If you let users or an LLM send SQL into a `SQLContext`, set it.

## Iceberg From SQL

Polars 2.1 could attach an Iceberg catalog to a `SQLContext` and create and drop tables. The 2.2 notes add `INSERT INTO`, `INSERT OVERWRITE`, `UPDATE`, `DELETE`, `MERGE INTO`, `ALTER TABLE`, time travel, branches, metadata tables and `CALL rewrite_data_files`. In the source, `register_catalog` is documented as **unstable**, so it may change without counting as a breaking change.

I tested the basics against a local PyIceberg 0.12.0 `SqlCatalog` backed by SQLite, with a local filesystem warehouse. `pyarrow` has to be installed for these paths to work:

```python
import polars as pl, tempfile
from pyiceberg.catalog.sql import SqlCatalog

wh = tempfile.mkdtemp()
cat = SqlCatalog("lake", uri=f"sqlite:///{wh}/c.db", warehouse=f"file://{wh}")
cat.create_namespace("ns")

ctx = pl.SQLContext(eager=True)
ctx.register_catalog("lake", cat)

ctx.execute("CREATE TABLE lake.ns.t (id BIGINT, amt BIGINT, st VARCHAR)")
ctx.execute("INSERT INTO lake.ns.t VALUES (1,10,'new'),(2,20,'new'),(3,30,'old')")
ctx.execute("UPDATE lake.ns.t SET st = 'done' WHERE id = 1")
ctx.execute("DELETE FROM lake.ns.t WHERE id = 2")
print(ctx.execute("SELECT * FROM lake.ns.t ORDER BY id"))
print(ctx.execute("SELECT snapshot_id, operation FROM lake.ns.t$snapshots"))
```

After the delete, the table had rows 1 (`done`) and 3 (`old`). The metadata table showed three snapshots with operations `append`, `overwrite` and `overwrite`. PyIceberg, reading the same table directly, also saw 3 snapshots and 2 rows.

Two things to take from that. First, `UPDATE` and `DELETE` produced `overwrite` snapshots, which is consistent with rewriting data files instead of writing delete files. I only looked at the operation names, not at the files on disk, so I will not claim more than that. Second, Polars printed a warning that scan planning with the optional `polars_iceberg` package would be faster, and fell back to PyIceberg.

What I did not test: REST catalogs, S3, `MERGE INTO`, partition evolution, branches and `rewrite_data_files`.

## Out-of-Core Joins: What I Could and Could Not Show

The release notes say that when the build side of a streaming equi-join does not fit in the memory budget, the join splits it into partitions by key hash, keeps what fits in memory and spills the rest to disk (#30679). In 2.1, the group-by learned to spill. Joins follow in 2.2.

This is the join I ran, 20 million rows on each side, on the streaming engine:

```python
import polars as pl

n = 20_000_000
l = pl.LazyFrame({"k": pl.int_range(0, n, eager=True).shuffle(seed=1),
                  "v": pl.int_range(0, n, eager=True)})
r = pl.LazyFrame({"k": pl.int_range(0, n, eager=True),
                  "w": pl.int_range(0, n, eager=True) * 2})

q = l.join(r, on="k").select(pl.len(), pl.col("w").sum())
print(q.collect(engine="streaming").to_dicts())
```

The result was the same on 2.1.0 and 2.2.0: `[{'len': 20000000, 'w': 399999980000000}]`. The sandbox had about 2 GB of RAM, and this join fit in memory by default, so nothing spilled.

To force spilling I set a small memory budget. The `POLARS_OOC_MEMORY_BUDGET_MB`, `POLARS_VERBOSE` and `POLARS_OOC_LOG_METRICS` names are strings that I found in the installed 2.2.0 binary, **not** in the release notes. I could not find them in the config reference, so treat them as internal and likely to change:

```bash
POLARS_OOC_MEMORY_BUDGET_MB=600 POLARS_VERBOSE=1 POLARS_OOC_LOG_METRICS=1 python join.py
```

With a 600 MB budget the verbose log showed spill statistics for the equi-join stages, for example 58.7 MB written and 89.8 MB read in one stage and 91.9 MB written and read in another. The result was unchanged. What I did **not** do is measure peak memory cleanly: the script builds its inputs in the same process, so the process peak (about 1.3 GB) says little about the join alone. I also ran each case once, so I will not publish a timing comparison.

The takeaway is narrow: with a budget set, the 2.2.0 streaming join wrote partitions to disk and still returned the correct answer. Whether it lets you join tables larger than your RAM on your own data is a test you should run on your own hardware.

## What to Do With This

- **Before you upgrade, grep for the six changes.** Search your code for `str.find`, `from_dicts`, `.mean()` on non-numeric columns and `DELETE FROM` in SQL strings. Run your test suite on 2.2 with warnings as errors.
- **Pin the Python version.** Polars 2.2 needs Python 3.11 or newer. On older Pythons, pip skips 2.2 and offers an older release.
- **Try SQL writes on throwaway tables first.** They are convenient for notebooks and tests. `register_catalog` is flagged unstable, so do not build production jobs on it yet.
- **If you expose SQL to users or agents, set `allow_file_reads=False`.**
- **Test out-of-core joins with your own data and budget.** The feature is real in my run. How well it scales is something this article did not measure.

If you already run Polars next to Iceberg or DuckDB, which of the six changes would have bitten you first? I would like to hear what a real pipeline looks like after the upgrade.

## References

- [Announcing Polars 2.2](https://pola.rs/posts/polars-2-2/) (November 24, 2026)
- [Python Polars 2.2.0 release notes on GitHub](https://github.com/pola-rs/polars/releases/tag/py-2.2.0)
