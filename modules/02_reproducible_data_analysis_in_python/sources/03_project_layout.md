# Sources: Organizing a Scientific Python Project (Lesson 2)

All URLs verified via webfetch on 2026-10-09. Redirects handled (none pending).

---

## 1. PyPA — src layout vs flat layout (official packaging docs)

- **URL:** https://packaging.python.org/en/latest/discussions/src-layout-vs-flat-layout/
- **Type:** Official docs (Python Packaging Authority / PyPA)
- **Summary:**
  - Defines flat layout (import package in repo root) vs src layout (`src/<package>/`).
  - src layout requires install (editable install for dev); flat layout runs without install.
  - src layout prevents accidental import of in-development copy (cwd is first on `sys.path`) and avoids packaging misconfiguration (missing files in sdist/wheel).
  - src layout enforces that editable installs only import what was meant to be importable; flat layout can mask broken installs.
  - Includes workaround (`__main__.py` + `sys.path` prepend) for running CLI from source tree under src layout.
- **What to cite:** The 3-bullet behaviour comparison table; the two directory trees; recommendation baseline "when uncertain, prefer src".

## 2. PyPA — Packaging Python Projects tutorial (official)

- **URL:** https://packaging.python.org/en/latest/tutorials/packaging-projects/
- **Type:** Official tutorial (PyPA)
- **Summary:**
  - Canonical minimal project: `packaging_tutorial/src/example_package/ + pyproject.toml + README.md + LICENSE + tests/`.
  - Directory name should match import package name; empty `__init__.py` still recommended as regular package.
  - `pyproject.toml` `[project]` metadata fields: name, version, authors, description, readme, requires-python, classifiers, license; `[build-system]` requires + build-backend (Hatchling default, also setuptools/Flit/PDM/uv-build).
  - Build with `python -m build` → `dist/*.tar.gz` (sdist) + `*.whl`; upload via twine (TestPyPI for practice).
  - `tests/` placeholder kept outside import package, empty for now.
- **What to cite:** Minimal src-layout tree and `pyproject.toml` example as the "smallest correct package" reference for the lesson.

## 3. pyOpenSci — Python Package Structure & Layout

- **URL:** https://www.pyopensci.org/python-package-guide/package-structure-code/python-package-structure.html
- **Type:** Community authority guide (pyOpenSci peer-review standard)
- **Summary:**
  - Strongly recommends `src/<package>/` for new packages; flat layout documented because NumPy/SciPy/Matplotlib/pandas/scikit-learn still use it (migration cost too high, complex compiled builds).
  - Full repo tree: root docs (`README, CHANGELOG, CODE_OF_CONDUCT, CONTRIBUTING, LICENSE`), `pyproject.toml`, `src/<pkg>/`, `tests/`, `docs/`.
  - Tests must run against the *installed* package, not the working directory (PYTHONSAFEPATH note); keep `tests/` out of the wheel by default.
  - Do not ship test datasets in the wheel — host on Zenodo/Figshare, fetch with Pooch.
  - Allows `src/<pkg>/tests/` only for small suites users must run locally.
- **What to cite:** src-vs-flat decision matrix for science (beginner → src; legacy compiled stack → flat); tests-outside-wheel rule; Pooch-over-bundled-data rule.

## 4. Cookiecutter Data Science v2 (DrivenData) — directory structure

- **URL:** https://cookiecutter-data-science.drivendata.org/
- **Type:** De-facto standard template (DrivenData, `ccds` / `pipx install cookiecutter-data-science`)
- **Summary:**
  - Standard analysis layout: `data/{raw,external,interim,processed}/`, `notebooks/`, `{{module_name}}/`, `models/`, `reports/figures/`, `references/`, `docs/`, `Makefile`, `pyproject.toml`, `requirements.txt`.
  - Notebook naming convention: `<number>-<initials>-<description>` (e.g. `1.0-jqp-initial-data-exploration`).
  - `{{module_name}}/` scaffold: `config.py, dataset.py, features.py, modeling/{train,predict}.py, plots.py`.
  - v2 is configurable: environment manager (conda/uv/pixi/poetry/none), dependency file, testing, linting (ruff default), docs (mkdocs), license, dataset storage (S3/Azure/GCS).
  - Entry point is `ccds` CLI, not bare `cookiecutter`.
- **What to cite:** The full directory tree verbatim (with `->` annotations); naming convention; "adapt the default, don't redesign from scratch" framing.

## 5. Cookiecutter Data Science — Opinions (rationale page)

