# OpenLectern File-by-File Change Matrix

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)

---

## 1. Instructional Standards (`docs/standards/`)

| File path | Current responsibility | Audit finding | Current limitation | Proposed improvement | Change category | Dependencies | Regression risk | Priority | Verification | Decision |
|---|---|---|---|---|---|---|---|---|---|---|
| `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` | Master instructional philosophy, T1–T9, 9-stage arc, /18 rubric | G-001, G-003, G-004 | Claims scene count is "not rigid" (contradicts `layout.ts`); not injected into stages; overlaps `LEARNING_PROGRESSION.md` | Add explicit mapping table to 8-stage `LessonPlan` & 12-scene `layout.ts`; state fixed `PartKind` scene counts; clarify T2/T3 applicability | Documentation | `LEARNING_PROGRESSION.md`, `SCENE_STRUCTURE.md` | Low | P0 | Manual consistency check against `layout.ts` & `plan.ts` | **Change** |
| `docs/standards/LEARNING_PROGRESSION.md` | 8-stage concept-level progression (`intuition`..`limitations`) | G-003 | Overlaps 9-stage arc without explaining how 8 concept stages sit inside 9 lesson stages | Define as Tier-2 concept-level spec; map 8 stages onto 9-stage lesson arc | Documentation | `INSTRUCTIONAL_METHODOLOGY.md`, `src/schemas/plan.ts` | Low | P0 | Cross-reference check with `plan.ts` | **Change** |
| `docs/standards/SCENE_STRUCTURE.md` | 12-scene layout, beat counts, diversity (`P-01`..`P-10`) | G-004, G-006 | Does not explain how `s01`–`s08` adapt to topic complexity or mid-lesson T2 | Document adaptive `s01`–`s08` usage within fixed 12-scene envelope; clarify `s00b1` `novice` speaker | Documentation | `src/pipeline/layout.ts`, `teaching_script.md` | Low | P1 | Compare against `layout.ts` & `structure-rules.ts` | **Change** |
| `docs/standards/ASSESSMENT.md` | Quiz 3-beat structure, options, spoilers | G-008, Contradiction 3 | Implies options use `visual.show`; lacks cognitive-depth & distractor-explanation guidance | Clarify `visual.show: []` + `visual.phase` rendering; add cognitive-depth & distractor-diagnosis rules | Documentation | `episode_fill.md`, `src/qa/preflight.ts` | Low | P1 | `part:preflight` + L6 review | **Change** |
| `docs/standards/NARRATION_CRAFT.md` | Sentence metrics, voice, word budgets, analogies | G-011, G-012 | Does not state analogy limitation rule or Hindi clarity guidance beyond 1.3x budget | Add rule: state analogy limits when needed; add Hindi clarity/jargon guidance | Documentation | `teaching_script.md`, `narration-metrics.ts` | Low | P2 | L6 `review_hi` & `P-05` | **Change** |
| `docs/standards/JIT_CONCEPT_CLARIFICATION.md` | Term expansion & plain definition at first mention (`P-03`) | — | Already aligned with `P-03` and `concept-register.ts` | None | None | — | None | Defer | Existing `P-03` tests | **Keep** |
| `docs/standards/VISUAL_DESIGN.md` | Layout rules, cue anchoring, takeaways | — | Already aligned with `A-06`, `C-08`, `C-16`, `R-04`, `R-06` | None | None | — | None | Defer | Existing `R-04`/`A-06` tests | **Keep** |
| `docs/standards/SOURCE_GROUNDING.md` | Fact citations, number grounding, hypotheticals | Contradiction 5 | Hypothetical rule for numerical analogies is scattered | Add 2-line note clarifying numerical analogies must use `isHypothetical: true` | Documentation | `teaching_script.md`, `episode_fill.md` | Low | P2 | `C-03`/`C-04` checks | **Change** |
| `docs/standards/FORMULA_RULES.md` | LaTeX escaping, KaTeX, six-way agreement (`C-10`..`C-14`) | — | Enforced accurately by `src/math/` | None | None | — | None | Defer | Existing `tests/math/` | **Keep** |
| `docs/standards/ORIENTATION_AND_SYNTHESIS.md` | 7-scene orientation & 5-scene synthesis | — | Aligned with `layout.ts` | None | None | — | None | Defer | Existing `layout.ts` | **Keep** |
| `docs/standards/QA_SEVERITY.md` | BLOCKER/HIGH/MEDIUM/LOW taxonomy | — | Aligned with `qa/finding.ts` | None | None | — | None | Defer | Existing QA tests | **Keep** |

