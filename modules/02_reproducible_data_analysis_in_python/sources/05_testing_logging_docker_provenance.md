# Sources: Testing, Logging, Docker, Provenance (Lesson 2)

Verified 2026-10-09. All URLs fetched successfully (HTTP 200, no unresolved redirects).
Scope: Unit Tests and Data Tests, Random Seeds and Determinism, Logging, Container Concepts (Docker), Recording Provenance.

---

## 1. pytest — official documentation (unit tests)

- **URL:** https://docs.pytest.org/en/stable/
- **Type:** Official docs (pytest-dev)
- **Summary:**
  - pytest = de-facto Python test framework: plain `assert`, auto-discovery (`test_*.py` / `*_test.py`), fixtures, 1300+ plugins.
  - Key lesson concepts: one test = one behavior; fixtures for reusable setup; markers/parametrize for matrices of cases.
  - Failure reports use assertion introspection — no need for `self.assert*` boilerplate.
  - Scales from tiny unit tests to functional suites; runs unittest suites out of the box.
- **What to cite:** "Detailed info on failing assert statements… Auto-discovery of test modules and functions… Modular fixtures"; `pytest` invocation `$ pytest` and quick example `def test_answer(): assert inc(3) == 5`.

## 2. pytest — How to write and report assertions in tests

- **URL:** https://docs.pytest.org/en/stable/how-to/assert.html
- **Type:** Official docs, how-to guide
- **Summary:**
  - Documents `assert` statement usage, `pytest.raises` for expected exceptions (`match=` uses `re.search`), `pytest.approx` for float/array comparison.
  - Context-sensitive diffs for strings/sequences/dicts; custom explanations via `pytest_assertrepr_compare` hook in `conftest.py`.
  - Warns: returning a value from a test does NOT pass/fail it — must use `assert` (`PytestReturnNotNoneWarning`).
  - Assertion rewriting only applies to test modules collected by pytest; `PYTEST_DONT_REWRITE` / `--assert=plain` to disable.
- **What to cite:** `assert f() == 4` introspection example; `with pytest.raises(ZeroDivisionError)`; `assert (0.1+0.2) == pytest.approx(0.3)` — canonical patterns for the lesson's unit-test section.

## 3. Pandera — official documentation (data tests / schema validation)

- **URL:** https://pandera.readthedocs.io/en/stable/
- **Type:** Official docs (Union.ai open source)
- **Summary:**
  - Pandera = expressive runtime validation for pandas/polars/dask/modin/pyspark/ibis: schemas, `DataFrameSchema` / `DataFrameModel` (pydantic-style), `Check`s, parsers, decorators (`check_io`, `check_types`), lazy validation, YAML persistence.
  - Core distinction for the lesson: **unit tests check logic (functions), data tests check properties of data** (dtypes, ranges, uniqueness, nullability) at pipeline entry/exit.
  - Schema defined once, reused across backends; integrates into pipelines so bad data fails fast with structured error reports.
- **What to cite:** "Define a schema once and use it to validate different dataframe types"; `schema.validate(df)`; Checks applied after dtype validation — use as the data-test counterpart to pytest.

## 4. Pandera — Validating with Checks

- **URL:** https://pandera.readthedocs.io/en/stable/checks.html
- **Type:** Official docs, user guide
- **Summary:**
  - `Check` = column/dataframe/series property asserted after dtype validation (e.g. `Check.gt(0)`, `Check.isin([...])`, `Check.str_matches(...)`).
  - Built-in checks + custom elementwise/columnwise checks; composable with nullable/coerce semantics.
  - Direct analogue of Great Expectations "Expectations" but lightweight and in-process — ideal for course exercises.
- **What to cite:** Check examples for range/membership/regex; "Checks are applied after data type validation/coercion" — quote to explain ordering guarantees.

## 5. Great Expectations (GX Core) — overview

- **URL:** https://docs.greatexpectations.io/docs/core/introduction/gx_overview/
- **Type:** Official docs (GX)
- **Summary:**
  - GX = framework for "describing data using expressive tests": **Expectation** (verifiable assertion about data, like a unit-test assertion for data), **Expectation Suite**, **Batch/Validation Definition**, **Validation Result**, **Checkpoint/Actions**, **Data Docs**.
  - Standard workflow: Data Context → connect to data → define Expectations → run Validations.
  - Heavier than pandera (stores, Data Docs, checkpoints for production); mention as the "enterprise" option, pandera as the lightweight course default.
