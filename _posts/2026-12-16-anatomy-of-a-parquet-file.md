---
layout: post
title: "Anatomy of a Parquet File: Row Groups, Pages and the Footer That Does the Skipping"
date: 2026-12-16
categories: [big-data, Apache-Parquet, Data-Engineering]
tags: [Apache Parquet, Parquet internals, predicate pushdown, row groups, pyarrow, file formats, lakehouse, data engineering]
description: "Row groups, column chunks, pages and the footer: how Parquet readers skip data with statistics, encodings and predicate pushdown. With pyarrow demos."
---

## Parquet Is Fast Because It Refuses to Read Your File

**Columnar storage is only half the story. The other half: a Parquet reader loads a few kilobytes of metadata from the end of the file, then declines to touch most of the bytes. This post shows that refusal, byte by byte.**

- **Footer first:** the reader starts at the *end* of the file, not the beginning.
- **Three nested boxes:** row groups → column chunks → pages.
- **Skipping is earned:** statistics only help if your rows are laid out for them.

Post 1 of *Inside the Formats Your Lakehouse Runs On*. Every number below is computed from one sample file (200,000 synthetic orders, pyarrow 26.0.1, seed 42) — reproducible, not a benchmark. Format claims follow the Apache Parquet specification (References at the end).

<!--more-->

<!-- TODO: replace the placeholder href with the Format Anatomy Explorer share URL once Saurabh approves sharing. Jekyll/kramdown passes raw HTML, so an iframe embed of the standalone-HTML export is also feasible. -->
<div class="explorer-box">
<strong>See it interactively:</strong> click through the Parquet byte layout, row groups and the predicate-pushdown simulator (sorted vs unsorted) in the <a href="TODO-EXPLORER-SHARE-URL">Format Anatomy Explorer</a>.
</div>

## 1. The File at a Glance

```text
offset 0                                                          EOF
┌────────┬────────────────┬────────────────┬──────────────┬────────┬────────┐
│ "PAR1" │  Row group 0   │  Row group 1…  │ FileMetaData │ length │ "PAR1" │
│  4 B   │ (column chunks)│                │ (the footer) │  4 B   │  4 B   │
└────────┴────────────────┴────────────────┴──────────────┴────────┴────────┘
Reader: ① seek to last 8 bytes → footer length + magic check
        ② load footer → schema, chunk locations, min/max statistics
        ③ fetch only the chunks the query still needs
```

- **`PAR1`** — 4-byte magic at both ends; the reader's sanity check.
- **Footer** — the `FileMetaData` block: schema, where every chunk lives, and statistics per chunk. Written last so writers can stream data in one pass; read first so readers can skip.
- Sample file: **5,058-byte footer** steering a 2.99 MB file. Footers grow with row-groups × columns, not with rows.

## 2. Three Nested Boxes

```text
Row group (25,000 rows in the sample)
├─ order_id chunk ───► [dict page][data page][data page]…   167,423 B
├─ order_date chunk ─► [dict page][data page]                   800 B  ◄─ sorted dates
├─ city chunk ───────► [dict page][data page][data page]      9,641 B
├─ status chunk ─────► [dict page][data page]                 9,554 B
└─ amount chunk ─────► [dict page][data page][data page]…   185,979 B  ◄─ messy floats
```

- **Row group** — a horizontal slice of rows; the unit of parallelism and coarse skipping. Production size ~128 MB–1 GB.
- **Column chunk** — one column's values in one row group, stored together. Query 2 of 40 columns → read 2 chunks per row group. (Projection pushdown; no statistics needed.)
- **Page** — the encoding + compression unit in a chunk (~1 MB): optional dictionary page, then data pages with their own headers/statistics.
- Nested/optional fields flatten into leaf columns via Dremel levels — how `STRUCT`/`LIST` stay columnar.

Same 25,000 rows: `order_date` costs **800 bytes**, `amount` costs **185,979** — a 232× gap. Columnar storage is one compression story *per column*. See it yourself:

```python
import pyarrow.parquet as pq

md = pq.ParquetFile("orders_sorted.parquet").metadata
print(md.num_rows, md.num_row_groups, md.serialized_size)  # footer bytes
rg = md.row_group(5)
for c in range(rg.num_columns):
    col, st = rg.column(c), rg.column(c).statistics
    print(col.path_in_schema, col.total_compressed_size, st.min, st.max, st.null_count)
```

```text
200000 8 5058
order_date 800 2025-04-01 2025-07-02 0
amount 185979 99.1 14998.49 275
… (order_id, city, status rows trimmed)
```

## 3. Encodings: Shrink Before You Compress

Encoding runs per page, before compression. Three ideas do most of the work:

```text
Dictionary (city — only 8 distinct values):
  values:  Pune, Delhi, Pune, Pune, Mumbai, Delhi, …
  dict:    0=Pune   1=Delhi   2=Mumbai   3=Ahmedabad …
  stored:  0, 1, 0, 0, 2, 1, …        ← small ints, then RLE/bit-packed

RLE (run-length):     0,0,0,0, 1,1, 2   →   (0×4)(1×2)(2×1)

Delta (sorted dates as day numbers):
  20089, 20090, 20092, 20095   →   first=20089, deltas +1,+2,+3
```

| Encoding | Best for | Watch out |
|---|---|---|
| `PLAIN` | fallback; high-cardinality floats | no shrinkage |
| `RLE_DICTIONARY` | low-cardinality columns (city, status) | falls back to PLAIN when distinct values explode |
| RLE / bit-packing | runs, dict indices, null/list levels | — |
| `DELTA_BINARY_PACKED` | sorted ints and dates | writer support varies (parquet-java: format v2) |
| `DELTA_BYTE_ARRAY` | strings with shared prefixes | same |

