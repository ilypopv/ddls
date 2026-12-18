<!-- Collected 2026-10-16 via course-review-senior agent. Verbatim report; see synthesis.md for merged verdict. -->

## Review: Lesson 2 as senior
Simulated reading: 4600 prose words + 182 code lines at 230 wpm (+0 skim words) = 22.4 min
Budget check: FITS the 30-45 min reading budget
Scores: Accessibility 8/10; Usefulness 7/10; Validity 6/10; Overall 6/10
Top-3 confusing points:
1. `git branch --forked origin` and `git branch --delete-merged 'origin/*' 'topic-*' --dry-run` — I do not recognise `--forked` or `--delete-merged <pattern> --dry-run` as real `git branch` flags. Quoted as `Git 2.56.0, September 2026` novelty. If hallucinated, every learner copy-paste fails; if real, it requires a weeks-old Git no CI image has. Lesson says `Require Git 2.56 or newer only for the demo` but still teaches non-portable syntax as baseline.
2. `data/raw/ is immutable, git-ignored if large` + table `data/raw/ | Original immutable inputs | Metadata/checksum yes, large bytes no` vs `.gitignore` listing `data/raw/ data/processed/ data/interim/` — with that ignore rule you cannot commit the checksum/metadata either unless you add `!*.sha256 / !*.dvc / !README` exceptions. As written the provenance record `data: data/raw/labs.csv@sha256:9f2c... # never edit raw; version the snapshot` has nowhere versioned to live.
3. `The src/ layout prevents accidental import of the working copy and forces tests to run against the installed package. Keep tests outside the built wheel.` — true only with packaging config (`[build-system]`, `[tool.hatch.build.targets.wheel]`, `package-dir = "src"` / install of `analysis-project`) which is never shown. Without it `from analysis.features import clip_lab_value` fails after `uv sync --locked`, so the claimed import bridge `from analysis.features import clip_lab_value plus %autoreload 2` does not work from a clean checkout.
Open questions:
- Is `uv.lock (universal across Linux/macOS/Windows...)` guaranteed, or does universal resolution need `--universal` / break with platform-specific wheels (CUDA, geospatial CLI binaries the lesson itself exempts)?
- Does `uv run checks lockfile freshness before every run` hold for all `uv run` invocations, or only when `--locked/--frozen` semantics apply? What is the exact failure a second analyst sees on drift?
- Which notebook-aware diff/mergetool is meant by `A notebook-aware diff renders structural diffs... and plugs into Git` — `nbdime`? Without name + `git config diff.ipynb.textconv / mergetool` lines this is un-actionable and diffs stay noisy.
- Why does a reproducibility baseline spend ~60 lines on `opencommit`/`openpurr`/Ollama (`gemma4:e4b`, `ornith-1.5:35b`, `nemotron-3.5-lightning`, RAM/disk table) plus `curl -fsSL https://ollama.com/install.sh | sh`? These model IDs look version-fragile/fictional and will rot in months; per `01_course_plan.md` §6 Lesson 2 scope and §11 exclusions this is scope creep versus `Advanced CI... introduced only as optional extensions`.
Verdict: REVISE — fix git-flag verifiability, gitignore-vs-checksum contradiction, and src-install config before shipping engineering baseline
