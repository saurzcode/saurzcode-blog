---
layout: post
title: "Anatomy of a Parquet File: Row Groups, Pages and the Footer That Does the Skipping"
date: 2026-12-16
categories: [big-data, Apache-Parquet, Data-Engineering]
tags: [Apache Parquet, Parquet internals, predicate pushdown, row groups, pyarrow, file formats, lakehouse, data engineering]
description: "Row groups, column chunks, pages and the footer: how Parquet readers skip data with statistics, encodings and predicate pushdown. With pyarrow demos."
---

## Parquet Is Fast Because It Refuses to Read Your File

**Parquet's reputation rests on being columnar, but columnar storage alone does not explain the speed. The real trick is refusal: a good Parquet reader opens your file, reads a few kilobytes of metadata at the end, and then declines to touch most of the bytes. This post walks the file from its first four bytes to its last, so you can see exactly what the reader is refusing, and why your layout choices decide how much it can refuse.**

This is the first post in a series, *Inside the Formats Your Lakehouse Runs On*, covering the file formats (Parquet, ORC, Avro, Arrow, CSV, JSON, Protobuf) and table formats (Iceberg, Delta Lake, Hudi) behind every Spark, Flink and DuckDB query you run. Each post pairs the spec with a runnable demo and an interactive explorer.

Every number below comes from a sample file generated while preparing this article (200,000 synthetic orders, pyarrow 26.0.1 on Python 3.12, deterministic seed). They are computed-from-sample figures that you can regenerate, not benchmarks. Format claims are checked against the Apache Parquet format specification; sources are at the end.

<!--more-->

<!-- TODO: replace the placeholder href with the Format Anatomy Explorer share URL once Saurabh approves sharing. Jekyll/kramdown passes raw HTML, so an iframe embed of the standalone-HTML export is also feasible. -->
<div class="explorer-box">
<strong>See it interactively:</strong> click through the Parquet byte layout, row groups and the predicate-pushdown simulator (sorted vs unsorted) in the <a href="TODO-EXPLORER-SHARE-URL">Format Anatomy Explorer</a>.
</div>

## Magic Bytes and the Footer-First Read

A Parquet file starts and ends with the same four ASCII bytes: `PAR1`. Between them sits the data; at the end sits the part that matters most:

```text
4-byte magic "PAR1"
<row group 0: one column chunk per column>
<row group 1: one column chunk per column>
...
FileMetaData (Thrift compact protocol)
4-byte length of FileMetaData (little endian)
4-byte magic "PAR1"
```

The metadata is written *after* the data on purpose: a writer can stream row groups out in a single pass and only at the end write down where everything landed. The reader inverts this. It seeks to the last 8 bytes, reads the footer length, checks the magic, loads the `FileMetaData`, and from that moment knows the schema, every row group's location, and — critically — statistics for every column chunk. Only then does it fetch data, and only the chunks it still needs.

That footer is small. In our sample file (200,000 rows, 5 columns, 8 row groups), the serialized footer is **5,058 bytes** for a 2.99 MB file. For a 512 MB lakehouse file with the same shape, the footer grows with row-groups × columns, not with rows — a few tens of kilobytes deciding the fate of hundreds of megabytes.

## Row Groups, Column Chunks, Pages

Three nested levels, each solving a different problem:

- A **row group** is a horizontal slice of rows — say 25,000 rows in our demo, typically 128 MB to 1 GB uncompressed in production. It is the unit of parallelism (one reader task per row group is the common pattern) and the unit of coarse skipping.
- A **column chunk** is one column's values inside one row group, stored contiguously. A query projecting 2 of 40 columns reads 2 chunks per row group and ignores the other 38. That is projection pushdown, and it needs no statistics at all.
- A **page** is the unit of encoding and compression inside a chunk: an optional dictionary page first, then data pages of roughly 1 MB. Each page carries a Thrift `PageHeader` with its value count, encoding and statistics.

