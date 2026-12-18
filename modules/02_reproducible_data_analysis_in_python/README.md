---
title: Reproducible Data Analysis in Python
estimated_duration: "~3 hours"
prerequisites:
  - "Lesson 1: Life-Sciences Data and Problem Framing"
  - Working knowledge of Python and Git
domain_focus: Domain-agnostic engineering foundations
---

# Lesson 2: Reproducible Data Analysis in Python

## Learning Objectives

- Organize a scientific Python project into reusable source code, configuration, tests, and notebooks.
- Pin and reproduce a Python environment using `uv`.
- Distinguish what belongs in a notebook from what belongs in tested source code.
- Record data, code, environment, and analysis provenance for a small project.
- Produce a parameterized, reproducible report from a single command.

## Prerequisites

- Completion of Lesson 1
- Working knowledge of Python
- Familiarity with Git and the command line

## Theoretical Foundations

### Organizing a Scientific Python Project

A second reviewer clones the repository a month later and cannot tell which script produced `results/figure1.png`, which data file was input, or which package versions were used.

> **Standard project layout** is a fixed set of directories with one role each: `src/` holds reusable human-written code, `notebooks/` holds exploration narratives, `tests/` holds checks, `config/` holds parameters, `data/` holds immutable inputs and regenerable outputs, `reports/` holds rendered products.

How it works, in order:

1. Human-written inputs live in `src/`, `notebooks/`, `config/`, `README.md`, `pyproject.toml`.
2. Read-only inputs live in `data/raw/` and are never edited in place.
3. Generated products live in `data/processed/`, `data/interim/`, `results/` and are deletable and regenerable.
4. The root documents how to rebuild everything from raw inputs plus code.

A minimal layout for this course:

```text
project/
  pyproject.toml        # broad requirements + metadata
  .python-version       # pinned interpreter
  uv.lock               # exact resolved versions, committed
  README.md             # what this is + how to reproduce
  .gitignore            # what is never committed
  .env.example          # secret names without values
  config/params.yaml    # analysis parameters
  src/analysis/         # reusable functions (dataset.py, features.py, plots.py)
  notebooks/            # 01-initials-exploration.ipynb, numbered
  tests/                # test_logic.py + test_data.py
  data/raw/             # immutable, git-ignored if large
  data/processed/       # regenerable, git-ignored
  reports/report.qmd    # parameterized Quarto source
```

| Location | Holds | In Git? |
|---|---|---|
| `src/<package>/` | Reusable functions, importable | Yes |
| `notebooks/` | Exploration narrative, thin calls into `src/` | Yes, outputs cleared |
| `tests/` | Unit and data tests | Yes |
| `config/` + `pyproject.toml` | Parameters, dependencies | Yes |
| `data/raw/` | Original immutable inputs | Metadata/checksum yes, large bytes no |
| `data/processed/`, `results/` | Regenerable outputs | No, rebuild via command |
| `.venv/`, `__pycache__/`, `.ipynb_checkpoints` | Tool artifacts | Never |

Use the default; do not redesign from scratch. The `src/` layout prevents accidental import of the working copy and forces tests to run against the installed package. Keep tests outside the built wheel. Do not bundle large datasets in the package; fetch them with a downloader and record version plus checksum. Use relative paths from the project root (`data/raw/labs.csv`), never absolute paths. Name files machine-readable: lowercase, `-` or `_`, no spaces, numbered where order matters.

### Environment and Dependency Management with `uv`

The analysis runs on the author's laptop but fails on the reviewer's machine with `ImportError` or silently different numbers because `pandas==1.5` and `pandas==2.2` compute a default differently.

> **Pinned environment** is an interpreter version plus an exact version for every direct and transitive dependency, recorded in a lockfile and reinstallable byte-for-byte.

How `uv` implements it:

1. `pyproject.toml` states broad constraints (`pandas>=2.0`) and `requires-python`.
2. `.python-version` states the default interpreter (`3.12.3`).
3. `uv lock` resolves the full graph once and writes `uv.lock` (universal across Linux/macOS/Windows; never edit by hand; commit it).
4. `uv sync` installs exactly that subset into `.venv`. `uv run` checks lockfile freshness before every run.