**Rationales:** `INSTRUCTIONAL_METHODOLOGY.md`, `LEARNING_PROGRESSION.md`, `SCENE_STRUCTURE.md`, `ASSESSMENT.md`, `NARRATION_CRAFT.md`, and `SOURCE_GROUNDING.md` require targeted reconciliations to eliminate dual authority and document machine constraints. The remaining 5 standards are already tightly aligned with code gates and require no edits.

---

## 2. Agent Instructions & Generation Prompts

| File path | Current responsibility | Audit finding | Current limitation | Proposed improvement | Change category | Dependencies | Regression risk | Priority | Verification | Decision |
|---|---|---|---|---|---|---|---|---|---|---|
| `AGENTS.md` | Host agent instructions & Agent-as-LLM protocol | G-005 | References `S12 --no-review` in Gate 4 without distinguishing draft vs. release | Clarify draft (`--no-review`) vs. release L6 review requirement | Documentation | `EPISODE_GENERATION_PROCESS.md` | Low | P1 | Manual review | **Change** |
| `docs/BOOTSTRAP_PROMPT.md` | Book-setup wizard instructions | — | Book bootstrap only; does not govern episode pedagogy | None | None | — | None | Defer | Existing wizard | **Keep** |
| `prompts/tasks/concept_register.md` | S5 `concept_register` prompt (`v1`) | G-007, G-011 | No guidance distinguishing prerequisite `connectsTo` vs. lateral links, or T3 anchor marking | Bump to `v2`; add prerequisite vs. lateral `connectsTo` & anchor-family guidance | Prompt (cache impact) | `S5` task hash | Low | P1 | Run `S5` + `registerGate` | **Change** |
| `prompts/tasks/course_map.md` | S2 `course_map` prompt (`v1`) | G-007 | Adequate for chapter prerequisites (`courseMapGate` checks acyclicity) | None | None | — | None | Defer | Existing `courseMapGate` | **Keep** |
| `prompts/tasks/lesson_plan.md` | S6 `lesson_plan` prompt (`v2`) | G-003, G-007 | Lists 9-stage table without mapping to 8-stage `coreConcepts[*].stages`; no explicit prerequisite-order check | Add prerequisite-before-dependent ordering rule & 9↔8 stage note (bump `v3`) | Prompt (cache impact) | `S6` task hash, `planGate` | Medium | P1 | Run `S6` + `planGate` | **Change** |
| `prompts/tasks/teaching_script.md` | S7 `teaching_script` prompt (`v2`) | G-006, G-009, G-011 | Contradicts `P-01` (`s00b1` requires `speaker: "novice"`); lacks Scene 0 callback rule in `s10` & analogy-limits note | Fix `s00b1` `novice` speaker instruction; add mid-lesson T2, T9 Scene 0 callback, analogy limits (bump `v3`) | Prompt (cache impact) | `S7` task hash, `scriptGate` | Medium | P0 | Run `S7` + `scriptGate` (`P-01` pass) | **Change** |
| `prompts/tasks/storyboard.md` | S8 `storyboard` prompt (`v2`) | — | Already updated in v2 with T1–T9 topology guidance | None | None | — | None | Defer | Existing `storyboardGate` | **Keep** |
| `prompts/tasks/episode_fill.md` | S9 `episode_fill` prompt (`v2`) | G-008 | Does not require `interactive_quiz.explanation` to explain why key distractors fail | Add distractor-rejection requirement to quiz instructions (bump `v3`) | Prompt (cache impact) | `S9` task hash, `fillGate` | Low | P1 | Run `S9` + `fillGate` | **Change** |
| `prompts/tasks/review.md` | S12 `review` prompt (`v2`) | G-002, G-010 | Requests Part B (/18) & Part C rejections not yet in `QaReview` schema | Align JSON output instructions with updated `QaReview` contract (`v3`) once schema is approved | Prompt + Schema | `src/schemas/qa.ts`, `S12` | Medium | P1 | `validateOutput("review", ...)` | **Change** |
| `prompts/research/chapter_extraction.md` | S1 research extraction prompt | — | Extracts source facts cleanly | None | None | — | None | Defer | Existing `S1` | **Keep** |