Nested and optional fields are flattened into leaf columns using the Dremel encoding: every value travels with definition and repetition levels that record how deep the nulls and lists go. You rarely see the levels, but they are why Parquet handles `STRUCT` and `LIST` without giving up columnar storage.

Here is what the footer of our sample actually says. The demo writes 200,000 orders (`order_id`, `order_date`, `city`, `status`, `amount`) sorted by `order_date`, 25,000 rows per row group:

```python
import pyarrow.parquet as pq

pf = pq.ParquetFile("orders_sorted.parquet")
md = pf.metadata
print(f"rows={md.num_rows:,} row_groups={md.num_row_groups} "
      f"created_by={md.created_by!r} footer_bytes={md.serialized_size:,}")

rg = md.row_group(5)
print(f"Row group 5: {rg.num_rows:,} rows, total_byte_size={rg.total_byte_size:,}")
for c in range(rg.num_columns):
    col = rg.column(c)
    st = col.statistics
    print(f"  {col.path_in_schema:<12} codec={col.compression:<7} "
          f"encodings={col.encodings} compressed={col.total_compressed_size:,} "
          f"min={st.min} max={st.max} nulls={st.null_count}")
```

```text
rows=200,000 row_groups=8 created_by='parquet-cpp-arrow version 26.0.1' footer_bytes=5,058
Row group 5: 25,000 rows, total_byte_size=510,926
  order_id     codec=SNAPPY  encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY') compressed=167,423 min=1000010 max=1199997 nulls=0
  order_date   codec=SNAPPY  encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY') compressed=800 min=2025-04-01 max=2025-07-02 nulls=0
  city         codec=SNAPPY  encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY') compressed=9,641 min=Ahmedabad max=Pune nulls=0
  status       codec=SNAPPY  encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY') compressed=9,554 min=cancelled max=shipped nulls=0
  amount       codec=SNAPPY  encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY') compressed=185,979 min=99.1 max=14998.49 nulls=275
```

Read that output the way a query engine does. The `order_date` chunk for 25,000 rows is **800 bytes** — dictionary plus run-length encoding turns a sorted date column into almost nothing. The `amount` chunk, high-cardinality floats with 275 nulls, costs 185,979 bytes. Same row group, same row count, 232× difference in size. Columnar storage is not one compression story; it is one story per column.

## Encodings That Matter

Encoding happens before compression, per page, and the footer records which encodings each chunk used. Four carry most of the weight:

- **PLAIN** — values written as-is. The baseline everything else beats, and the fallback when nothing smarter applies.
- **RLE_DICTIONARY** — build a dictionary page of distinct values, then store each value as a small integer index, run-length/bit-packed. Devastatingly effective on low-cardinality columns. In the demo, the `city` chunk (8 distinct values) is 9,643 bytes with dictionary encoding and **63,048 bytes without it** — 6.5× larger, same data, same Snappy codec:

```text
orders_sorted: city chunk compressed=9,643 bytes, encodings=('PLAIN', 'RLE', 'RLE_DICTIONARY')
orders_sorted_nodict: city chunk compressed=63,048 bytes, encodings=('RLE', 'PLAIN')
```

- **RLE / bit-packing hybrid** — runs and packed integers; also how definition/repetition levels are stored.
- **DELTA encodings** — `DELTA_BINARY_PACKED` for sorted or slowly-changing integers, `DELTA_LENGTH_BYTE_ARRAY` and `DELTA_BYTE_ARRAY` for strings with shared prefixes. Our sorted `order_date` chunk is small partly because sorted dates delta-encode beautifully; writer support varies (parquet-java gates delta encodings behind format version 2), so check what your writer actually emitted — the footer tells you.

Compression then runs on the encoded page. On the same sorted sample, Snappy produces 2,992,739 bytes and ZSTD 2,081,204 bytes — about 30% smaller, paid for with more CPU on write and read. Neither number is a law; both are computed from this sample. The durable rule is to pick the codec per workload (hot scan paths vs cold storage), not per habit.

## Statistics and Predicate Pushdown