```bash
uv init analysis-project && cd analysis-project
uv python pin 3.12.3
uv add "pandas>=2.0" scikit-learn pandera pytest
uv lock
uv sync --locked   # in CI and on a second machine: fail on drift, do not silently re-resolve
uv run python -c "import pandas; print(pandas.__version__)"
```

`--locked` errors instead of updating when `pyproject.toml` drifted from `uv.lock`. `--frozen` installs as-is without checking. `uv lock --check` is the pre-merge gate. `uv lock --upgrade-package pandas` is the explicit upgrade path; the lockfile never goes stale just because new versions were released.

Boundaries and trade-offs: `pip freeze > requirements.txt` mixes direct, transitive, and dev packages, is not portable across platforms, and leaves removed packages behind; `uv remove` cleans transitives. `uv` installs wheels from PyPI; it does not replace `conda` when the stack needs non-Python system libraries, compilers, or CLI tools bundled via channels. For full CUDA toolkits or geospatial stacks with CLI binaries, conda still applies. License trap to know: the Anaconda default channel is not free for large organizations; PyPI plus `uv` has no such condition. In Docker, copy only `pyproject.toml` plus `uv.lock` first, sync with `--locked`, then copy source, so dependency layers cache separately.

### Version Control with Git

The reviewer finds one commit named `fix stuff` containing 2,000 changed lines across code, data outputs, and notebook outputs, with no way to revert one logical change.

> **Minimum Git discipline** is one isolated change per commit with a machine-readable message, one task per branch, review via pull or merge request, and generated artifacts excluded via versioned ignore rules.

Mechanism in four parts:

#### Commits

A commit is a snapshot child of `HEAD` built from the staging area. Write a short subject line, a blank line, then a body explaining why, not how.

Use Conventional Commits so history is parseable and releasable:

```text
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

```bash
git add src/analysis/features.py tests/test_logic.py
git commit -m "fix(features): clip lab_value at detection limit