**Rationales:** `teaching_script.md` has a live contradiction with `P-01` (`speaker: "novice"` on `s00b1`) and is P0. `concept_register.md`, `lesson_plan.md`, `episode_fill.md`, and `review.md` close G-002/G-006/G-007/G-008/G-010/G-011 cleanly. `course_map.md`, `storyboard.md`, `BOOTSTRAP_PROMPT.md`, and `chapter_extraction.md` already serve their roles well.

---

## 3. Workflow & Architecture Documentation

| File path | Current responsibility | Audit finding | Current limitation | Proposed improvement | Change category | Dependencies | Regression risk | Priority | Verification | Decision |
|---|---|---|---|---|---|---|---|---|---|---|
| `docs/EPISODE_GENERATION_PROCESS.md` | 5-Gate SOP for episode generation | G-005 | Gate 4 mandates `S12 --no-review` as the release step | Separate Preflight/Draft QA (`--no-review`) from Final Release QA (L6 review) | Documentation | `AGENTS.md`, `S12`/`S13` | Low | P1 | Manual SOP review | **Change** |
| `docs/ARCHITECTURE.md` | System & 15-stage pipeline overview | — | Accurate high-level architecture | None | None | — | None | Defer | — | **Keep** |
| `docs/QA.md` | QA layers L0–L6 & check summary | G-002, Contradiction 7 | Describes 6 L6 axes vs. 3-part review; claims 49 checks | Document updated `QaReview` contract & clarify `QA_CHECKS` registry authority | Documentation | `src/qa/registry.ts`, `src/schemas/qa.ts` | Low | P1 | Compare against `registry.ts` | **Change** |
| `docs/DECISIONS.md` | Architecture decision records D-001..D-012 | — | Historical ADR log; add new ADR only when Phase D code changes are approved | Append ADR for L6 rubric & standards injection when implemented | Documentation | Phase D approval | Low | P2 | — | **Defer** |

---

## 4. Implementation Files (`src/`, `schemas/json/`, `tests/`)

