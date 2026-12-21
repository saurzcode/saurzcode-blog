---
layout: post
title: "Apache Iceberg v4: Vector Columns, Column Files, and the End of Equality Deletes"
date: 2026-12-14
categories: [big-data, Apache-Iceberg, Data-Engineering]
tags: [Apache Iceberg, Iceberg v4, vector type, column files, equality deletes, deletion vectors, table constraints, PyIceberg, lakehouse, data engineering]
description: "Iceberg v4 spec deep dive: vector(E, D) columns, column files, CHECK constraints, root manifests and the end of equality deletes - plus what your writer can do today."
---

## Five Spec Votes in One Week

**Here is a question worth asking before you migrate anything: what actually changed in the Iceberg v4 spec this month, and can your writer use any of it?**

Between December 1 and December 9, 2026, the Apache Iceberg community pushed a run of format v4 changes through votes: a `vector` type for embeddings, "column files" for cheap column-level updates, spec language that forbids writing ORC files, encrypted key metadata in snapshots, and a `_last_updated_time` row lineage column. The December board report to the ASF, posted to the dev list by Ryan Blue on December 9, 2026, lists the same set as landed work: an adaptive metadata tree, column files, table-level CHECK constraints, default value expressions, `_last_updated_timestamp` row metadata, stats-only fields, and the `file` and `vector` types.

So v4 is real now - as a spec. It is not real in your engine. The spec page says it plainly at the top: *"Version 4 is under active development and has not been formally adopted."* No engine can create or commit a v4 table today.

That gap is the interesting part. Let me walk through what v4 actually changes, what it means for the two workloads most data teams are running right now - embeddings and column backfills - and then show you exactly what your writer does when you ask it for v3 or v4 today.

<!--more-->

## What v4 Changes, in the Spec's Own Words

The spec's version list for v4 is short and each item carries real consequences:

- Support for an **adaptive metadata tree**, enabling efficient small commits, column files, and columnar statistics
- Data files and their deletion vector stored in a **combined entry**, removing two-phase planning
- Support for **relative locations** in metadata fields
- **Writing new equality deletes is no longer allowed**
- New data types: **`file`** and **`vector`**
- Support for **table constraints**
- **Default value expressions** for write defaults

Two more decisions came through votes rather than that list: writing ORC files is disallowed in v4 (existing ORC files stay readable), and identifier field IDs are replaced by a `primary-key` constraint.

Read the list again and you can see the theme. v4 is not a feature drop. It is the metadata layer being rebuilt so that a commit stops being an expensive whole-table operation, and the type system being extended so that semi-structured and vector data stop being smuggled in as lists and binaries.

## The Vector Type: Embeddings Get a Home

For anyone storing embeddings in Iceberg - and in 2026 that is most teams running any kind of AI workload - the new type is the headline.

`vector(E, D)` is a fixed-length collection: exactly `D` elements of element type `E`, and every element must be non-null and finite. The spec is strict about the details:

| Element type | Element values |
| --- | --- |
| `int8` | 8-bit signed integers |
| `int16` | 16-bit signed integers |
| `int32` | 32-bit signed integers |
| `int64` | 64-bit signed integers |
| `float16` | 16-bit IEEE 754 floating point |
| `float32` | 32-bit IEEE 754 floating point |
| `float64` | 64-bit IEEE 754 floating point |

The rules that matter in practice:

- Element types exist **only inside a vector**. You cannot declare a field of type `float16`.
- Floating-point elements must be finite. `NaN`, `+Infinity` and `-Infinity` are invalid values.
- **A list is not a vector**, even if every row happens to hold exactly `D` valid values. The spec says so explicitly.
- Vector columns must default to null. You cannot give a vector field a non-null `initial-default` or `write-default`.

That last point is the one to internalise. A vector column has no default, so a writer that omits it writes null, and a required vector field must be supplied on every row. Dimension is part of the type, so a 768-dimension column rejects a 1536-dimension embedding at the schema level instead of at query time.

Why does this matter when `list<float>` already works? Because a list is a promise-free container. Today, every writer, reader and vector index has to guess whether your list is the right length, whether the elements are finite, and whether a null means "no embedding" or "a bug". I will show that gap concretely in a moment.

## Column Files: Backfilling One Column Without Rewriting a Billion Rows

The second big change is column files. The spec defines a column file as *"a file that stores replacement or additional fields for a data file or a leaf manifest file"*, and data manifests in v4 list a data file together with its deletion vectors and column files.