Every column chunk's metadata carries statistics: `min`, `max`, `null_count` (and optionally `distinct_count`, which many writers skip). Predicate pushdown is the reader comparing your filter against those bounds before fetching a single page:

- If the filter range cannot overlap `[min, max]`, the whole chunk — and if every chunk's predicate fails, the whole row group — is skipped.
- If it overlaps, the chunk is read and rows are filtered after decoding. Statistics can only prove absence, never presence.

Which means pushdown power is a property of your *layout*, not the format. The demo makes this concrete. Same 200,000 rows, same filter (`order_date` in June 2025), two files: one sorted by `order_date`, one shuffled:

```python
import os
from datetime import date
import pyarrow.parquet as pq

lo, hi = date(2025, 6, 1), date(2025, 6, 30)
for name in ["orders_sorted", "orders_shuffled"]:
    pf = pq.ParquetFile(f"{name}.parquet")
    md = pf.metadata
    keep, bytes_read = [], 0
    for g in range(md.num_row_groups):
        rg = md.row_group(g)
        st = rg.column(1).statistics  # order_date
        if st.min <= hi and st.max >= lo:
            keep.append(g)
            bytes_read += sum(rg.column(c).total_compressed_size
                              for c in range(rg.num_columns))
    table = pq.read_table(f"{name}.parquet",
                          filters=[("order_date", ">=", lo),
                                   ("order_date", "<=", hi)])
    size = os.path.getsize(f"{name}.parquet")
    print(f"{name}: file={size:,} bytes | row groups read "
          f"{len(keep)}/{md.num_row_groups} {keep} | footer-implied bytes "
          f"for kept groups={bytes_read:,} ({bytes_read / size:.1%} of file) "
          f"| rows returned={table.num_rows:,}")
```

```text
orders_sorted: file=2,992,739 bytes | row groups read 1/8 [5] | footer-implied bytes for kept groups=373,397 (12.5% of file) | rows returned=8,221
orders_shuffled: file=3,243,387 bytes | row groups read 8/8 [0, 1, 2, 3, 4, 5, 6, 7] | footer-implied bytes for kept groups=3,238,301 (99.8% of file) | rows returned=8,221
```

Identical rows returned; 8× difference in bytes touched. In the shuffled file every row group's date range spans the full two years, so min/max can prove nothing and the reader dutifully reads everything. Sorting (or clustering, or Z-ordering) by your dominant filter column is not an optimisation you add later — it is the difference between pushdown existing and not existing. Two honest caveats: the byte counts here are footer-implied (compressed sizes of the kept groups' chunks), not measured I/O; and writers may truncate long string bounds in statistics, which widens ranges and weakens skipping without ever making it wrong.

## Bloom Filters and Page Indexes: Skipping Below the Row Group

Row-group statistics are coarse. Two optional structures refine the refusal:

**Page indexes.** Page headers always carried per-page statistics, but a reader could only reach page 4's header by wading through pages 1–3. The page index hoists that information out of the data area into two structures stored near the footer, with their offsets recorded in the chunk metadata. The **ColumnIndex** holds per-page min/max values, null counts and a `boundary_order` flag (whether page ranges ascend, descend, or are unordered — ascending ranges allow binary search). The **OffsetIndex** holds each page's file offset, compressed size and first row index. Together they let a reader skip *pages* inside a chunk it decided to open. In the demo, writing the page index cost **1,270 extra bytes** on a 2.99 MB file (pyarrow: `write_page_index=True`) — cheap insurance, but only useful if your reader consults it and your data is clustered enough for page ranges to be selective.

**Bloom filters.** Min/max is useless for high-cardinality equality filters: `order_id = 1048576` overlaps every row group's range. Parquet's answer is an optional split-block bloom filter per column chunk — 32-byte blocks of eight 32-bit words, hashed with XXH64 over the value's PLAIN encoding, stored at `bloom_filter_offset` in the chunk metadata so a reader can test membership without touching data pages. At roughly 10.5 bits per distinct value the design false-positive rate is about 1%. In the demo, a bloom filter on `order_id` (false-positive probability 0.01) added **262,352 bytes** across 8 row groups — about 8.8% of file size. That is the trade in plain sight: bloom filters earn their bytes on point-lookup columns (IDs, user keys) and waste them on columns you only range-scan.

