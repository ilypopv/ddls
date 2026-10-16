# AGENTS.md

Docs-only course repo. No code, build, test, lint, or CI — there is nothing to run. Verify by editing Markdown, not executing.

## Sources of truth (read before writing lessons)

- `STYLE_GUIDE.md` — style bible; mandatory before drafting/editing any lesson.
- `README.md` — course index (lesson order, links). Update it if you add/rename/remove a lesson.
- `01_course_plan.md` — authoritative per-lesson topics, scope boundaries, and excluded topics (§11). Stay inside it; exclusions (e.g., no deep learning in Lesson 5, no formal CDISC certification in Lesson 8) are deliberate.

## Structure

- Lessons live at `modules/NN_slug/README.md` (10 lessons, `01`–`10`). The lesson file is the whole lesson.
- Keep each file's YAML frontmatter (`title`, `estimated_duration`, `prerequisites`, `domain_focus`).
- One `#` H1 per file (= lesson title); ATX headings, no skipped levels.
- `modules/02_reproducible_data_analysis_in_python/sources/` is untracked draft material, not part of the lesson package. Don't treat it as canon.

## Lesson conventions (from STYLE_GUIDE.md)

- Follow the six-part blueprint in order: Learning Objectives → Prerequisites → Theoretical Foundations → Practical/Code → Case Study → Summary & Exercises.
- Fill `_Placeholder: ..._` blocks in structural order. Do not remove or reorder headings without updating the `README.md` index.
- Code sections: always poor-practice vs. improved-practice contrast, never a lone "correct" snippet. Every block gets a language tag, realistic column names (`subject_id`, `visit_date`), explicit problem/fix comments, fixed seeds, and prose after the block explaining what changed and why. Default toolset: pandas/Polars, DuckDB, Pandera, SciPy/statsmodels, scikit-learn, pytest, Parquet, Quarto.
- Case studies: concrete measurable outcomes, role-based framing only ("the study statistician"). No fictional company/brand names, no named personas, no vendor course/tool names.
- Datasets: always synthetic or openly licensed; state shape, unit of observation, limitations, and educational use on first mention. Never require or imply real patient data.
- Terminology: define each term once, then reuse identically. Pair every formula with a plain-language restatement and define all symbols.
- State scope exclusions explicitly in one sentence per lesson.

## Course subagents (opencode / claude code / copilot cli)

Canonical prompts (edit these, nothing else): `.agents/course/researcher.md`, `.agents/course/coverage.md`.
Tool wrappers are frontmatter + one-line pointer only: `.opencode/agents/course/`, `.claude/agents/`, `.github/agents/`. Never duplicate the prompt into wrappers.

- Researcher (collect verified sources for a lesson): ask for `course/researcher` (opencode), `course-researcher` (claude: "use the course-researcher subagent"), `course-researcher` (copilot: `/agent` or `copilot --agent=course-researcher`).
- Coverage auditor (read-only gap table, writes nothing): `course/coverage`, `course-coverage`, `course-coverage`.

## Course reviewers (all: opencode `course/review-*`, claude `course-review-*`, copilot `course-review-*`)

Six role reviewers (all read-only, reports in English, 1–10 scores, simulated reading time): `*-intern`, `*-junior`, `*-middle`, `*-senior`, `*-lead`, `*-cto`. Validity verdicts only from senior/lead/cto; others report N/A. Canonical prompts: `.agents/course/review-core.md`, `.agents/course/review-roles.md`.
Synthesizer (paste the six reports in): `course/review-synthesis`, `course-review-synthesis`, `course-review-synthesis`. Canonical: `.agents/course/review-synthesis.md`.
Run all six reviewers in one parallel batch without sharing outputs between them.