Prevents negative values after blank subtraction.
Refs: #42"
```

`feat:` is a new feature (minor bump), `fix:` is a bug fix (patch bump), `!` or `BREAKING CHANGE:` in the footer is a breaking change (major bump). Other types (`docs:`, `chore:`, `refactor:`, `test:`, `perf:`) are allowed. Keep the subject under ~72 characters, capitalized, no trailing period, at least three words. Amend only local commits.

Automation is allowed but does not replace judgment. `opencommit` drafts the message from the staged diff in Conventional Commits format; `openpurr` drafts the pull request title and description from the branch diff. Both are local-first when pointed at a local model and both require human editing before commit or push.

Installation paths differ per tool; follow the official docs (do not copy install commands from chat):

- `opencommit` install and config: <https://github.com/di-sukharev/opencommit> (`npm install -g opencommit`, `oco config set`, `oco hook set`).
- `openpurr` install and config: <https://github.com/ilypopv/openpurr> (`uv tool install openpurr` or `pipx install openpurr`, `opo setup`, `opo config describe/get/set`).
- Ollama install, CLI, and API: <https://ollama.com>, <https://docs.ollama.com/quickstart>, <https://docs.ollama.com/cli>.
- Hugging Face (model hub overview): <https://huggingface.co/docs/hub/index>.
- Model cards: `gemma4:e4b` (<https://ollama.com/library/gemma4:e4b>), `gemma4:26b` (<https://ollama.com/library/gemma4:26b>), `ornith-1.5:35b` (<https://ollama.com/library/ornith-1.5:35b>), `nemotron-3.5-lightning` (<https://ollama.com/library/nemotron-3.5-lightning>).

```bash
npm install -g opencommit
oco config set OCO_API_KEY=<your_api_key>
git add <files...> && oco
oco config set OCO_PROMPT_MODULE=conventional-commit  # or @commitlint
oco hook set   # optional prepare-commit-msg hook
```

For local development without sending diffs to a cloud vendor, point the same tool at a local endpoint. `OCO_AI_PROVIDER='ollama'` with a small model keeps prompts on the machine; `OCO_API_URL='http://localhost:11434/api/chat'` selects the endpoint. This is distinct from BYOK: BYOK means requests still go to a cloud provider but under the learner's own key, contract, and billing instead of the tool vendor's shared key. If data must not leave the machine, only a local model qualifies.

```bash
# Reference only — do not run model downloads during the lesson.
curl -fsSL https://ollama.com/install.sh | sh
ollama pull gemma4:e4b && ollama run gemma4:e4b
ollama ls && ollama ps
oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='gemma4:e4b'
oco config set OCO_API_URL='http://localhost:11434/api/chat'
```

Local-first PR drafting follows the same pattern:

```bash
uv tool install openpurr   # or pipx install openpurr
opo setup
opo                          # diff against main -> draft title + body
opo --base develop
opo review --commits 3       # summary after review changes
```

Paste the draft into `gh pr create --title ... --body ...` or the web form, then rewrite the why, risks, and where-to-look-first by hand. A good description states why the change exists, what changed, which files deserve attention, and what feedback is wanted. AI output is a starting point; the author remains responsible for accuracy.

#### Local model choice: small for commits, large for PRs

> Do not download models during the lesson. This section is awareness only: such tools exist, roughly what they cost in hardware, and which size fits which task.

Commit diffs are usually small (hundreds to a few thousand tokens), so a small local model is faster and sufficient. PR diffs are usually much larger than a single commit, so they need a larger model with a longer context window — only if the machine allows it. This course is not about hardware; the table below is a simple starting guide, not a tuning manual.

Ollama versus Hugging Face, briefly: Ollama is a local runner — it downloads a packaged model and serves it on `localhost:11434` for chat, API calls, and tools such as `oco` or `opo`. Hugging Face Hub is a catalog and hosting platform — it stores model weights, datasets, version history, and model cards, and lets teams share, evaluate, and download them. Rule of thumb: Ollama when the goal is to run a model locally with one command; Hugging Face when the goal is to find, compare, version, or publish a model or dataset. The two compose: many Ollama models originate from weights published on the Hub.

Use a small model for `opencommit`. `gemma4:e4b` (~4.5B effective params, 128K context, ~6.6 GB on disk) generates short messages quickly even on a laptop. Example (reference only, outside the lesson):

```bash
ollama pull gemma4:e4b
oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='gemma4:e4b'
```

Use a larger model for `openpurr`. `gemma4:26b`, `ornith-1.5-35b`, and `nemotron-3.5-lightning` are Mixture-of-Experts (MoE) models: simplifying strongly, they occupy device resources as a large model (all experts must be loaded into memory) but run at close to small-model speed per token (only a few experts activate per token). That combination fits large PR diffs with long context windows (256K to 1M claimed), provided the machine has a powerful processor and plenty of memory.

| Model | Use | Disk (Q4) | Comfort RAM | Intel / AMD | Apple M | Context |
|---|---|---|---|---|---|---|
| `gemma4:e4b` | Commits (`oco`) | ~6.6 GB | 16 GB | CPU works, slow; OK for short diffs | 8 GB tight, 16 GB comfort | 128K max |
| `gemma4:26b` (MoE, ~25B total / ~4B active) | PRs (`opo`) | ~17 GB | 32 GB+ | RTX 4090 24 GB class | 32 GB+ unified | 256K |
| `ornith-1.5:35b` (MoE, ~35B total / ~3B active) | Large PRs (`opo`) | ~22 GB | 48–64 GB | 24 GB VRAM with offload, slower | 48 GB+ unified (Max / Ultra) | 256K |
| `nemotron-3.5-lightning` (MoE, 30B / 3B active) | Large PRs, agents | ~25 GB (`mlx` ~23 GB) | 32–64 GB | RTX 3090/4090 24 GB | 32 GB+ unified, `30b-mlx` tag | 1M claimed, effective window limited by VRAM |

Rule of thumb: roughly 0.6 GB per 1B params at Q4 plus 1–2 GB overhead for context and OS; reserve twice the model size on disk; check `ollama ps` shows full GPU offload, otherwise speed collapses to CPU levels.

Large inputs need judgment. A staged Jupyter notebook (JSON with outputs and base64 images) or a monolithic file such as `uv.lock` produces a diff of tens of thousands of tokens: the small model will grind for a long time, load the machine, and return a washed-out summary. `opencommit` ignores `*-lock.*` and `*.lock` by default, but notebook outputs and other artifacts must be excluded manually via `.opencommitignore`. Keep commits small with `git add -p`, commit lockfiles separately with a hand-written one-liner without AI, and write large or sensitive diffs by hand or with a larger-context approach instead of forcing the small model through them.

#### Branches and merge requests

A branch is a movable pointer to a commit, not a directory copy, so feature branches are cheap. Follow a light branch workflow: create a short descriptive branch, commit isolated steps, open a request, review, merge, delete the branch.

```bash
git switch -c feat/clip-lab-values
git commit -m "feat(features): addclip function with limit parameter"
git push -u origin feat/clip-lab-values
gh pr create --title "feat(features): clip lab values" --body "Why... What... Risks..."
```

Good tone is small requests: one issue per request, ideally a few hundred lines and a handful of commits, with tests and no performance regression. Link issues with `Fixes #N` so merge closes them. Enable `Automatically delete head branches` in repository settings so merged heads do not accumulate; the same page offers `Restore branch` for the head of a closed request. New commits pushed to the head branch appear in the open request automatically.

