# OpenLectern Implementation Roadmap (Phased)

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)

---

## Phase Overview

Changes are ordered from **lowest blast radius** (documentation & authority reconciliation) to **controlled schema/code updates** and **full regression + educational validation**.

---

### Phase A — Standards Reconciliation (P0)
- **Scope:** Resolve dual authority, 9-stage vs. 8-stage mapping, fixed vs. adaptive scene count wording, and `visual.show: []` quiz documentation.
- **Files Involved:**
  - `docs/standards/INSTRUCTIONAL_METHODOLOGY.md`
  - `docs/standards/LEARNING_PROGRESSION.md`
  - `docs/standards/SCENE_STRUCTURE.md`
  - `docs/standards/ASSESSMENT.md`
  - `docs/standards/NARRATION_CRAFT.md`
  - `docs/standards/SOURCE_GROUNDING.md`
  - `docs/QA.md`
- **Dependencies:** Approval of `STANDARDS_AUTHORITY_MAP.md` and `INSTRUCTIONAL_IMPROVEMENT_SPEC.md`.
- **Acceptance Criteria:** Zero contradictions between `docs/standards/*.md` and `src/pipeline/layout.ts`, `src/schemas/plan.ts`, or `src/qa/registry.ts`.
- **Regression Risks:** Documentation-only (zero runtime/pipeline risk).
- **Rollback Strategy:** `git checkout -- docs/`.
- **Required Approval:** User approval of Part 2 spec.

---

### Phase B — Study-Material & Prompt Improvements (P0–P1)
- **Scope:** Fix `s00b1` `novice` speaker contradiction in `teaching_script.md` (P0); add mid-lesson T2, T9 Scene 0 callback, analogy-limits, prerequisite vs. lateral `connectsTo`, and quiz distractor-rejection guidance to task prompts; update `AGENTS.md` and `docs/EPISODE_GENERATION_PROCESS.md` for Draft vs. Release QA.
- **Files Involved:**
  - `prompts/tasks/teaching_script.md` (`v2` → `v3`)
  - `prompts/tasks/concept_register.md` (`v1` → `v2`)
  - `prompts/tasks/lesson_plan.md` (`v2` → `v3`)
  - `prompts/tasks/episode_fill.md` (`v2` → `v3`)
  - `AGENTS.md`, `docs/EPISODE_GENERATION_PROCESS.md`
- **Dependencies:** Phase A complete.
- **Acceptance Criteria:** All updated templates pass `loadTemplate()` header checks and `part:preflight` on a test episode (`P-01`–`P-10` pass).
- **Regression Risks:** **Prompt output / cache impact** — bumping `vN` invalidates `buildTask` hashes for future runs; does not affect Remotion, TTS, or existing `schemas/`.
- **Rollback Strategy:** `git checkout -- prompts/tasks/ AGENTS.md docs/EPISODE_GENERATION_PROCESS.md`.
- **Required Approval:** User approval of prompt & SOP changes.

---

### Phase C — Review & QA Contract Implementation (P1)
- **Scope:** Extend `QaReview` schema with optional `instructionalRubric` & `mandatoryRejections`, regenerate `schemas/json/`, update `reviewGate` and `releaseChecks()`, and align `prompts/tasks/review.md` (`v3`).
- **Files Involved:**
  - `src/schemas/qa.ts` + `schemas/json/`
  - `src/pipeline/gates.ts` (`reviewGate`)
  - `src/qa/report.ts` (`releaseChecks`)
  - `prompts/tasks/review.md` (`v2` → `v3`)
  - `tests/schemas/`, `tests/qa/`
- **Dependencies:** Phase B complete; approval of `QA_REVIEW_CONTRACT_SPEC.md`.
- **Acceptance Criteria:** `npm run check` (`eslint`, `tsc --noEmit`, `vitest run`) passes 100%; `validateOutput("review", ...)` accepts both legacy and v3 rubric payloads; `releaseChecks()` blocks on `total < 13` or any `mandatoryRejections` entry.
- **Regression Risks:** **Schema / validator impact** — modifying `QaReview` invalidates cached `review` outputs and requires `schemas/json/` regeneration.
- **Rollback Strategy:** Revert `src/schemas/qa.ts`, `schemas/json/`, `src/pipeline/gates.ts`, `src/qa/report.ts`, and `prompts/tasks/review.md`.
- **Required Approval:** Explicit user approval for schema & QA code edits.

---

### Phase D — Selective Pipeline Standards Injection (P1)
- **Scope:** Inject `INSTRUCTIONAL_METHODOLOGY` via `standardsText()` in `S6`, `S7`, and `S12` in `src/pipeline/stages.ts`; investigate `C-16`..`C-19` fixture coverage (`src/qa/content.ts` vs. `src/qa/registry.ts`).
- **Files Involved:**
  - `src/pipeline/stages.ts`
  - (Optional investigation) `src/qa/registry.ts`, `tests/fixtures/bad/`
- **Dependencies:** Phase A–C complete and verified.
- **Acceptance Criteria:** `npm run check` passes; `S6`/`S7`/`S12` `prompt.md` files include `INSTRUCTIONAL_METHODOLOGY.md` without exceeding provider context limits.
- **Regression Risks:** **High** — `S6`/`S7` prompt length grows by ~3,100 words; `S12` `review` task gains standards text. Requires careful token-budget verification.
- **Rollback Strategy:** Revert `standards` arrays in `src/pipeline/stages.ts`.
- **Required Approval:** Explicit user approval for `stages.ts` modification.

---

### Phase E — Regression & Educational Validation (P1–P2)
- **Scope:** Run full `npm run check`, execute end-to-end `S1`–`S14` bilingual (`en` & `hi`) generation on one representative `chapter_part`, and compare L6 rubric scores and learner comprehension quality before vs. after.
- **Files Involved:** Test & verification runs only (no code edits).
- **Dependencies:** Phases A–D complete.
- **Acceptance Criteria:** `npm run check` 100% pass; `part:preflight --release` exits `0`; L6 `instructionalRubric.total >= 13/18` in both `en` and `hi` with 0 mandatory rejections.
- **Regression Risks:** None (verification phase).
- **Rollback Strategy:** N/A.
- **Required Approval:** Final sign-off after reviewing test & sample episode results.