- **What to cite:** "An Expectation is a verifiable assertion about data. Similar to assertions in traditional Python unit tests…"; Expectation Suite + Validation Result + Data Docs definitions — supports the lesson's "data properties vs code logic" framing.

## 6. NumPy — Random sampling (`numpy.random`), seeding and entropy

- **URL:** https://numpy.org/doc/stable/reference/random/index.html
- **Type:** Official docs (NumPy)
- **Summary:**
  - Modern API: `rng = np.random.default_rng(seed)` → `Generator` (PCG64 default); deterministic sequence reproducible from an int seed; unseeded = OS entropy, different every run.
  - Recommendation: pass explicit seed for reproducibility; `SeedSequence` mixes arbitrary ints for parallel streams; `Generator` has no cross-version bit-stream guarantee.
  - Legacy `RandomState`/module-level functions kept for compat but deprecated for new code; PRNGs are for simulation, NOT crypto (use `secrets`).
- **What to cite:** "Our RNGs are deterministic sequences and can be reproduced by specifying a seed integer"; `default_rng(42)` example; "not suitable for security or cryptographic purposes"; single most important reproducibility knob in the lesson.

## 7. scikit-learn — Common pitfalls: Controlling randomness (`random_state`)

- **URL:** https://scikit-learn.org/stable/common_pitfalls.html
- **Type:** Official docs, user guide (§12.3)
- **Summary:**
  - Estimators/splitters (`RandomForestClassifier`, `KFold`, `train_test_split`) randomness controlled by `random_state`: int = same result every `fit`/`split`; instance/`None` = different results each call (RNG consumed/mutated).
  - `clone` + shared `RandomState` instances create hidden coupling; int seeds give exact clones, instances give "statistical" clones.
  - Recommendations: remove `random_state=None` for reproducibility; int for splitters (comparable folds), instance for estimators in CV (robustness); limits of determinism — bug fixes/version changes can alter results even with fixed seed.
- **What to cite:** "For reproducible results across executions, remove any use of `random_state=None`"; int-vs-instance rules; "Bug fixes… may change behavior… including predictions of an estimator trained on the same data and random_state" — the lesson's "limits of determinism" point.

## 8. Python `logging` — library reference

- **URL:** https://docs.python.org/3/library/logging.html
- **Type:** Official docs (CPython stdlib)
- **Summary:**
  - Four components: **Loggers** (`getLogger(__name__)`, hierarchical, `propagate`), **Handlers** (destinations), **Filters** (fine-grained gating), **Formatters** (layout, `LogRecord` attributes).
  - Levels: DEBUG 10 / INFO 20 / WARNING 30 (default) / ERROR 40 / CRITICAL 50; `basicConfig()` configures root logger; never instantiate `Logger` directly.
  - Idiom: module-level `logger = logging.getLogger(__name__)` + `logger.info/debug/warning/error/exception`; `exception()` only inside handlers; thread-safe via locks.
- **What to cite:** Logger/Handler/Filter/Formatter definitions; `logging.getLogger(__name__)` + `basicConfig(filename='myapp.log', level=logging.INFO)` example; level table — basis for the lesson's "replace `print` with levels" rule.

## 9. Python — Logging HOWTO (basic + advanced tutorial)

- **URL:** https://docs.python.org/3/howto/logging.html
- **Type:** Official docs, tutorial
- **Summary:**
  - When-to-use table: `print()` for CLI output, `logger.info/debug` for normal operation, `warnings.warn` vs `logger.warning`, exceptions for errors — directly answers "print vs logging".
  - Practical recipes: log to file (`basicConfig(filename, encoding, level)`), `%(asctime)s/%(levelname)s/%(message)s` formats, `--log=INFO` CLI pattern, dict/file config (`dictConfig` recommended), `NullHandler` for libraries.
  - No-configuration fallback: handler of last resort (`lastResort`, WARNING+ to stderr).
- **What to cite:** "When to use logging" table; `logging.warning('%s before you %s', 'Look', 'leap!')` lazy-% formatting; `logger = logging.getLogger(__name__)` convention — use for the lesson's hands-on logging exercise.

## 10. Docker — What is Docker? (official overview)

- **URL:** https://docs.docker.com/get-started/docker-overview/
- **Type:** Official docs (Docker)
- **Summary:**
  - Docker = platform to develop/ship/run apps as **containers**: "Develop… The container becomes the unit for distributing and testing… deploy… as a container".
  - Architecture: client (`docker`) → daemon (`dockerd`) via REST API; registries (Docker Hub) store images; objects = images/containers/networks/volumes.
  - Why for reproducibility: same container runs identically on laptop/CI/cloud; lightweight vs VMs (shared kernel), fast CI/CD delivery.