#### Merge strategies

| Strategy | Result | Choose when |
|---|---|---|
| Merge commit (`--no-ff`) | All commits preserved plus an explicit merge point | Each commit is self-contained and worth keeping; granular `bisect` and per-commit revert matter |
| Squash and merge | Whole request becomes one commit on the base, fast-forward | Request is one logical change buried in WIP, typo, and fixup noise; a linear readable base is wanted |
| Rebase and merge | Commits replayed one by one on top of base, linear, new SHAs | Commits are already clean and a linear history without a merge point is wanted |

Squash when the request equals one logical change, the branch is short-lived and will be deleted, and the team wants one commit per request for easy scan and whole-request revert. Do not squash when each commit stands alone, when audit needs the real intermediate steps, when changelog tooling reads every commit message, or when the branch is long-running: squashed long-running branches diverge and resurrect already-merged commits in the next request with repeated conflicts. After a squash, always delete the source branch, because no merge commit links it back to the base. Team policy can be fixed at four levels: do not allow, allow, encourage, require.

#### Ignoring generated artifacts

`.gitignore` lists intentionally untracked files. Priority is command line, then `.gitignore` in the directory and parents, then `.git/info/exclude`, then the global excludes file. Already-tracked files are unaffected until removed from the index.

```bash
# .gitignore (start from the Python template, commit this file)
__pycache__/
*.py[codz]
build/ dist/ *.egg-info/
.venv/ venv/ .env
.coverage htmlcov/ .pytest_cache/ .ruff_cache/ .mypy_cache/
.ipynb_checkpoints
data/raw/ data/processed/ data/interim/
results/
```

```bash
git rm --cached data/processed/labs_clean.parquet  # stop tracking an artifact already committed
git check-ignore -v data/processed/labs_clean.parquet
git fetch --prune
```

Commit the ignore file itself so every clone shares the rules. Keep `.env` out of Git; commit `.env.example` with names only. Commit `uv.lock` for applications and course exercises; the only common exception is a published library, where locking is left to the consumer.

#### Cleaning merged branches

Classic cleanup works everywhere:

```bash
git branch --merged            # safe to delete, versus HEAD
git branch -d feat/clip-lab-values
git push origin --delete feat/clip-lab-values
```

The recent addition is a bulk flag, not a separate command. `git branch --delete-merged <pattern>` (Git 2.56.0, September 2026) removes local branches whose tip is reachable from their configured upstream. Preview first; the flag understands remote patterns and candidate filters and refuses worktree branches, missing upstreams, and ambiguous push configs unless overridden per branch.

```bash
git branch --forked origin
git branch -vv   # `behind 1` against origin/main means already merged
git branch --delete-merged 'origin/*' 'topic-*' --dry-run
git branch --delete-merged origin
git config branch.<name>.deleteMerged false  # protect one branch from bulk cleanup
```

Require Git 2.56 or newer only for the demo of the new flag; the classic recipe plus `fetch --prune` plus automatic head-branch deletion covers everyone else.

### Separating Notebooks from Reusable Source Code

A notebook contains 40 cells of cleaning, modeling, and plotting with no importable function, so a second analysis copies cells by hand and diverges within a week.

> **Boundary rule:** anything executed twice, tested, reviewed, or imported belongs in a `.py` module under `src/`; the notebook keeps only narrative, parameter display, and thin calls into that module.

Move code into `src/` when it is a function with inputs and outputs, reused across notebooks, needs a test, or needs review as a diff. Keep in the notebook the question being asked, the parameter values for this run, and the interpretation of each output. Duplicated notebook code refactored into `from analysis.features import clip_lab_value` plus `%autoreload 2` during exploration is the standard bridge pattern.