| File path | Current responsibility | Audit finding | Current limitation | Proposed improvement | Change category | Dependencies | Regression risk | Priority | Verification | Decision |
|---|---|---|---|---|---|---|---|---|---|---|
| `src/pipeline/stages.ts` | Defines S0–S14 & `standards` arrays | G-001, G-005 | Never injects `INSTRUCTIONAL_METHODOLOGY` into S6/S7/S12; `--no-review` skips L6 | Inject `INSTRUCTIONAL_METHODOLOGY` in S6, S7, S12; optionally warn/block `S13` if `Q-REVIEW` skipped (Phase D) | Code | `artifacts.ts`, `qa/report.ts`, LLM cache | High | P1 | `npm run check` + dry-run S6/S7/S12 | **Change** |
| `src/pipeline/artifacts.ts` | Artifact paths & `standardsText()` loader | — | Works cleanly | None | None | — | None | Defer | `npm run check` | **Keep** |
| `src/pipeline/gates.ts` | Task content gates (`planGate`, `reviewGate`, etc.) | G-002, G-010 | `reviewGate` only checks `r.lang === input.lang`; ignores rubric & rejection flags | Validate `instructionalRubric` total/scores & `mandatoryRejections` in `reviewGate` | Code | `src/schemas/qa.ts`, `src/qa/report.ts` | Medium | P1 | Unit tests in `tests/pipeline/` | **Change** |
| `src/pipeline/layout.ts` | Scene counts, fixed templates, beat counts | G-004 | Fixed 12/7/5 contracts are load-bearing for `P-02`/`P-08`/Remotion | Preserve untouched | None | — | High if touched | Defer | — | **Keep** |
| `src/schemas/plan.ts` | `LessonPlan` Zod schema (8-stage) | G-003 | Load-bearing for `P-02` & fixtures | Preserve untouched | None | — | High if touched | Defer | — | **Keep** |
| `src/schemas/qa.ts` | `QaReport` & `QaReview` Zod schemas | G-002, G-010 | `QaReview` lacks T1–T9 rubric scores, evidence, and mandatory rejection fields | Add optional `instructionalRubric` & `mandatoryRejections` to `QaReview`; regenerate `schemas/json/` | Schema + Code | `gates.ts`, `report.ts`, `review.md`, `tests/schemas/` | Medium | P1 | `npm run check` (`tests/schemas/`) | **Change** |
| `src/schemas/register.ts` | `ConceptRegister` Zod schema | G-007, G-011 | `connectsTo` & `analogy` already exist | Preserve untouched; improve prompt usage instead | None | — | Medium if touched | Defer | — | **Keep** |
| `src/pedagogy/structure-rules.ts` | `P-01`, `P-02`, `P-04`, `P-06`, `P-08`..`P-10` | G-006..G-009 | Heuristic regex checks are brittle for mid-lesson T2, quiz depth, & T9 | Keep existing structural checks; delegate semantic T2/T8/T9 depth to L6 `review` | None (or Investigate) | `tests/pedagogy/structure.test.ts` | Medium | Defer | — | **Keep** |
| `src/pedagogy/narration-metrics.ts` | `P-05` word/sentence/Flesch-Kincaid checks | G-012 | `BUDGET_FACTOR.hi = 1.3` works well; English FK grade skipped for Hindi | Keep `1.3` factor untouched; evaluate Hindi clarity via `review_hi` | None | `tests/pedagogy/` | Low | Defer | — | **Keep** |
| `src/qa/report.ts` | Builds `QaReport` & runs `releaseChecks()` | G-002, G-005, G-010 | `releaseChecks()` only checks `r.scores` < 4; ignores rubric & rejection flags; `--no-review` can release | Enforce rubric threshold (< 13/18 → `HIGH`, < 10 → `BLOCKER`) & `mandatoryRejections` (`BLOCKER`) when `reviews` present | Code | `src/schemas/qa.ts`, `src/qa/registry.ts` | Medium | P1 | `tests/qa/`, `npm run check` | **Change** |
| `src/qa/registry.ts` | Authoritative `QA_CHECKS` list | Contradiction 7 | Coupled 1-to-1 with `tests/qa/bad-fixtures.test.ts` | Keep IDs unchanged; map new rubric/rejection findings to `Q-REVIEW` | None | `tests/qa/bad-fixtures.test.ts` | High if new IDs added | Defer | `npm run check` | **Keep** |
| `src/qa/content.ts` & `tests/fixtures/bad/` | L3 content checks (`C-01`..`C-19`) & bad fixtures | Contradiction 7 | `C-16`..`C-19` appear in `run.ran` without `QA_CHECKS` entries/dedicated fixtures | Investigate whether `C-16`..`C-19` should be registered in `QA_CHECKS` + fixtures | Investigation / Test | `src/qa/registry.ts`, `tests/qa/bad-fixtures.test.ts` | Low | P2 | `vitest run tests/qa/` | **Investigate** |
