# Lesson 3 sources 03: Parquet, Arrow, DuckDB, partitioning, idempotency, provenance, schema evolution, contracts

Collected: 2026-10-16. Every URL below was opened and returned readable content. Note: DuckDB `/docs/stable/...` URLs return only a redirect stub; the `/docs/current/...` `.html` URLs below were the ones that returned content. Numeric claims come from the fetched pages; the Parquet row-group recommendation is from the format README and is aimed at HDFS-scale data, not laptop data.

## Parquet and Arrow

- **URL:** https://github.com/apache/parquet-format/blob/master/README.md
- **Type:** official specification README (Apache Parquet format)
- **Summary:** File contains row groups; each row group has one column chunk per column; column chunks are split into pages (smallest compression/encoding unit). Footer metadata holds chunk locations. Recommended sizes in the README: row group 512 MB to 1 GB, page 8 KB (tuned for HDFS).
- **Use in lesson:** "Parquet and Arrow": columnar layout, why column projection and statistics help. Use the HDFS-oriented sizes only as contrast to local-scale guidance below.

- **URL:** https://parquet.apache.org/docs/
- **Type:** official docs hub (Apache Parquet)
- **Summary:** Navigation hub to the format specification: columnar organization, row groups, column chunks, pages, metadata and statistics, encodings, compression, logical types, bloom filters, encryption.
- **Use in lesson:** Citable landing page for what Parquet is. Thin on detail; pair with the README above.

- **URL:** https://arrow.apache.org/docs/python/data.html
- **Type:** official docs (PyArrow, data structures)
- **Summary:** `pyarrow.Schema`, `Array`, `RecordBatch`, `Table`; type inference; `None` becomes Arrow null; immutable data; conversion to and from pandas with NaN-as-null semantics.
- **Use in lesson:** In-memory Arrow vs on-disk Parquet; explicit schema objects as a typed contract.

- **URL:** https://arrow.apache.org/docs/format/Columnar.html
- **Type:** official specification (Arrow columnar format)
- **Summary:** See file 01: goals (scan adjacency, random access, SIMD, zero-copy) and validity-bitmap null encoding.
- **Use in lesson:** Why Arrow is the interchange layer between pandas/Polars/DuckDB.

- **URL:** https://arrow.apache.org/docs/python/generated/pyarrow.parquet.write_table.html
- **Type:** official docs (PyArrow API)
- **Summary:** `row_group_size` (default: minimum of table rows and 1024*1024), `compression` (SNAPPY, GZIP, BROTLI, LZ4, ZSTD, NONE; per column possible), `use_dictionary`, `write_statistics` (min/max), `version` ("1.0", "2.4", "2.6"), `store_schema` (serializes the Arrow schema into Parquet metadata).
- **Use in lesson:** Writing the analysis-ready Parquet file with explicit options; embedding schema/provenance metadata.

- **URL:** https://arrow.apache.org/docs/python/generated/pyarrow.parquet.read_table.html
- **Type:** official docs (PyArrow API)
- **Summary:** `columns` reads only selected columns; `filters` pushes row filters (expression or tuple notation) and can skip whole partition files; explicit `schema` skips inference; `use_pandas_metadata` restores pandas index.
- **Use in lesson:** Demonstrating column projection and filtered reads.

- **URL:** https://arrow.apache.org/docs/python/dataset.html
- **Type:** official docs (PyArrow, Tabular Datasets)
- **Summary:** Hive (`key=value`) and directory partitioning; partition fields reconstructed on read; filter expressions via `ds.field()`; `write_dataset` with `partition_cols`. The page as fetched did not detail `existing_data_behavior`.
- **Use in lesson:** Partitioned Parquet datasets from Python.

## DuckDB over Parquet, partitioning, file size

- **URL:** https://duckdb.org/docs/current/data/parquet/overview.html
- **Type:** official docs (DuckDB, Parquet)
- **Summary:** Query Parquet directly (`SELECT * FROM 'file.parquet'` or `read_parquet`), globs and lists of files. Write with `COPY (...) TO 'x.parquet' (FORMAT parquet)`; options include compression (Snappy default, zstd, LZ4, Brotli, uncompressed), row group size, key-value metadata. Projection and filter pushdown (zone maps). From v1.3.0 a `filename` virtual column and `file_row_number` are available.
- **Use in lesson:** "Efficient Local Querying with DuckDB"; `filename` virtual column as source-file provenance; key-value metadata for audit info.

- **URL:** https://duckdb.org/docs/current/data/parquet/tips.html
- **Type:** official docs (DuckDB, Parquet tips)
- **Summary:** Default row group size 122,880 rows (minimum 2,048); larger row groups compress better but use more memory, smaller ones parallelize and push down better; keep row groups per file at least equal to CPU threads; `ROW_GROUPS_PER_FILE` splits output files; sort by frequently filtered columns to tighten min/max statistics; `union_by_name` reads files with differing schemas, filling missing columns with NULL.
- **Use in lesson:** "Partitioning and File-Size Basics" (local scale guidance) and schema-drift handling across files.

- **URL:** https://duckdb.org/docs/current/data/partitioning/hive_partitioning.html
- **Type:** official docs (DuckDB, Hive partitioning)
- **Summary:** `read_parquet(..., hive_partitioning=true)` for `year=2021/month=1/` layouts, auto-detected by default. `COPY ... (PARTITION_BY (col))` writes partitions; it cannot take expressions, so derive partition columns first. Filters on partition columns skip directories. `hive_types` sets partition column types.
- **Use in lesson:** Partitioning basics; caution that over-partitioning small data creates many tiny files (this is a reasoning point, not a quoted claim).