Risks of leaving logic only in cells: functions close over notebook globals and carry hidden state, outputs cannot be unit-tested, and line-based diffs of `.ipynb` JSON are unreadable without a notebook-aware tool. Avoid `%autoreload` as a permanent crutch; it obscures which version of the code produced a value.

### Configuration and Parameterization

Thresholds, file paths, and model settings are hard-coded across five cells, so changing the detection limit means editing code in five places and missing one.

> **Externalized parameter** is a value read from configuration or the command line at run time, never embedded as a literal in analysis logic.

Ladder of mechanisms, simplest first:

1. A params cell at the top of the notebook for exploration defaults.
2. `argparse` for small scripts: `parser.add_argument("--limit", type=float, default=0.5)` plus `parse_args()`, with `--help` generated.
3. A YAML file plus a loader for experiments: `config/params.yaml` holding `detection_limit: 0.5`, `test_size: 0.2`, `random_seed: 42`.
4. A composition framework for sweeps only when the simple file demonstrably fails; hierarchical configs with command-line overrides and multirun are the escalation, not the default.
5. A `parameters`-tagged cell for paper-style execution, where the runner injects an `injected-parameters` cell with overrides.

Secrets follow a stricter rule: configuration that varies between deploys (credentials, resource handles) lives in environment variables, never in code. The litmus test is that the codebase could be opened publicly without leaking credentials. For local convenience, `.env` holds values and `load_dotenv()` exposes them via `os.environ` without overwriting existing variables; `dotenv_values()` returns the layering as a dict. Commit `.env.example`, ignore `.env`.

Boundaries: do not promote a one-off threshold to a framework; do not demote credentials to a YAML file committed to Git. Grouped environment sections (`development:` / `production:` inside one file) do not scale; prefer one orthogonal variable per setting.

### Random Seeds and the Limits of Determinism

Two runs of the same train-test split give different validation scores and nobody can say which commit improved the model.

> **Seeded run** is an execution where every pseudorandom generator is initialized from a recorded integer, so the same code plus the same data plus the same environment yields the same sequence.

```python
import numpy as np

rng = np.random.default_rng(42)
blank = rng.normal(loc=0.0, scale=0.1, size=100)
```

For estimators and splitters, pass an integer (`random_state=42`) rather than `None`: an integer reproduces the same result on every `fit` or `split`, while `None` or a shared mutable instance consumes entropy and diverges. Remove `random_state=None` for any result that will be compared, reported, or tested.

Seeding does not guarantee what it is often assumed to guarantee. It does not freeze library versions: a bug fix can change predictions on the same data with the same seed. It does not guarantee bit-identical streams across major versions. It does not make GPU reductions deterministic by itself, does not fix unseeded dependencies (data shuffling in another library, OS entropy when no seed is passed), and pseudorandom generators are for simulation, not cryptography. Record the seed alongside the environment; a seed without a lockfile reproduces nothing.

### Logging

A pipeline prints 200 lines with `print()`, and after a failure nobody can tell whether a message was routine progress, a recoverable warning, or the fatal error.

> **Minimum logging** is module-level loggers emitting timestamped records at explicit levels to a configured destination, replacing ad hoc `print()` for everything except final CLI output.

```python
import logging

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
)
logger = logging.getLogger(__name__)
logger.info("Loaded %d rows from %s", n_rows, path)
```

| Call | Use for |
|---|---|
| `logger.debug()` | Step-by-step internals, shapes, seeds |
| `logger.info()` | Normal progress: rows loaded, params used, outputs written |
| `logger.warning()` | Recoverable anomaly: clipped values, missing visits |
| `logger.error()` / `logger.exception()` | Failure; `exception()` only inside a handler |
| `print()` | Final CLI output for the user, not pipeline telemetry |
| `warnings.warn()` | Deprecation or caller-facing API misuse |

Never instantiate `Logger` directly; always `logging.getLogger(__name__)` so hierarchy plus propagation apply. Log parameters, seeds, input checksums, and output paths at `INFO` so a run can be reconstructed from its log. Libraries log to `NullHandler` and let the application configure handlers.

### Unit Tests and Data Tests

