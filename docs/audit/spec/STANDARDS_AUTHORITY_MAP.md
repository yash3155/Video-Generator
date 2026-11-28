# OpenLectern Standards Authority & Consumption Map

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)

---

## 1. Proposed Source-of-Truth Hierarchy

To eliminate dual authority (Audit Contradiction 8) and ensure single-source ownership, each domain has **one** authoritative standard:

| Question / Domain | Authoritative Document | Secondary / Consuming Docs |
|---|---|---|
| 1. Overall instructional philosophy & T1–T9 | `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` | `AGENTS.md`, `CLAUDE.md`, `prompts/tasks/review.md` |
| 2. Concept-level 8-stage progression | `docs/standards/LEARNING_PROGRESSION.md` | `src/schemas/plan.ts`, `prompts/tasks/lesson_plan.md` |
| 3. Scene-level layout, fixed scenes & diversity | `docs/standards/SCENE_STRUCTURE.md` | `src/pipeline/layout.ts`, `prompts/tasks/storyboard.md` |
| 4. Assessment, quiz structure & cognitive depth | `docs/standards/ASSESSMENT.md` | `prompts/tasks/teaching_script.md`, `prompts/tasks/episode_fill.md` |
| 5. Narration craft, voice, word budgets & Hindi | `docs/standards/NARRATION_CRAFT.md` | `prompts/tasks/teaching_script.md`, `src/pedagogy/narration-metrics.ts` |
| 6. JIT term clarification & re-glossing | `docs/standards/JIT_CONCEPT_CLARIFICATION.md` | `prompts/tasks/concept_register.md`, `prompts/tasks/teaching_script.md` |
| 7. Visual design, cue anchoring & takeaways | `docs/standards/VISUAL_DESIGN.md` | `prompts/tasks/storyboard.md`, `prompts/tasks/episode_fill.md` |
| 8. Source grounding, citations & hypotheticals | `docs/standards/SOURCE_GROUNDING.md` | `prompts/tasks/source_facts.md`, `prompts/tasks/episode_fill.md` |
| 9. Formula LaTeX, KaTeX & six-way agreement | `docs/standards/FORMULA_RULES.md` | `prompts/tasks/source_facts.md`, `prompts/tasks/episode_fill.md` |
| 10. Orientation & synthesis special layouts | `docs/standards/ORIENTATION_AND_SYNTHESIS.md` | `src/pipeline/layout.ts` (`ORIENTATION`, `SYNTHESIS`) |
| 11. QA severity taxonomy & release gates | `docs/standards/QA_SEVERITY.md` & `docs/QA.md` | `src/qa/registry.ts`, `src/qa/report.ts` |
| 12. Pipeline execution SOP | `docs/EPISODE_GENERATION_PROCESS.md` | `AGENTS.md`, `src/qa/preflight.ts` |

---

## 2. Prompt Consumption & Standards Injection Matrix

Currently, `src/pipeline/stages.ts` injects standards via `standardsText([...])` (`src/pipeline/artifacts.ts` L63–69).

| Stage | Task Kind | Currently Injected (`stages.ts`) | Recommended Injection (Target) | Enforcing Code Checks |
|---|---|---|---|---|
| **S2** | `course_map` | `LEARNING_PROGRESSION`, `ORIENTATION_AND_SYNTHESIS` | Keep as-is | `courseMapGate` |
| **S3** | `source_facts` | `SOURCE_GROUNDING`, `FORMULA_RULES` | Keep as-is | `factsGate` (`S4`) |
| **S5** | `concept_register` | `JIT_CONCEPT_CLARIFICATION` | Keep as-is | `registerGate` |
| **S6** | `lesson_plan` | `LEARNING_PROGRESSION`, `SCENE_STRUCTURE`, `ASSESSMENT` (+ `ORIENTATION_AND_SYNTHESIS`) | Add `INSTRUCTIONAL_METHODOLOGY` (or concise T1–T9 summary) | `planGate`, `P-02` |
| **S7** | `teaching_script` | `NARRATION_CRAFT`, `JIT_CONCEPT_CLARIFICATION`, `SCENE_STRUCTURE`, `ASSESSMENT` | Add `INSTRUCTIONAL_METHODOLOGY` (or concise T1–T9 summary) | `scriptGate`, `P-01`, `P-03`, `P-05`, `P-07` |
| **S8** | `storyboard` | `VISUAL_DESIGN`, `SCENE_STRUCTURE` | Keep as-is | `storyboardGate`, `P-10` |
| **S9** | `episode_fill` | `VISUAL_DESIGN`, `FORMULA_RULES`, `ASSESSMENT`, `SOURCE_GROUNDING` | Keep as-is (`INSTRUCTIONAL_METHODOLOGY` optional; S9 is template fill) | `fillGate`, `P-04`, `P-06`, `P-08`, `P-09`, `C-01..C-19`, `A-06` |
| **S12** | `review` | *(None injected)* | Inject `INSTRUCTIONAL_METHODOLOGY` | `reviewGate`, `Q-REVIEW` |

---

## 3. Identified Prompt-vs-Standard / Prompt-vs-Code Contradictions

1. **Speaker Contradiction (`prompts/tasks/teaching_script.md` vs. `P-01`):**
   - `teaching_script.md` L4 & L50 instruct *"Zero two-person dialogues... speaker ('narrator' or 'mentor' for the single collegiate instructor)"*.
   - `checkHook` (`P-01` in `src/pedagogy/structure-rules.ts` L85–86) enforces `b1.speaker === "novice"` and `b2.speaker === "mentor"` in Scene 0, raising a `HIGH` finding otherwise.
   - **Resolution:** Clarify in `teaching_script.md` that Scene 0 Beat 1 (`s00b1`) uses `speaker: "novice"` for the opening learner question (to satisfy `P-01`), while `s00b2`–`s11` use `"mentor"`/`"narrator"`.
2. **Rigid vs. Flexible Scene Count (`INSTRUCTIONAL_METHODOLOGY.md` vs. `layout.ts`):**
   - `INSTRUCTIONAL_METHODOLOGY.md` claims the 9-stage architecture is *"not a rigid scene-count requirement"*, whereas `src/pipeline/layout.ts` and `planGate` strictly enforce 12/7/5 scenes.
   - **Resolution:** Update `INSTRUCTIONAL_METHODOLOGY.md` to state that scene counts are fixed per `PartKind` (`12`/`7`/`5`), while the 9 stages map flexibly across the middle scenes (`s01`–`s08`).
3. **Quiz Visual Array (`ASSESSMENT.md` vs. `EPISODE_GENERATION_PROCESS.md` & `A-06`):**
   - `ASSESSMENT.md` says *"options visible during thinking pause"* without noting `visual.show: []` (`interactive_quiz` uses `visual.phase`).
   - **Resolution:** Add an explicit note in `ASSESSMENT.md` that `interactive_quiz` renders options via `visual.phase` and requires `visual.show: []`.
4. **Review Output Contract (`prompts/tasks/review.md` v2 vs. `src/schemas/qa.ts`):**
   - `review.md` v2 asks for Part B (/18 rubric) and Part C (8 mandatory rejection conditions), which do not exist in `QaReview` (`src/schemas/qa.ts`).
   - **Resolution:** Align `QaReview` and `review.md` via the structured contract in `QA_REVIEW_CONTRACT_SPEC.md`.