The practical result: a team that backfills one column across a billion-row table writes only that column, not every row again. Feature stores and enrichment pipelines, which add a column, backfill it once, and then leave the table alone for months, are the obvious beneficiaries.

Two constraints worth knowing before you plan around it:

- **Format matching.** The community settled that a column file uses the same format as its base file, which in v4 means Parquet, since v4 allows only Parquet and Avro and ORC writes are disallowed. Mixing formats was raised and deferred; adding a new file format already requires a major version.
- **Lineage bookkeeping.** When column files update rows, `_last_updated_sequence_number` must be set to null for exactly the rows the column files modify and copied for every other live row. That is the kind of rule that looks academic until a reader returns stale rows.

## Equality Deletes Are Out

This is the change I would put in front of every streaming team first.

Format v2 gave us two ways to delete a row: position deletes ("row 5 of file X is gone") and equality deletes ("delete every row where `id = 5`"). Equality deletes are cheap to write and expensive to read, because every scan has to re-open data files and compare values. Streaming upserts produce them by the million.

v4 stops the bleeding at the source: equality delete files *"may be created in v2 and v3 tables only"*. Combined with deletion vectors, that means v4 readers only ever apply position-based deletes, and planning stops paying the reconciliation cost.

This is the same direction as the 1.12 release, which added a Flink maintenance task to convert existing equality deletes into deletion vectors - the mechanics I walked through in [Apache Iceberg 1.12: What's New, What's Breaking, and Why Deletion Vectors Matter](https://saurzcode.in/big-data/apache-iceberg/data-engineering/apache-iceberg-1-12-deletion-vectors/). If your pipeline writes equality deletes today, that post plus this spec change is your migration story: stop producing them, convert what exists, and wait for v4 to make it the only option.

## The Metadata Rebuild Underneath

The rest of v4 is plumbing, but it is the plumbing that decides how fast your commits are.

**Root manifests replace manifest lists.** In v1 through v3, a snapshot points at a manifest list, which points at manifests, which point at data files. Starting in v4, each snapshot has a single root manifest that can reference data files, data manifests and delete manifests in one structure. Fewer files to write per commit, and fewer round trips to plan a scan.

**Data file and deletion vector in one entry.** A file and its deletion vector move into a single manifest entry, which removes the two-phase planning step readers do today.

**Relative paths.** From v4, path fields may be relative and resolve against the table's base location. That makes a table relocatable without rewriting metadata - the thing that currently turns "move this table to another bucket" into a metadata surgery project.

**metadata.json may stop being the source of truth.** This one is a proposal, not a spec change, so treat it as a signal rather than a fact: the dev list is discussing letting the REST catalog response carry table state, with the file in storage acting as a cache, motivated by faster streaming commits and cheaper retries. If it lands, the catalog becomes even more load-bearing than it already is - which is why the [REST catalog protocol](https://saurzcode.in/big-data/apache-iceberg/data-engineering/iceberg-rest-catalog-one-catalog-many-engines/) is worth understanding before you depend on one.

## Constraints, Defaults, and Row Lineage

Three smaller additions that will change how you model tables:

- **Table constraints.** v4 adds `check`, `unique` and `primary-key` constraints. A schema change that removes a constraint-referenced field must be rejected unless the constraint goes in the same change, and type promotion on a `unique` or `primary-key` field must preserve distinctness. Identifier field IDs, the v1-v3 mechanism, are replaced by a `primary-key` constraint and must not be set in a v4 schema.
- **Write defaults as expressions.** Until v4, a `write-default` is a literal. From v4 it can be a value expression, so `current_timestamp()` is legal as a default. Field references are not allowed; the expression must be constant or a function application, and it must produce the field's type. `initial-default` stays a literal.
- **Stats-only fields.** Extra field IDs can carry statistics for derived values, such as bounds for `to_lower_case(name)` or the bucket number of a partition field. Readers must ignore unsupported stats-only types rather than fail.

## What Your Writer Can Actually Do Today

Now the part that matters if you were about to test this. I ran the same table through PyIceberg 0.12.0, created in a local SQL catalog with a file warehouse, asking for format version 2, then 3, then 4. The examples were executed while preparing this article on Python 3.12.

```python
from pyiceberg.catalog.sql import SqlCatalog
from pyiceberg.schema import Schema
from pyiceberg.types import NestedField, LongType, ListType, FloatType, StringType
import pyarrow as pa

schema = Schema(
    NestedField(1, "id", LongType(), required=True),
    NestedField(2, "doc", StringType(), required=False),
    NestedField(3, "embedding", ListType(4, FloatType(), element_required=False), required=False),
)

for fv in ["2", "3", "4"]:
    catalog = SqlCatalog(f"c{fv}", uri=f"sqlite:////tmp/iceberg/cat{fv}.db",
                         warehouse="file:///tmp/iceberg/wh")
    catalog.create_namespace("db")
    try:
        table = catalog.create_table(f"db.docs_{fv}", schema=schema,
                                     properties={"format-version": fv})
        print(fv, "create OK, format-version =", table.metadata.format_version)
    except Exception as e:
        print(fv, "CREATE FAIL:", type(e).__name__, str(e)[:120])
```

The output, verbatim:

```
2 create OK -> 2
3 CREATE FAIL: NotImplementedError Writing V3 is not yet supported, see: https://github.com/apache/iceberg-python/issues/1551
4 CREATE FAIL: ValidationError Unknown format version: 4
```

So: v2 works, v3 is explicitly refused by the Python client, and v4 is not a version it recognises at all. That is the honest state of the world in December 2026, and it lines up with what the community is saying on the dev list - PyIceberg v3 write support is close, and the Java implementation is discussing making v3 the default, which would ripple into any table your Python writer creates through a Java-backed REST catalog.

The v2 table itself behaves fine. I appended three rows with a 3-dimension `list<float>` embedding and got one Parquet data file, and DuckDB 2.0.1 read it straight off the metadata JSON:

```python
import duckdb
con = duckdb.connect()
con.execute("INSTALL iceberg; LOAD iceberg;")
print(con.execute("SELECT * FROM iceberg_scan('/tmp/iceberg/wh/db/docs/metadata/00001-....metadata.json')").fetchall())
```

```
[(1, 'a', [0.10000000149011612, 0.20000000298023224, 0.30000001192092896]),
 (2, 'b', [0.4000000059604645, 0.5, 0.6000000238418579]),
 (3, 'c', [0.699999988079071, 0.800000011920929, 0.8999999761581421])]
```

Note what those floats tell you. The column is `list<float>` and nothing in the table stops the next writer from appending a 4-element list, a null element, or a `NaN`. A `vector(float, 3)` column would have refused all three at write time. That is the whole argument for the type in one line of output.

One gotcha if you reproduce this: PyIceberg checks Arrow schema compatibility strictly, including nullability. My first append failed with a `Mismatch in fields` error because the Arrow field was nullable while the Iceberg field was required. Pass an explicit `pa.schema(...)` with matching nullability.

## What To Do Now

v4 is a spec, not a release, so the useful work today is preparation:

1. **Audit your embedding columns.** If they are `list<float>` or `binary`, document the dimension and the null policy in the table properties now. When `vector(E, D)` arrives, the migration is a schema change instead of an archaeology project.
2. **Stop creating equality deletes.** New streaming pipelines should write position deletes or let the engine convert them. On 1.12 you can run `ConvertEqualityDeletes` on Flink to clean up what exists.
3. **Test v3 before the default changes.** If you write to Iceberg from Python against a Java-based REST catalog, create a v3 table and try an append. If your client refuses, you want to know that before a catalog upgrade makes v3 the default for you.
4. **Watch the Parquet side too.** A native vector type in the table format only helps if the file format agrees on how to store it, and the Parquet project is adding `FINITE_VECTOR` test fixtures for exactly this. Table format and file format have to land together.

The bigger picture: v4 is the version where Iceberg stops treating AI data as an afterthought and stops paying for equality deletes forever. Both changes are the kind you only get to make once per major version, which is why the community is spending a month on votes for them.

What is your migration plan for embeddings in Iceberg - do you keep them in a `list<float>` column with app-level validation, or do you push them out to a separate vector store entirely? Curious how other teams are drawing that line.

## References

- [Apache Iceberg table spec (Version 4 sections)](https://iceberg.apache.org/spec/) - accessed December 14, 2026
- [[REPORT] December board report](https://lists.apache.org/thread/6q63jfxz76jpxxyxp6nls5ggkv55795s), Ryan Blue, Apache Iceberg dev list, December 9, 2026
- [Apache Data Lakehouse Weekly: December 1 to December 9, 2026](https://amdatalakehouse.substack.com/p/apache-data-lakehouse-weekly-december-a40), Alex Merced, December 11, 2026 - vote counts and dates
- [Apache Iceberg 1.12.0 release notes](https://iceberg.apache.org/blog/apache-iceberg-1.12.0-release/)
- [PyIceberg v3 write support tracking issue](https://github.com/apache/iceberg-python/issues/1551)
