<!-- Collected 2026-10-16 via course-review-intern agent. Verbatim report; see synthesis.md for merged verdict. -->

## Review: Lesson 2 as intern
Simulated reading: 5800 prose words + 215 code lines at 140 wpm (+0 skim words) = 46.0 min
Budget check: OVERFLOWS the 30-45 min reading budget
Scores: Accessibility 4/10; Usefulness 6/10; Validity N/A (out of scope); Overall 5/10
Top-3 confusing points:
1. Local-AI commit tooling digression — I got lost at `oco config set OCO_AI_PROVIDER='ollama' OCO_MODEL='gemma4:e4b'` and the table row ``gemma4:26b` (MoE, ~25B total / ~4B active) | PRs (`opo`) | ~17 GB | 32 GB+``. Terms `MoE`, `Q4`, `VRAM`, `unified`, `offload` are used but never defined. WHY this is in a reproducibility lesson is unclear, and the warning `Do not download models during the lesson. This section is awareness only` left me unsure what I should actually try vs skip.
2. Environment flags blur together — `uv sync --locked   # in CI and on a second machine: fail on drift, do not silently re-resolve` vs ``--frozen` installs as-is without checking. `uv lock --check` is the pre-merge gate.` I cannot tell when to use `--locked` vs `--frozen` vs `--check`, and `transitive dependency` in `> **Pinned environment** is an interpreter version plus an exact version for every direct and transitive dependency` was never defined. What is the one first command I should run on a fresh clone?
3. Git + schema vocabulary assumes too much — `Squash when the request equals one logical change, the branch is short-lived and will be deleted` and `git branch --delete-merged 'origin/*' 'topic-*' --dry-run` plus `Column(str, nullable=False, unique=True)` and `Check.ge(0.0)`. I know basic `git add/commit` but `squash`, `rebase`, `HEAD`, `staging area`, `NullHandler`, `Pandera`, `Check/Column` are never defined first. The `quarto render reports/report.qmd -P detection_limit:0.5 -P test_size:0.2` `-P key:value` syntax also confused me — is the `:` part of Quarto or a typo?
Open questions:
- After reading, what is the single first thing I should try — `uv python pin 3.12.3 && uv sync --locked`, or the `git clone <repo> && cd project` + `uv run pytest -q` block at the end?
- Do I need Docker / the `course-image:2026.10` and `COPY --from=ghcr.io/astral-sh/uv:0.12.24 /uv /uvx /bin/` to do the exercise, or is `uv` alone enough on my laptop?
- Looks suspicious to me (no verdict, out of scope, max two): (a) `git branch --delete-merged` requiring `Git 2.56.0, September 2026` — version number looks newer than what I have; (b) `1M claimed` context for `nemotron-3.5-lightning` — sounds too large to be real on a laptop.
Verdict: REVISE — clear WHY (lost `results/figure1.png` story) but core baseline is buried under undefined expert tooling that an intern cannot follow top-to-bottom.