- **URL:** https://duckdb.org/docs/current/clients/python/overview.html
- **Type:** official docs (DuckDB Python client)
- **Summary:** In-process database; `pip install duckdb`; directly queries pandas, Polars and Arrow objects; in-memory or file-backed connections; results via `.df()`, `.arrow()`, `.fetchall()`; `.write_parquet()`; each thread needs its own connection.
- **Use in lesson:** Hands-on steps 5-6: SQL over DataFrames, writing Parquet, querying the result.

- **URL:** https://duckdb.org/docs/current/sql/statements/insert.html
- **Type:** official docs (DuckDB, INSERT)
- **Summary:** `INSERT OR REPLACE` / `ON CONFLICT DO UPDATE SET ... = EXCLUDED....` resolve primary-key conflicts so repeated runs of the same load give the same table (upsert).
- **Use in lesson:** "Idempotent Transformations and Incremental Processing": upsert by business key as an idempotent incremental load. The idempotency interpretation is the researcher's reading of the upsert semantics; the page does not use the word as a design principle.

- **URL:** https://docs.pola.rs/user-guide/lazy/
- **Type:** official docs (Polars, lazy API)
- **Summary:** Landing page for the LazyFrame chapter (usage, optimisations, query plan, streaming). The fetched page itself did not describe `scan_parquet` or pushdown.
- **Use in lesson:** Reference only that Polars has a lazy API; do not cite for pushdown without opening the sub-pages.

## Provenance

- **URL:** https://www.w3.org/TR/prov-overview/
- **Type:** W3C standard overview (PROV)
- **Summary:** Provenance is information about entities, activities and agents involved in producing data, used to judge quality, reliability and trustworthiness. Core model: Entity, Activity, Agent and relations (derived-from, used, generated-by, attributed-to).
- **Use in lesson:** "Provenance and Audit Columns": conceptual vocabulary (what source entity, which activity/pipeline version, which agent) behind columns like `source_file`, `ingested_at`, `pipeline_version`.

## Schema evolution and data contracts

- **URL:** https://avro.apache.org/docs/1.12.0/specification/
- **Type:** official specification (Apache Avro 1.12.0, Schema Resolution)
- **Summary:** Reader and writer schemas are reconciled by field name. Fields in the writer but not the reader are ignored; fields in the reader but not the writer need a default, otherwise an error is raised. 
- **Use in lesson:** "Data Contracts and Schema Evolution": rules for adding or removing fields without silent breakage. Avro is outside the standard toolset; cite only as the canonical statement of compatibility rules, not as a tool to teach.

- **URL:** https://bitol-io.github.io/open-data-contract-standard/latest/
- **Type:** open standard docs (Open Data Contract Standard, Bitol)
- **Summary:** Platform-agnostic YAML format for data contracts with sections including fundamentals, schema, data quality, SLA, roles, custom properties, authoritative definitions. 
- **Use in lesson:** Definition of a data contract; a contract as schema plus quality rules plus ownership. Non-standard tooling: flag as optional reading; the lesson can implement a minimal contract as a Pandera schema plus version string.

## Topic map

| Plan topic / hands-on step | Sources |
| --- | --- |
| Parquet and Arrow | Parquet format README; Parquet docs hub; Arrow columnar; PyArrow data, write_table, read_table |
| Efficient local querying with DuckDB | DuckDB Parquet overview; DuckDB Python client |
| Partitioning and file-size basics | DuckDB Hive partitioning; DuckDB Parquet tips; PyArrow dataset; write_table `row_group_size` |
| Idempotent transformations / incremental | DuckDB INSERT (upsert); partially DuckDB `COPY` overwrite behavior (not verified) |
| Provenance and audit columns | W3C PROV; DuckDB `filename` virtual column and key-value metadata; PyArrow `store_schema` |
| Data contracts and schema evolution | Avro schema resolution; Open Data Contract Standard; DuckDB `union_by_name` |
| Hands-on 5-7 (analysis-ready table, Parquet, provenance) | PyArrow write_table; DuckDB Parquet and Python client |

## Gaps

- Idempotency: no authoritative guide defining idempotent pipelines or deterministic output (overwrite-by-partition, atomic write-then-rename); only the DuckDB upsert page. Incremental watermark/high-water-mark patterns have no verified source.
- Provenance and audit columns: no authoritative source naming a "minimum audit column set" (source file, load timestamp, code version, hash); only W3C PROV concepts. ALCOA+ / GxP data-integrity guidance was not collected.
- Parquet-specific schema evolution (adding columns, type promotion, merge schema behaviour) lacks an official fetched page; Avro is a stand-in.
- Data contracts: only the ODCS spec; no neutral explanatory source from a standards body on contracts for research data.
- File-size guidance for laptop-scale data: only DuckDB row-group defaults; no source gives a recommended file size or partition count for datasets under about 1 GB. Any number in the lesson would be an estimate.
- Polars Parquet/lazy specifics (`scan_parquet`, pushdown) not verified.
- PyArrow Parquet user-guide page (`/docs/python/parquet.html`) returned 404; API reference pages were used instead.