- **URL:** https://cookiecutter-data-science.drivendata.org/opinions/
- **Type:** Authoritative rationale / philosophy (DrivenData)
- **Summary:**
  - Analysis = DAG: never edit raw data (esp. manually/Excel); raw + external immutable → interim → processed; anyone must reproduce final products from code + raw only.
  - `data/` in `.gitignore` by default; GitHub 50/100 MB limits; large data via S3/Azure/GCS + sync tools (awscli/s5cmd/azcopy/gcloud/cloudpathlib/fsspec) or Git-LFS.
  - Notebooks for exploration/communication, `.py` for repetition: refactor duplicated notebook code into the package; `%autoreload 2` + `from {{module}}.data import make_dataset` pattern; `nbautoexport` for diffable notebooks.
  - Environment-first: conda (Miniforge) or Python-only managers; Docker/Vagrant + pip-tools/conda-lock for strict pins; `make` for DAG steps (alternatives: Airflow/Luigi/Snakemake/Prefect/Dagster/Joblib).
  - Secrets/config out of git: `.env` + python-dotenv + `~/.aws/credentials` profiles; Twelve-Factor App reference.
- **What to cite:** "Raw data is immutable" + do/don't lists; "notebooks vs source files" quote block; `.env`/dotenv snippet; DAG + Makefile argument.

## 6. Patrick Mineault — Good Research Code Handbook: Set up your project

- **URL:** https://goodresearch.dev/setup.html
- **Type:** Authoritative handbook (research-code bestseller, CC-BY 4.0)
- **Summary:**
  - Default rule: one project = one paper = one folder = one git repo; git + GitHub from minute one; one commit = one unit of work.
  - Minimal skeleton `mkdir {data,docs,results,scripts,src,tests}` + `.gitignore + environment.yml + README.md`; `data/` and heavy `results/` not in git.
  - Conda env per project (`conda create/activate`, `conda env export > environment.yml` for reproducibility vs hand-written portable env file).
  - `sys.path.append(...)` anti-pattern (brittle, unportable, breaks IDE completion) vs `pip install -e .` with minimal `setup.py` + `src/__init__.py` (`find_packages()`).
  - `true-neutral-cookiecutter` (`gh:patrickmineault/true-neutral-cookiecutter`) automates the skeleton; points to CCDS for heavier DS template.
- **What to cite:** Folder/file role table (`data/docs/results/scripts/src/tests`); `.gitignore` starter (`*.egg-info`, `data`); editable-install 5-step recipe as minimal-good-structure demo.

## 7. Earth Data Science (Earth Lab, CU Boulder) — Best practices for organizing open reproducible science

- **URL:** https://earthdatascience.org/courses/intro-to-earth-data-science/open-reproducible-science/get-started-open-reproducible-science/best-practices-for-organizing-open-reproducible-science/
- **Type:** University course text (open textbook, CC BY-SA 4.0, DOI 10.5281/zenodo.3382162)
- **Summary:**
  - 6 rules: machine-readable names; lowercase consistency (cross-OS case-sensitivity trap: `my-file.txt` vs `My-File.txt`); numbered expressive dirs (`01-code-scripts, 02-raw-data, …`); expressive file names; top-level README (+ CONTRIBUTING); no proprietary formats (CSV/TXT over XLS/DOC).
  - Numbered + slug style (`-`/`_`, no spaces) makes projects sortable and script-parseable (batch processing, date-prefixed files).
  - Organized-vs-chaotic side-by-side trees — excellent classroom visual.
  - Jennifer/MATLAB-license case study: lost license = lost analysis; motivates open formats + organization.
- **What to cite:** 6-rule checklist; naming examples (good vs bad); organized-vs-messy comparison table; MATLAB case study for "why it matters".

## 8. Utrecht University — Workshop Computational Reproducibility: Project Setup

- **URL:** https://utrechtuniversity.github.io/workshop-computational-reproducibility/chapters/project-setup.html
- **Type:** University workshop (research compendium method, Turing Way-linked)
- **Summary:**
  - Project = self-contained research compendium (Turing Way): single root folder with everything needed to reproduce.
  - Folder semantics: RO (read-only: `data/raw`), HW (human-written: `src/`, `docs/`), PG (project-generated, deletable + regenerable: `data/processed,temp`, `results/figures,output`).
  - Ready-to-clone Python template (github.com/UtrechtUniversity/simple-python-template): `.gitignore + CITATION.cff + LICENSE.md + README.md + requirements.txt + data/{raw,processed,temp} + docs/{manuscript,reports} + results/{figures,output} + src/`.
  - Naming conventions table (snake_case/kebab-case/PascalCase/camelCase) + relative-paths-only rule with Python/R/MATLAB snippets (`pd.read_csv("data/file.csv")`, IDE workspace = project root).
  - Explicit git rule: all project data ignored by git (`data` in `.gitignore`).
- **What to cite:** RO/HW/PG classification; Python "good enough project" tree; relative-vs-absolute path example; CITATION.cff + LICENSE.md starter trio.
