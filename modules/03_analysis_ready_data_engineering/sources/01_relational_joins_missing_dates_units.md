# Lesson 3 sources 01: relational models, joins, referential integrity, missing values, dates, units, wide vs long

Collected: 2026-10-16. Every URL below was opened with a web-fetch tool and returned readable content. Summaries are based on the fetched text; no code was run.

## Tabular and relational models, keys, referential integrity

- **URL:** https://www.jstatsoft.org/article/view/v059i10
- **Type:** paper (Wickham, "Tidy Data", Journal of Statistical Software 59(10))
- **Summary:** Defines tidy data: each variable is a column, each observation is a row, each type of observational unit is a table. Argues tidy structure makes data easy to manipulate, model and visualize and lets tools share one structure.
- **Use in lesson:** "Tabular and Relational Data Models" (entities vs observations, one table per observational unit) and "Wide vs. Long Representations".

- **URL:** https://www.postgresql.org/docs/current/ddl-constraints.html
- **Type:** official docs (PostgreSQL, "Constraints")
- **Summary:** Primary key = unique plus not null, one per table. UNIQUE allows multiple NULLs by default (NULLS NOT DISTINCT changes that). FOREIGN KEY / REFERENCES maintains referential integrity between tables. ON DELETE actions: NO ACTION (default), RESTRICT, CASCADE, SET NULL, SET DEFAULT.
- **Use in lesson:** "Referential Integrity" (definition and consequence of violation); keys and relationships. Standard SQL reference for learners with basic SQL.

- **URL:** https://duckdb.org/docs/current/sql/constraints.html (the `/docs/stable/` path redirects here)
- **Type:** official docs (DuckDB, "Constraints")
- **Summary:** DuckDB supports PRIMARY KEY, UNIQUE, FOREIGN KEY, CHECK, NOT NULL. States constraints slow loading and updates. Notes index limitations can make constraints evaluate too eagerly, and that adding constraints via ALTER TABLE is not supported for all of them.
- **Use in lesson:** Referential integrity in the course's chosen local engine; justification for also doing explicit anti-join checks in pandas/DuckDB rather than relying on constraints alone.

## Join cardinality and row multiplication

- **URL:** https://pandas.pydata.org/docs/user_guide/merging.html
- **Type:** official docs (pandas user guide, "Merge, join, concatenate and compare")
- **Summary:** For many-to-many joins, the result is the Cartesian product of matching rows per key. The `validate` argument ("one_to_one", "one_to_many", etc.) checks key uniqueness before merging and raises `MergeError` on violation; the docs note it protects against memory overflow and unexpected key duplication. `indicator=True` adds a `_merge` column (`left_only`, `right_only`, `both`).
- **Use in lesson:** "Join Cardinality and Unintended Row Multiplication"; code section (poor practice: bare `merge`; improved: `validate=` plus `indicator` plus row-count assertion); orphan-key detection.

- **URL:** https://docs.pola.rs/user-guide/transformations/joins/
- **Type:** official docs (Polars user guide, "Joins")
- **Summary:** Covers equi joins (inner, left, right, full, semi, anti), non-equi joins, asof joins and cross joins. Semi and anti joins are the idiomatic way to find matching and orphan keys. The page does not discuss a `validate=` option.
- **Use in lesson:** Polars alternative for explicit join keys and anti-join referential checks. Do not claim Polars page documents join validation.

## Missing values

- **URL:** https://pandas.pydata.org/docs/user_guide/missing_data.html
- **Type:** official docs (pandas user guide, "Working with missing data")
- **Summary:** NA sentinels differ by dtype: `np.nan` for NumPy numerics (forces float), `NaT` for datetimes, `pd.NA` for nullable dtypes (`Int64`, `string`, `boolean`). `isna()` detects all; `convert_dtypes()` moves to nullable dtypes. Equality comparisons with `nan`/`NaT` do not behave as expected.
- **Use in lesson:** "Missing-Value Representation" (single explicit convention, nullable dtypes).

- **URL:** https://pandas.pydata.org/docs/reference/api/pandas.read_csv.html
- **Type:** official docs (pandas API reference, `read_csv`)
- **Summary:** `na_values` adds strings treated as missing; `keep_default_na` controls whether the default NA strings (empty string, "NaN", "N/A", "NULL", etc.) are kept; `na_filter=False` disables NA detection entirely; `dtype_backend` selects nullable or pyarrow-backed dtypes.
- **Use in lesson:** Ingestion step: mapping inconsistent source codes (for example "NA", "-999", "ND") to one convention. Note: the exact default NA list should be copied from the page when cited; the fetched summary listed only examples.

- **URL:** https://arrow.apache.org/docs/format/Columnar.html
- **Type:** official specification (Apache Arrow columnar format)
- **Summary:** Nulls are tracked with a validity bitmap (1 = not null, 0 = null) separate from values, for all types except unions. Arrays with no nulls may omit the bitmap. Format goals: sequential-scan adjacency, constant-time random access, SIMD-friendliness, zero-copy relocation.
- **Use in lesson:** "Parquet and Arrow" (explicit null semantics) and missing-value convention across tools.