A helper clips negative lab values, and a later refactor silently reintroduces them; separately, a new data extract contains null `subject_id` values and the pipeline aggregates them into a phantom subject.

> **Unit test** checks code logic: given fixed inputs, the function returns the expected outputs. **Data test** checks data properties: given a dataframe, it satisfies schema, range, uniqueness, and nullability contracts at pipeline entry and exit.

```python
# tests/test_logic.py — unit test (pytest)
import numpy as np

from analysis.features import clip_lab_value


def test_clip_lab_value_clips_negatives():
    got = clip_lab_value(np.array([-1.0, 0.3, 2.0]), limit=0.0)
    assert list(got) == [0.0, 0.3, 2.0]


def test_proportions_sum_to_one():
    assert (0.1 + 0.2) == __import__("pytest").approx(0.3)
```

The `assert` introspects and diffs on failure; `pytest.raises` checks expected exceptions; `pytest.approx` compares floats and arrays. One test covers one behavior; fixtures hold reusable setup; `parametrize` holds matrices of cases; returning a value from a test never passes it.

```python
# tests/test_data.py — data test (pandera)
import pandera.pandas as pa
from pandera import Check, Column, DataFrameSchema

schema = DataFrameSchema(
    {
        "subject_id": Column(str, nullable=False, unique=True),
        "visit_date": Column("datetime64[ns]", nullable=False),
        "lab_value": Column(float, Check.ge(0.0), nullable=True),
    }
)

def test_subject_table_conforms(valid_subject_table):
    schema.validate(valid_subject_table)
```

Define the schema once and validate every entry and exit point so bad data fails fast with a structured report. Checks run after dtype validation. Heavier checkpoint plus documentation frameworks exist for production suites; the lightweight in-process schema is the course default. Testing rationale applies equally to both: convert throwaway print-checks into saved re-runnable suites, because untested code makes results unreliable and blocks safe refactoring.

### Notebook Hygiene

The notebook runs only on the author's machine because cell 12 depends on a variable set in a deleted cell 7 and re-running top to bottom raises `NameError`.

> **Hygienic notebook** is a short, top-down document that reproduces from a clean kernel via `Restart & Run All`, with parameters at the top, no hidden state, and cleared outputs before commit.

Rules:

1. Habitually `Restart & Run All`. The kernel holds computation state; restarting resets it. This is the only reliable cure for out-of-order execution and stale variables.
2. Keep notebooks short. One question per notebook; extract shared code to `src/`.
3. Put parameters in a cell at the top. No buried literals.
4. Clear outputs before committing. Outputs bloat diffs and leak data.
5. Name notebooks with number, initials, description (`01-jd-explore-labs.ipynb`).
6. Remember the kernel survives closing the browser; reopening reconnects to the same state. Shut down stray kernels; use `jupyter trust` deliberately after pulling someone else's notebook with HTML or JavaScript output.

Notebooks are JSON, so plain `git diff` shows noise. A notebook-aware diff renders structural diffs of inputs, outputs, and images, turns merge conflicts into a valid notebook with markers plus a web resolution tool, and plugs into Git so plain `git diff` and `git mergetool` route `.ipynb` files through it. Install it once per machine; it does not change the lesson's rule that reusable logic still moves to `.py`.

### Reproducible Reporting with Quarto

The final numbers live in chat messages and screenshots because nobody can regenerate the report the supervisor asked for last Tuesday.

> **Parameterized report** is a source-controlled `.qmd` or `.ipynb` template plus a parameter file that renders to HTML or PDF from one command, with execution recorded in the document.

Declare parameters once. In Jupyter-flavored sources the first code cell carries the `parameters` tag with defaults; the runner injects an `injected-parameters` cell with overrides. In plain-text sources the YAML header carries a `params:` mapping. Render with overrides:

```bash
quarto render reports/report.qmd -P detection_limit:0.5 -P test_size:0.2
quarto render reports/report.qmd --execute-params config/params.yaml
quarto render reports/report.ipynb --execute -P seed:42
```

`.ipynb` inputs do not execute on render unless asked: pass `--execute` or set `execute: enabled: true` in the header. Control execution per document (`execute:`, `echo: false`, `cache: true`, `freeze: true`) and per cell. Think template-as-function: the template is the function, parameters are the input, each rendered report is one call. The soil-health program that rendered 300-plus farmer reports from one template by sweeping a parameter file is the canonical image. Caveat: interdependent parameters do not recompute each other automatically; if `b` derives from `a`, recompute `b` explicitly after override.

