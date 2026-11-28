# Outstanding Implementation Requirements (Post-Part 3)

**Date:** 2026-11-28  
**Phase:** Recorded during Part 3 for Phases B–D (Not Implemented in Part 3)

---

| Category | Requirement | Target Files | Target Phase |
|---|---|---|---|
| **Prompt Changes** | Fix `s00b1` `speaker: "novice"` instruction to match `P-01`; add mid-lesson T2, T9 Scene 0 callback, and analogy-limits/omission guidance (`v3`). | `prompts/tasks/teaching_script.md` | Phase B |
| **Prompt Changes** | Distinguish prerequisite vs. lateral `connectsTo` and T3 anchor selection (`v2`). | `prompts/tasks/concept_register.md` | Phase B |
| **Prompt Changes** | Add prerequisite-before-dependent ordering check and 9↔8 stage note (`v3`). | `prompts/tasks/lesson_plan.md` | Phase B |
| **Prompt Changes** | Add misconception-based distractor explanation guidance (`v3`). | `prompts/tasks/episode_fill.md` | Phase B |
| **Prompt & SOP Docs** | Separate Draft/Preflight QA (`--no-review`) from Final Release QA (L6 review); align `QA.md` with `QaReview`. | `AGENTS.md`, `docs/EPISODE_GENERATION_PROCESS.md`, `docs/QA.md` | Phase B / C |
| **Schema Changes** | Extend `QaReview` with optional `instructionalRubric` (`T1`–`T9`, `total`) and `mandatoryRejections` (`1`–`8`); regenerate `schemas/json/`. | `src/schemas/qa.ts`, `schemas/json/` | Phase C |
| **QA Changes** | Update `reviewGate` to validate rubric sums/evidence; update `releaseChecks()` to emit `Q-REVIEW` `BLOCKER`/`HIGH`/`MEDIUM` findings; align `review.md` (`v3`). | `src/pipeline/gates.ts`, `src/qa/report.ts`, `prompts/tasks/review.md` | Phase C |
| **Standards Injection** | Inject `INSTRUCTIONAL_METHODOLOGY` (full or targeted excerpt per `D-06`) in `S6`, `S7`, and `S12`. | `src/pipeline/stages.ts` | Phase D |
| **QA Investigation** | Resolve `C-16`–`C-19` registry/fixture gap (`src/qa/content.ts` vs. `src/qa/registry.ts`). | `src/qa/registry.ts`, `tests/fixtures/bad/` | Phase D |