- **What to cite:** "Containers are lightweight and contain everything needed to run the application, so you don't need to rely on what's installed on the host"; image = "read-only template with instructions for creating a Docker container"; Dockerfile layers rebuild only on change.

## 11. Docker — What is a container? / What is an image? (concepts)

- **URLs:** https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/ and https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-an-image/
- **Type:** Official docs, concept guides (both verified)
- **Summary:**
  - Container = isolated process per component (frontend/API/DB); self-contained, isolated, independent, portable; "runs the same way in a data center or anywhere in the cloud".
  - Image = standardized immutable package (files/binaries/libs/config); composed of **layers** (each = filesystem diff); `docker pull/run/ps/stop`, `docker image history` to inspect layers.
  - Containers vs VMs: containers share host kernel, far less overhead — many containers per host.
- **What to cite:** Four adjectives (self-contained/isolated/independent/portable); "Images are immutable… composed of layers"; Happy-path commands `docker run -d -p 8080:80 docker/welcome-to-docker` — minimal container demo for the lesson.

## 12. The Turing Way — Code Testing (reproducibility rationale)

- **URL:** https://book.the-turing-way.org/reproducible-research/testing
- **Type:** Authoritative community guide (Turing Institute, CC-BY-4.0)
- **Summary:**
  - Why researchers must test: "if there are mistakes in the code the results may be partly or entirely unreliable"; throwaway print-checks should become saved, re-runnable test functions/suites.
  - Benefits: fail-fast on regressions, confidence to refactor, cleaner modular code, answers "how do we even know this code works" — testing as reproducibility evidence; covers unit/integration/system/regression/TDD taxonomy.
  - Slogan: "better software, better research" (Software Sustainability Institute).
- **What to cite:** Throwaway-tests → saved-suite argument; "You should not skip writing tests because you are short on time, you should write tests because you are short on time"; testing-types taxonomy for lesson framing.

## 13. The Turing Way — Reproducible Environments (env capture + containers)

- **URL:** https://book.the-turing-way.org/reproducible-research/renv
- **Type:** Authoritative community guide
- **Summary:**
  - Computational environment = OS + languages + package versions (semver MAJOR.MINOR.PATCH) + configs + hardware; Python 2 vs 3 integer-division anecdote shows env changes alter results.
  - Three stakeholders hurt by uncaptured envs: researchers (can't return to project), collaborators (minefield of bugs), science (publication disconnected from analysis).
  - Surveys package managers → virtual machines → **containers** (mobility of compute: "contain the entire software stack… reliably move it from system to system"); companion BinderHub chapter for executable environments.
- **What to cite:** "Mobility of Compute… ability to define, create, and maintain a workflow locally while remaining confident that the workflow can be executed elsewhere"; Python 2/3 `1/5` example — pairs with the Docker sources above.

## 14. The Turing Way / FAIR — FAIR Principles + provenance checklist

- **URL:** https://book.the-turing-way.org/reproducible-research/rdm/rdm-fair
- **Type:** Authoritative guide (Wilkinson et al. 2016, Sci. Data; FAIR4RS for software)
- **Summary:**
  - FAIR = Findable (PIDs + rich metadata), Accessible (clear access procedure; FAIR ≠ open), Interoperable, Reusable — "as open as possible, as closed as necessary".
  - Provenance to record per run: **data version (+ PID/checksum), code version (git SHA), environment (deps/Docker tag), parameters/seeds, timestamp, author, outputs** — from RDM/metadata/PID chapters in the same guide.
  - FAIR-softwware extensions (Chue Hong et al. 2022, Barker et al. 2022) + GREENER sustainability note.
- **What to cite:** FAIR expansion + "FAIR ≠ open"; Wilkinson et al. 2016 DOI 10.1038/sdata.2016.18; use the provenance field list as the lesson's run-logging template.

---

### Topic → source map (for lesson author)

| Lesson block | Primary | Supporting |
|---|---|---|
| Unit tests | #1, #2 | #12 |
| Data tests | #3, #4 | #5 |
| Seeds/determinism | #6 | #7 |
| Logging | #8, #9 | — |
| Containers | #10, #11 | #13 |
| Provenance/FAIR | #14 | #13 |