### Container Concepts and the Provided Docker Image

`uv sync --locked` reproduces the Python layer, but the reviewer's system `glibc`, compiler, or R dependency still shifts results.

> **Container** is a self-contained, isolated, portable process image: one immutable package of files, binaries, libraries, and configuration that runs identically on a laptop, CI runner, or cloud host by sharing only the host kernel.

An image is a read-only template composed of layers; each layer is a filesystem diff and only changed layers rebuild. A container is one running instance of an image. Containers are lighter than virtual machines because they share the kernel instead of virtualizing hardware.

The course's provided image is the frozen baseline: OS plus system libraries plus Python plus the teaching stack, versioned by tag. It solves "works on my machine" above the Python layer and gives every learner the same starting line. It does not replace per-project pinning: the project still commits `pyproject.toml`, `.python-version`, and `uv.lock` on top of the image.

Official install pattern inside the image:

```dockerfile
COPY --from=ghcr.io/astral-sh/uv:0.12.24 /uv /uvx /bin/
COPY pyproject.toml uv.lock ./
RUN uv sync --locked --no-install-project
COPY . .
RUN uv sync --locked
CMD ["uv", "run", "my_app"]
```

Pin the installer image by tag or digest for reproducible builds. Never bake `.venv/` into the image context: list it in `.dockerignore` and recreate it inside. Mount the cache directory during build and compile bytecode for faster cold starts. For workspaces add `--no-install-workspace` to the intermediate layer.

### Recording Provenance

The analysis is correct but unpublishable because nobody recorded which data snapshot, which commit, or which parameters produced the submitted figure.

> **Provenance record** is the minimal metadata that re-executes or audits a run: data version plus checksum, code version, environment identifier, parameters plus seeds, timestamp, author, and output locations.

Write one small run log per execution (YAML, JSON, or the Quarto header plus log tail):

```yaml
run_id: 2026-10-09T09-00-00Z_jd_clip05
data: data/raw/labs.csv@sha256:9f2c...  # never edit raw; version the snapshot
code: git-sha: a3f9c1d2
env: uv.lock-sha: 71bd... + image: course-image:2026.10
params: config/params.yaml@detection_limit=0.5, seed=42
started: 2026-10-09T09:00:00Z by jd
outputs: data/processed/labs_clean.parquet, reports/report.html
```

Findable means a persistent identifier plus rich metadata; accessible means a clear retrieval procedure. FAIR does not mean open: sensitive inputs can be findable and reusable under control ("as open as possible, as closed as necessary"). Reproducible (same data, same analysis, same answer) is necessary but not sufficient for correct; replicate, stress-test, and generalize before trusting a result.

## Practical / Code Implementation

The following pair shows the same lab-cleaning step done two ways. The first block demonstrates fragile exploration: hard-coded paths, no seed, `print()` telemetry, logic trapped in cells, no checks. The second block demonstrates the course baseline: reusable function, external config, logging, tests, and a one-command report.

Fragile exploration. This block demonstrates hard-coded literals and untestable cell logic.

```python
# Fragile: absolute path, buried threshold, no seed, print telemetry
import pandas as pd

df = pd.read_csv("/Users/jd/Downloads/labs.csv")  # breaks on any other machine
df = df[df["lab_value"] > 0.5]  # what is 0.5? detection limit? typo?
print(df.head())  # no levels, no timestamps, lost after kernel dies
df.to_csv("clean.csv", index=False)  # overwrites silently, no schema check
```

Robust baseline. This block demonstrates the same step as an importable function with config, logging, and seed control.

```python
# src/analysis/features.py — Robust: pure function, explicit params, logged
import logging

import numpy as np
import pandas as pd

logger = logging.getLogger(__name__)


def clip_lab_value(values: pd.Series, limit: float) -> pd.Series:
    """Clip lab measurements at the assay detection limit."""
    n_clipped = int((values < limit).sum())
    logger.info("Clipping %d of %d lab_value rows at limit=%s", n_clipped, len(values), limit)
    return values.clip(lower=limit)


def split_by_subject(
    table: pd.DataFrame, test_size: float = 0.2, seed: int = 42
) -> tuple[pd.DataFrame, pd.DataFrame]:
    """Split one-row-per-subject table by subject_id with a fixed seed."""
    rng = np.random.default_rng(seed)
    ids = table["subject_id"].unique()
    rng.shuffle(ids)
    n_test = max(1, int(len(ids) * test_size))
    test_ids = set(ids[:n_test])
    mask = table["subject_id"].isin(test_ids)
    return table.loc[~mask].reset_index(drop=True), table.loc[mask].reset_index(drop=True)
```

