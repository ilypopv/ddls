<!-- Collected 2026-10-16 via course-review-synthesis agent from the six role reports in this directory. -->

## Synthesis: Lesson 2 (intern + junior + middle + senior + lead + cto)

### 1. Score table

| Criterion | Intern | Junior | Middle | Senior | Lead | CTO | Avg* |
|---|---|---|---|---|---|---|---|
| Accessibility | 4 | 5 | 6 | 8 | 9 | 7 | 6.5 |
| Usefulness | 6 | 8 | 8 | 7 | 6 | 8 | 7.2 |
| Validity | N/A | N/A | N/A | 6 | 6 | 6 | 6.0 |
| Overall | 5 | 6 | 7 | 6 | 6 | 7 | 6.2 |

\*Averages over roles that scored only; N/A excluded. Reading time: intern 46.0 min OVERFLOWS 30-45; junior 30.3 FITS; middle 24.0 FITS; senior 22.4 FITS; lead 17.4 FITS; cto 12.9 FITS.

### 2. Agreement (≥3 reviewers)

- **AI-commit / local-model detour is off-scope and blocks baseline** — 6/6.
- **Hardware/model table will rot / unclear required vs awareness** — 5/6.
- **`git branch --delete-merged / --forked` + `Git 2.56.0, September 2026` not verifiable / non-portable** — 5/6.
- **Final reproduction not copy-pasteable** — 4/6 (`analysis.run` missing, `src/` install config missing, fixtures/loaders missing).
- **`--locked` vs `--frozen` vs `uv lock --check` confusion** — 3/6.
- **Provenance / gitignore contradiction** — 3/6 (checksums have nowhere versioned to live).

### 3. Prioritized fix list

**P0 — validity failures (senior/lead/cto only)**

- Senior: `git branch --forked origin` / `git branch --delete-merged ... --dry-run` as `Git 2.56.0` novelty — unrecognised flags taught as baseline.
- Senior: `data/raw/` git-ignored wholesale vs "Metadata/checksum yes" — provenance checksums have nowhere to live (needs `!*.sha256`-style exceptions).
- Senior: `src/` layout import claims without `[build-system]`/`package-dir` config — import bridge fails from clean checkout.
- Senior: `uv.lock` "universal" overpromised without platform caveats.
- Lead: `split_by_subject` naive (no stratification, `int()` truncation, `max(1,...)`, order-dependent, reinvents `GroupShuffleSplit`).
- Lead: `random_state` guidance half-true (fresh `default_rng(42)` is reproducible; contradicts lesson's own `rng.shuffle`).
- Lead: MoE speed claims unhedged.
- Lead/CTO: case-study numbers (20-25/100, 6/53, 70%/1576, Jaccard 0.22/ARI 0.53) asserted without citations.
- CTO: version-fragile flags/tags (`--delete-merged`, `-P key:value`, `uv:0.12.24`) risk the one-command promise.
- CTO/Lead: Summary Checklist references exercise artifacts that don't exist (Exercises/Knowledge Check `_To be added._`).

**P1 — shared confusion (≥2) / budget overflow**

- Reading budget overflow: intern 46.0 min OVERFLOWS 30-45.
- What to run vs awareness-only (all six roles).
- `unique subject_id` rejects longitudinal labs (middle/lead).
- Notebook diff tool unnamed, unactionable (junior/senior).
- Missing fixtures/loader/`load_dotenv` example (junior/middle).
- Minimum mandate unclear (cto/middle/intern).
- PHI/exfiltration guardrail for API keys + hardware buys (cto).

**P2 — single-reviewer usefulness notes**

- Middle: conda-vs-uv decision rule for CUDA/geospatial.
- Lead: `Check.ge(0.0)` vs `detection_limit: 0.5` drift; `__import__("pytest")` anti-pattern.
- Intern: undefined terms (`MoE/Q4/VRAM`, `transitive`, `squash/rebase/HEAD`, `-P key:value`); Docker needed or `uv` alone?
- Junior: exact older-git fallback; exact `--locked` drift error.

**P3 — nice-to-haves**

- Suspicion flags without verdicts (intern/junior, out of scope by design).

### 4. Contradictions for the author (do NOT resolve)

- Accessibility: lead 9/10 + senior 8/10 "clear" vs intern 4/10 "cannot follow top-to-bottom" on the same material.
- Scope: cto "cut to optional box" vs lead "crowds out statistical content" (cut vs expand).
- Reading load: intern OVERFLOWS (46 min) vs everyone else FITS (12.9–30.3 min).

### 5. Verdict

**REVISE** (6/6 unanimous). Three highest-priority fixes:
1. Fence/cut AI-commit/Ollama + hardware/model table to optional appendix; clarify required vs awareness-only.
2. Fix verifiability: gate or replace `git --forked/--delete-merged (2.56)`, qualify `uv.lock universal`, show `src/` install config, resolve `.gitignore` vs checksum contradiction so clean-checkout reproduction runs.
3. Replace naive `split_by_subject`/`unique subject_id` with sound stratified subject-level split, fix seed guidance, fill Exercises/Knowledge Check artifacts.
