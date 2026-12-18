<!-- Collected 2026-10-16 via course-review-cto agent. Verbatim report; see synthesis.md for merged verdict. -->

## Review: Lesson 2 as cto
Simulated reading: 520 prose words + 0 code lines at 240 wpm (+4850 skim words) = 12.9 min [2.2 + 0 + 10.8]
Budget check: FITS the 30-45 min reading budget
Scores: Accessibility 7/10; Usefulness 8/10; Validity 6/10; Overall 7/10
Top-3 confusing points:
1. What is the minimum buyers must adopt vs optional awareness? The objectives promise "a parameterized, reproducible report from a single command" but theory teaches `uv` + Conventional Commits + `opencommit`/`openpurr` + Ollama + Docker + Quarto + Pandera + logging + seeds. As buyer I cannot tell what the Monday mandate is versus nice-to-have.
2. Why does a reproducibility baseline carry ~70 lines on AI commit-message tooling plus a hardware buying table? Quote: "Use a small model for `opencommit`. `gemma4:e4b` (~4.5B effective params, 128K context, ~6.6 GB on disk)" and table row "`ornith-1.5:35b` (MoE, ~35B total / ~3B active) | Large PRs (`opo`) | ~22 GB | 48–64 GB". This reads as vendor/model endorsement with fast decay and procurement risk, not durable foundations.
3. What is shippable now? Quote: Under Exercises "`_To be added._`" and under Knowledge Check "`_To be added._`", while Summary Checklist claims "Before moving on, you should be able to check each box against an artifact in your exercise repository". No artifact exists to verify the ROI claim.
Open questions:
- If learners absorb the model/hardware specs as approved stack, who owns cost of wrong hardware buys (`16 GB`, `32 GB+`, `RTX 4090 24 GB class`) and of diffs sent to cloud? The lesson says "Both are local-first when pointed at a local model and both require human editing" and distinguishes BYOK vs local, but also gives "`oco config set OCO_API_KEY=<your_api_key>`" and "`curl -fsSL https://ollama.com/install.sh | sh`" — what is the data-exfiltration / PHI guardrail for a life-sciences org?
- What happens if the version-fragile claims are wrong on learner machines? Quotes: "`git branch --delete-merged <pattern>` (Git 2.56.0, September 2026)" with "Require Git 2.56 or newer only for the demo"; "`quarto render reports/report.qmd -P detection_limit:0.5 -P test_size:0.2`"; "`COPY --from=ghcr.io/astral-sh/uv:0.12.24 /uv /uvx /bin/`". If any flag/tag does not exist, the "one-command reproduction" promise fails and trust in the whole baseline drops.
- Maintenance: who updates the `opencommit`/`openpurr`/Ollama/Hugging Face links and model cards (`gemma4:26b`, `ornith-1.5:35b`, `nemotron-3.5-lightning`) when models are renamed or withdrawn? This is the highest-churn section of an otherwise durable lesson.
Verdict: REVISE — high-ROI core with trial-blocking case study, but cut AI-tool/model specs to an optional box and fill exercises before purchase.