The function names the fix in code: the limit is a parameter instead of a buried literal, paths come from config, randomness comes from an explicit seed, and progress goes to a leveled logger instead of `print()`.

```python
# tests/test_data.py — Robust: schema catches bad extracts at entry
import pandera.pandas as pa
from pandera import Check, Column, DataFrameSchema

schema = DataFrameSchema(
    {
        "subject_id": Column(str, nullable=False, unique=True),
        "visit_date": Column("datetime64[ns]", nullable=False),
        "lab_value": Column(float, Check.ge(0.0), nullable=True),
    }
)


def test_clean_table_conforms(clean_subject_table):
    schema.validate(clean_subject_table)
```

The schema test fails fast on null or duplicated `subject_id` values and negative `lab_value` entries before they become a phantom subject in the aggregate.

One-command reproduction from a clean checkout:

```bash
git clone <repo> && cd project
uv python pin 3.12.3 && uv sync --locked
uv run pytest -q
uv run python -m analysis.run --config config/params.yaml
quarto render reports/report.qmd --execute-params config/params.yaml
```

Each line earns its place: pin plus sync restores the environment, `pytest` proves logic and data contracts, the module entry point rebuilds processed data with logged params and seeds, and the final render rebuilds the report from the same parameter file.

## Real-World Life Sciences Case Study

The reviewing statistician cannot reproduce the submitted chemosensitivity signature from the provided code and data, blocking a decision to open a trial.

The analysis team reports a gene-expression signature predicting chemotherapy response, derived from a cell-line panel and proposed as the stratification rule for the next 110-subject study. The reviewing statistician reruns the scripts on the archived inputs and gets different gene lists. Forensic reanalysis (over 1,500 hours in the published account) finds the failure modes that define this lesson: off-by-one index shifts moving every gene by one row, swapped row and column labels, probe sets from a chip model absent from the methods, undocumented preprocessing, and no frozen environment. The pattern is not isolated: in oncology target validation only about 20-25 of 100 published findings reproduced in-house even on exact protocol repeats, only 6 of 53 landmark preclinical findings confirmed before development programs, and more than 70% of 1,576 surveyed scientists failed to reproduce another team's experiment with over half failing on their own. In single-cell analysis the same mechanism appears at smaller scale: one standard pipeline run under two mainstream frameworks with defaults agrees on highly variable genes at Jaccard 0.22 and on clustering at ARI 0.53, and aligner versions counting intronic reads differently rebuild the count matrix from identical FASTQ files.

The decision facing the review team is binary: lock the signature and open enrollment, or return it for confirmatory reanalysis. The reproducible baseline that would have prevented the failure is the checklist from this lesson applied before any human-study decision: immutable `data/raw/` plus scripted normalization with dimension asserts catching the one-row shift, label-mapping tests catching the swap, versioned chip definitions, a committed `uv.lock` plus interpreter pin plus reference-genome and aligner versions, recorded seeds for every stochastic step, an independent rerun by a second analyst from a clean checkout via the single render command, and a provenance record linking the reported figure to data checksum, code SHA, environment, and parameters. Until that rerun returns the reported answers from the archived inputs, enrollment stays closed.

## Summary & Exercises

### Summary Checklist

- [ ] I can lay out a project with separated source, config, tests, and notebooks.
- [ ] I can pin and restore an environment.
- [ ] I can write at least one data test and one unit test for an analysis step.
- [ ] I can produce a report from a single reproducible command.

Before moving on, you should be able to check each box against an artifact in your exercise repository: the tree, the lockfile restore, the two passing tests, and the rendered report.

### Exercises

_To be added._

### Scope Boundary

Advanced continuous-integration setups, distributed execution, model serving, and complex data-versioning platforms are introduced only as optional extensions, not core material.

### Knowledge Check

_To be added._
