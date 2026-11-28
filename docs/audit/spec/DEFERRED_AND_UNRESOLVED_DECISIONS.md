# Deferred and Unresolved Decisions

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)

---

These decisions should **not** be made during the initial improvement rollout because they either carry high architectural blast radius or lack sufficient empirical data:

| ID | Decision Topic | Why Deferred | Information Needed to Resolve |
|---|---|---|---|
| **D-01** | **Variable Scene Counts per `chapter_part`** (e.g., allowing 8–16 scenes instead of fixed 12) | `src/pipeline/layout.ts`, `planGate`, `P-02`, `P-04`, `P-08`, and `tests/fixtures/` all assume 12 scenes (`0` hook, `9` quiz, `11` summary). Changing this now risks widespread pipeline regressions. | Measure across 5+ diverse chapters whether splitting dense topics into `p1`/`p2` in `course_map.json` suffices, or if variable scene counts are genuinely needed. |
| **D-02** | **Automated Code Gate for Concept Dependency Ordering (`P-11`)** | `connectsTo` in `03_concept_register.json` mixes strict prerequisites with lateral associations. An automated gate would false-positive unless `register.ts` schema is changed to separate `prerequisiteIds` from `connectsTo`. | Evaluate Phase B prompt-level dependency ordering + L6 T1 review across 3+ lessons to see if a schema/gate change is warranted. |
| **D-03** | **Automated Code Gate for Mid-Lesson Problem-First & Quiz Depth** | Regex-based checks (e.g., `isDefinitionFirst` on `s01`–`s08`) are brittle and can reject valid pedagogical transitions. L6 semantic review is better suited initially. | Collect L6 `mandatoryRejections` data from Phase C/E runs to see if recurring failure patterns justify a deterministic check. |
| **D-04** | **Registering `C-16`–`C-19` in `QA_CHECKS` with Bad Fixtures** | `src/qa/content.ts` pushes `C-16`..`C-19` into `run.ran`, but `src/qa/registry.ts` stops at `C-15` and `tests/fixtures/bad/` has no `C-16`..`C-19` fixtures. | Inspect `src/qa/content.ts` lines where `C-16`..`C-19` are emitted to decide whether to add them to `QA_CHECKS` + fixtures or fold them into existing IDs. |
| **D-05** | **Hard-Blocking `S13` Packaging When `Q-REVIEW` Is Skipped** | `EPISODE_GENERATION_PROCESS.md` currently uses `--no-review` for fast batching. Hard-blocking `S13` on `Q-REVIEW: skipped` would break existing batch scripts until Agent-as-LLM review latency is acceptable. | Confirm with the project owner whether `S13` should require `Q-REVIEW: pass` for all release builds or emit a warning/draft badge when skipped. |
| **D-06** | **Full vs. Excerpted `INSTRUCTIONAL_METHODOLOGY.md` Injection in `S6`/`S7`** | `INSTRUCTIONAL_METHODOLOGY.md` is ~3,120 words. Injecting it alongside 3–4 existing standards in `S6`/`S7` increases prompt token usage significantly. | Test prompt token counts and LLM adherence on `S6`/`S7` with full injection vs. a focused 400-word T1–T9 summary. |