## Dates, timestamps, intervals, partial dates

- **URL:** https://pandas.pydata.org/docs/user_guide/timeseries.html
- **Type:** official docs (pandas user guide, time series)
- **Summary:** Timestamps vs time spans (`Period`, `PeriodIndex`); timestamp limits depend on resolution (about 584 years at nanosecond resolution; `as_unit` converts); `to_datetime(errors="coerce")` turns unparsable values into `NaT`.
- **Use in lesson:** "Dates, Timestamps, Intervals, and Partial Dates": why `coerce` silently loses partial dates, and Period as a way to hold month- or year-level precision.

- **URL:** https://www.cdisc.org/standards/foundational/cdash/cdashig-v2-0
- **Type:** standard landing page (CDISC CDASHIG v2.0)
- **Summary:** States incomplete dates must remain incomplete, with no imputation and no zero-filling of missing components. Describes collecting partial dates as separate year/month/day components, and conversion to ISO 8601 when SDTM submission datasets are created (points to SDTMIG v3.2 sections 4.1.4.1 and 4.1.4.2). Imputed dates for analysis belong in ADaM, not SDTM.
- **Use in lesson:** Partial-date handling convention for life-sciences records. Cite as a convention reference only; the lesson does not teach CDISC certification (course plan section 11).

- **URL:** https://en.wikipedia.org/wiki/ISO_8601
- **Type:** secondary explainer (Wikipedia; the ISO standard itself is paywalled)
- **Summary:** Reduced precision drops components from least significant upward ("2004-05" = May 2004). Truncated (leading-omitted) forms were deprecated in the 2004 edition. Durations use `P[n]Y[n]M[n]DT[n]H[n]M[n]S`; intervals as start/end, start/duration, duration/end.
- **Use in lesson:** Syntax for partial dates, durations and intervals. Flag as secondary source.

## Units and controlled terminology

- **URL:** https://ucum.org/ucum
- **Type:** standard (Unified Code for Units of Measure specification)
- **Summary:** A code system for unambiguous machine-readable units covering SI, customary and clinical units, in 7-bit ASCII. Defines full conformance (semantic comparison) and limited conformance (literal comparison).
- **Use in lesson:** "Units and Controlled Terminology": why free-text units ("mg/dl", "MG/DL", "mg per dL") break analysis; a canonical unit code column.

- **URL:** https://www.cdisc.org/standards/terminology/controlled-terminology
- **Type:** standards body page (CDISC Controlled Terminology)
- **Summary:** CDISC codelists and valid values for CDASH, SDTM, SEND, ADaM, published with NCI EVS as part of the NCI Thesaurus, downloadable in Excel, text, XML, HTML, OWL/RDF, with quarterly releases.
- **Use in lesson:** Example of a published controlled vocabulary and a codelist-membership check (`isin`) during validation.

## Wide vs long

- **URL:** https://pandas.pydata.org/docs/user_guide/reshaping.html
- **Type:** official docs (pandas user guide, "Reshaping and pivot tables")
- **Summary:** `pivot` (long to wide; requires unique index/column combinations), `pivot_table` (aggregates duplicates), `melt` and `wide_to_long` (wide to long), `stack`/`unstack`.
- **Use in lesson:** "Wide vs. Long Representations": long for repeated lab measurements per visit, wide for modeling matrices; note that `pivot` fails on duplicate keys, which doubles as a uniqueness check.

## Topic map

| Plan topic / hands-on step | Sources |
| --- | --- |
| Tabular and relational models; entities, observations, keys | Tidy Data paper; PostgreSQL constraints |
| Join cardinality and row multiplication | pandas merging; Polars joins |
| Referential integrity | PostgreSQL constraints; DuckDB constraints; pandas merging (`indicator`) |
| Missing-value representation | pandas missing_data; pandas read_csv; Arrow columnar |
| Dates, intervals, partial dates | pandas timeseries; CDASHIG v2.0; ISO 8601 (secondary) |
| Units and controlled terminology | UCUM; CDISC Controlled Terminology |
| Wide vs long | pandas reshaping; Tidy Data paper |
| Hands-on 1, 3, 4 (ingest, key/join problems, harmonize) | pandas read_csv, merging, UCUM, CDISC CT |

## Gaps

- No fetched authoritative text of SDTMIG v3.2 sections 4.1.4.1/4.1.4.2 (partial-date representation rules); only the CDASHIG summary and a secondary ISO 8601 explainer.
- No primary source for a unit-conversion library or lookup (for example a pint or UCUM-conversion tool) was verified; unit conversion in the lesson would be a hand-written lookup table.
- Polars-specific missing-value and reshape (`pivot`/`unpivot`) docs were not collected.
- The ISO 8601 standard itself is not freely accessible; Wikipedia is used instead.
