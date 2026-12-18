<!-- Collected 2026-10-16 via course-review-middle agent. Verbatim report; see synthesis.md for merged verdict. -->

## Review: Lesson 2 as middle
Simulated reading: 4250 prose words + 181 code lines at 200 wpm (+0 skim words) = 24.0 min
Budget check: FITS the 30-45 min reading budget
Scores: Accessibility 6/10; Usefulness 8/10; Validity N/A (out of scope); Overall 7/10
Top-3 confusing points:
1. Long AI-commit-tool detour breaks Monday relevance: `Automation is allowed but does not replace judgment. 'opencommit' drafts the message... 'openpurr' drafts the pull request...` through `Do not download models during the lesson.` plus the hardware table `| 'gemma4:e4b' | Commits ('oco') | ~6.6 GB | 16 GB |...|` and `ollama pull gemma4:e4b` / `opo review --commits 3` — which of this is required for reproducibility vs awareness-only, and what do I actually do Monday if I have no local model?
2. Data-test example contradicts my daily labs shape: `"subject_id": Column(str, nullable=False, unique=True),` alongside `"visit_date": Column("datetime64[ns]", nullable=False),` — one subject normally has many visits, so unique `subject_id` would reject normal longitudinal `labs.csv`; is the fixture one-row-per-subject, and if so why carry `visit_date`? Same tension in `def split_by_subject(table: pd.DataFrame, test_size: float = 0.2, seed: int = 42)` with `"""Split one-row-per-subject table by subject_id..."""`.
3. Notebook-to-src boundary leaves the weekly-repeat case uncovered: `anything executed twice, tested, reviewed, or imported belongs in a '.py' module under 'src/';` plus `Duplicated notebook code refactored into 'from analysis.features import clip_lab_value' plus '%autoreload 2'` then `Avoid '%autoreload' as a permanent crutch;` — my Monday exploration becomes next week's repeat; when exactly do I extract, and there is nowhere to practise because `Exercises: _To be added._` and `Knowledge Check: _To be added._`.
Open questions:
- For `uv sync --locked` vs conda boundary — `it does not replace 'conda' when the stack needs non-Python system libraries` — how do I decide Monday for a geospatial/CUDA stack, and what goes in `pyproject.toml` vs environment file?
- Looks suspicious (no verdict): `git branch --delete-merged <pattern>` `(Git 2.56.0, September 2026)` — I have never seen this flag; is this required or can I stay on `git branch --merged` + `git branch -d` + `fetch --prune`?
- Where does the `data/raw/labs.csv@sha256:9f2c...` checksum in the provenance YAML actually come from — what command writes `run_id: 2026-10-09T09-00-00Z_jd_clip05` and who reruns `quarto render reports/report.qmd --execute-params config/params.yaml` to verify enrollment stays closed?
Verdict: REVISE — trim AI-tooling detour and fix unique-subject example plus add exercises so Monday use is direct
