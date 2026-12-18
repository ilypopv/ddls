# Lesson 3 sources 02: schema validation (Pandera), checks, pytest

Collected: 2026-10-16. Every URL was opened and returned readable content. No code was run.

- **URL:** https://pandera.readthedocs.io/en/stable/dataframe_schemas.html
- **Type:** official docs (Pandera, "DataFrame Schemas")
- **Summary:** `DataFrameSchema` of `Column`/`Index` objects. Columns take dtype, `Check`s, `nullable` (non-nullable by default), `coerce`, `required`, `unique`. `unique=[...]` on the schema enforces joint uniqueness across columns. `strict=True` rejects unexpected columns, `strict="filter"` drops them. `ordered=True` checks column order. `lazy=True` collects all failures instead of stopping at the first.
- **Use in lesson:** "Schema Validation"; code section (declare schema, composite key uniqueness for `subject_id` + `visit_date`, lazy validation to produce a full error report to store as validation results).

- **URL:** https://pandera.readthedocs.io/en/stable/checks.html
- **Type:** official docs (Pandera, "Checks")
- **Summary:** Built-in checks (`isin`, `str_matches`, `less_than`, range checks), custom checks as functions on a Series, `element_wise=True` for per-value evaluation, wide checks via `groupby` for comparisons across groups or columns, and `raise_warning=True` for non-fatal checks.
- **Use in lesson:** Range, consistency and codelist checks; consistency check across columns (for example `visit_date` >= `enrollment_date` implemented as a dataframe-level check). Cross-table checks are not a built-in schema feature in the pages read (see Gaps).

- **URL:** https://pandera.readthedocs.io/en/stable/dtype_validation.html
- **Type:** official docs (Pandera, data type validation)
- **Summary:** Types may be Python, NumPy, pandas or PyArrow types, including parameterized types such as timezone-aware datetimes. `coerce=True` casts values first, then checks run. `nullable` is independent of dtype: a dtype that cannot hold nulls fails even when `nullable=True`.
- **Use in lesson:** Explicit nullable dtypes, `coerce` pitfalls, aligning Pandera dtypes with Parquet/Arrow dtypes.

- **URL:** https://pandera.readthedocs.io/en/stable/polars.html
- **Type:** official docs (Pandera, Polars support)
- **Summary:** `DataFrameSchema` and `DataFrameModel` work on `pl.DataFrame` and `pl.LazyFrame`. LazyFrame validation checks schema (columns, dtypes) only; DataFrame validation also runs data-level checks. Data synthesis strategies are unsupported; regex uses Rust's engine.
- **Use in lesson:** Polars branch of "pandas or Polars" tooling; caveat that lazy validation does not run value checks.

- **URL:** https://docs.pytest.org/en/stable/how-to/parametrize.html
- **Type:** official docs (pytest, parametrize)
- **Summary:** `@pytest.mark.parametrize` runs one test over many argument sets; `pytest_generate_tests` for custom schemes; fixtures can be parametrized.
- **Use in lesson:** Testing validators and unit-conversion functions across edge cases (valid and invalid rows).

- **URL:** https://docs.pytest.org/en/stable/how-to/tmp_path.html
- **Type:** official docs (pytest, `tmp_path`)
- **Summary:** `tmp_path` gives each test a unique `pathlib.Path` temporary directory; pytest retains the last 3 temporary directories by default.
- **Use in lesson:** Testing that a pipeline writes Parquet and that re-running it gives identical output (idempotency test) without touching real data directories.

## Topic map

| Plan topic / hands-on step | Sources |
| --- | --- |
| Schema validation (hands-on 2) | Pandera dataframe_schemas, dtype_validation |
| Range, uniqueness, consistency checks | Pandera checks, dataframe_schemas (`unique`) |
| Cross-table checks (hands-on 3) | pandas merging `indicator`/`validate` (file 01); Pandera only partially |
| Recording validation results (hands-on 7) | Pandera `lazy=True` error reporting |
| pandas or Polars tooling | Pandera Polars page |
| pytest tooling | pytest parametrize, tmp_path |

## Gaps

- No official Pandera page found/read that documents cross-table (foreign-key style) validation; the lesson will need to implement it as a custom check or explicit anti-join.
- Pandera's export of validation errors to a structured file (`SchemaErrors.failure_cases`) was not verified on a fetched page.
- pytest guidance specific to testing data pipelines (no dedicated official source exists).