## Tuning Row-Group and Page Size Without Superstition

- **Row-group size** trades pruning granularity and parallelism against footer size and writer memory. Too small: the footer and per-group overhead grow, and scan tasks multiply. Too large: one filter match drags in a gigabyte. The common lakehouse guidance of 128 MB–1 GB row groups exists because object-store reads amortise well at that size; our 25,000-row groups (~511 KB uncompressed) are demo-sized, not production-sized. Target file sizes in table formats (Iceberg's 512 MB default target, for instance) assume row groups in this range.
- **Page size** (~1 MB default in parquet-java; pyarrow's `data_page_size` defaults to 1 MB) trades compression ratio against skip granularity and lookup cost. Smaller pages skip finer and decode less per point lookup; larger pages compress better and scan faster. If you enable page indexes, page size *is* your skip granularity — tune them together.
- **Sorting/clustering beats both.** The demo's 8× byte difference came from row order, not from any size knob. Decide your dominant filter columns first, lay data out for them, then tune sizes.
- **Check what your writer emitted.** Encodings, statistics, page indexes and bloom filters are all writer options with different defaults across parquet-java (Spark), parquet-cpp (pyarrow) and parquet-rs. The footer is the ground truth: inspect it before blaming the reader.

## When Parquet Is the Wrong Choice

- **Row-at-a-time writes and updates.** Parquet files are immutable and column-organised; appending one row means rewriting. Streaming ingestion lands in Avro/JSON first, or in a table format that absorbs updates (Iceberg, Delta, Hudi — later in this series).
- **Point lookups on unclustered data.** Without clustering or bloom filters, a key lookup is a scan. A key-value store or an indexed format serves that workload better.
- **Tiny files.** Footer and per-file overhead dominate below a few megabytes; thousands of small Parquet files hurt more than one larger file with the same rows. Compaction is a layout fix, not a format fix.
- **Schema chaos at the boundary.** Parquet wants a schema. For genuinely schemaless event streams, land raw JSON/Avro and convert at the boundary where the schema stabilises.

None of these are arguments against Parquet in the lakehouse — it remains the default data file for Iceberg tables (our [Iceberg 1.12 deletion-vectors post](https://saurzcode.in/big-data/apache-iceberg/data-engineering/apache-iceberg-1-12-deletion-vectors/) covers what table formats layer on top). They are arguments for choosing it deliberately.

## The One-Sentence Version

A Parquet file is row groups of column chunks with a footer of notes at the end; columns shrink by encoding, and a reader skips row groups only when the rows were laid out so that statistics can prove absence. Everything else — page indexes, bloom filters, codecs — is refinement of that sentence.

How are your lakehouse files laid out today — sorted or clustered on the columns you actually filter, or shuffled by ingestion order and hoping statistics save you? And when you last inspected a footer, did the encodings match what you thought your writer was emitting? Share your experience in the comments.

---

*This post is part of the series **Inside the Formats Your Lakehouse Runs On**. Series index: <!-- TODO: link hub post once published --> (hub post coming with this series). Next: ORC — stripes, indexes and the other columnar format. Explore the structures interactively in the [Format Anatomy Explorer](TODO-EXPLORER-SHARE-URL).*

## References

- [Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [apache/parquet-format](https://github.com/apache/parquet-format) — format specification, including `Encodings.md`, `PageIndex.md` and `BloomFilter.md`
- [Apache Arrow Python documentation](https://arrow.apache.org/docs/) — pyarrow Parquet reader/writer options used in the demo
- Demo environment: Python 3.12, pyarrow 26.0.1; sample data generated with seed 42 (200,000 orders, 2024-01-01 to 2025-12-31); all sizes and skip counts computed from that sample