Sample proof (computed-from-sample):

- `city` chunk: **9,643 B** with dictionary vs **63,048 B** without — 6.5×, same codec.
- Sorted `order_date`: **800 B** per 25,000 rows (dictionary + runs + deltas).
- Codec on top: Snappy 2,992,739 B vs ZSTD **2,081,204 B** (~30% smaller, more CPU). Pick per workload: Snappy for hot scans, ZSTD for cold storage.

## 4. Skipping: Statistics Prove Absence

Every chunk's footer entry carries `min`, `max`, `null_count`. The reader compares your filter to `[min, max]` *before* fetching data:

- No overlap → skip the chunk (and the row group, if every chunk fails).
- Overlap → read and filter after decoding. Statistics prove *absence*, never presence.

So pushdown power comes from **layout**, not the format. Same 200,000 rows, same filter (`order_date` in June 2025):

```text
SORTED by order_date — each row group's [min, max] (ranges rounded; RG5 exact)
 RG0  2024-01 ─ 2024-03    ✗ skip
 RG1  2024-04 ─ 2024-06    ✗ skip
 RG2  2024-07 ─ 2024-09    ✗ skip
 RG3  2024-10 ─ 2024-12    ✗ skip
 RG4  2025-01 ─ 2025-03    ✗ skip
 RG5  2025-04-01 ─ 2025-07-02   ✓ READ   ← June 2025 lives only here
 RG6  2025-07 ─ 2025-10    ✗ skip
 RG7  2025-10 ─ 2025-12    ✗ skip
 → 1/8 row groups · 373,397 B read · 12.5% of file

SHUFFLED — every row group spans 2024-01 ─ 2025-12
 → 8/8 row groups · 3,238,301 B read · 99.8% of file
```

| Layout | Row groups read | Bytes touched | Rows returned |
|---|---|---|---|
| Sorted | 1/8 | 12.5% | 8,221 |
| Shuffled | 8/8 | 99.8% | 8,221 |

Identical answers, 8× the bytes. Sorting/clustering by your dominant filter column is not a later optimisation — it is whether pushdown exists at all. (Bytes are footer-implied, not measured I/O; truncated string bounds weaken skipping, never break it.)

## 5. Finer Skipping: Page Indexes and Bloom Filters

| Structure | Skips | How | Sample cost |
|---|---|---|---|
| **Page index** | pages inside an opened chunk | `ColumnIndex` (per-page min/max + order flag) and `OffsetIndex` (page offsets) stored near the footer | **+1,270 B** |
| **Bloom filter** | chunks for equality lookups (`order_id = …`) | split-block bloom (XXH64), ~1% false positives at ~10.5 bits/value | **+262,352 B** (8.8% of file) |

- Page indexes pay off when data is clustered *within* chunks and your reader consults them.
- Bloom filters earn their bytes on point-lookup columns (IDs, user keys); on range-scanned columns they are dead weight.

## 6. Tuning Cheat-Sheet

| Knob | Typical | Effect |
|---|---|---|
| Row-group size | 128 MB–1 GB | smaller → finer skipping, bigger footer, more scan tasks |
| Page size | ~1 MB | smaller → finer page skipping, worse compression |
| Codec | Snappy (hot) / ZSTD (cold) | size vs CPU, per workload |
| Sort / cluster key | your main filter columns | decides whether §4 works at all |

Two rules beat the knobs:

- **Layout first** — the 8× above came from row order, not sizes.
- **Read your footer** — encodings, statistics, indexes and bloom filters are writer options with different defaults (parquet-java vs parquet-cpp vs parquet-rs). The footer is ground truth; inspect it before blaming the reader.

## 7. When Parquet Is the Wrong Choice

| Situation | Reach for |
|---|---|
| Row-at-a-time writes/updates | Avro/JSON landing zone, or Iceberg/Delta/Hudi on top |
| Point lookups on unclustered data | a key-value/indexed store — or cluster + bloom filters |
| Tiny files (below a few MB) | compaction first; per-file overhead dominates |
| Schemaless event streams | land raw JSON/Avro; convert where the schema stabilises |

Parquet stays the lakehouse default data file — our [Iceberg 1.12 deletion-vectors post](https://saurzcode.in/big-data/apache-iceberg/data-engineering/apache-iceberg-1-12-deletion-vectors/) covers what table formats layer on top. Choose it deliberately.

## The One-Sentence Version

A Parquet file is row groups of column chunks with a footer of notes at the end; encodings shrink each column, and readers skip row groups only when rows were laid out so statistics can prove absence.

Are your lakehouse files sorted or clustered on the columns you actually filter — or shuffled by ingestion order, hoping statistics save you? Tell us in the comments.

---

*This post is part of the series **Inside the Formats Your Lakehouse Runs On**. Series index: <!-- TODO: link hub post once published --> (hub post coming with this series). Next: ORC — stripes, indexes and the other columnar format. Explore the structures interactively in the [Format Anatomy Explorer](TODO-EXPLORER-SHARE-URL).*

## References

- [Apache Parquet — File Format](https://parquet.apache.org/docs/file-format/)
- [apache/parquet-format](https://github.com/apache/parquet-format) — specification, including `Encodings.md`, `PageIndex.md`, `BloomFilter.md`
- [Apache Arrow Python documentation](https://arrow.apache.org/docs/) — pyarrow reader/writer options used in the demo
- Demo: Python 3.12, pyarrow 26.0.1, seed 42, 200,000 orders (2024-01-01 to 2025-12-31); all sizes/skip counts computed from that sample
