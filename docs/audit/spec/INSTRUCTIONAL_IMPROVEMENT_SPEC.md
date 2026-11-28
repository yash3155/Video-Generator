# OpenLectern Instructional Improvement Specification

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)  
**Baseline:** [REPOSITORY_AUDIT.md](../REPOSITORY_AUDIT.md), [INSTRUCTIONAL_GAP_ANALYSIS.md](../INSTRUCTIONAL_GAP_ANALYSIS.md), [VIDEO_PIPELINE_PROTECTION.md](../VIDEO_PIPELINE_PROTECTION.md)

---

## 1. Purpose & Core Educational Principle

This specification defines a technically safe, educationally rigorous improvement architecture for OpenLectern. Its goal is to ensure learners can:
1. Establish foundational prerequisites before encountering dependent concepts.
2. Understand **why** a concept exists and **what problem** it solves before formal definitions.
3. Understand **internal mechanisms** rather than memorizing surface definitions or formulas.
4. Connect new concepts to prior concepts, distinguish related concepts, and diagnose misconceptions.
5. Progress from guided reasoning to independent application and whole-picture reconstruction.

**Governing Principle:** Exposure ≠ understanding. Displaying a definition, formula, worked example, or completing a quiz does not prove conceptual mastery.

---

## 2. Three-Tier Instructional Framework (Reconciled)

OpenLectern currently has three distinct structural layers that appeared to conflict in Part 1 (G-003, G-004). Rather than merging or breaking them, this specification defines their exact hierarchical relationship:

### 2.1 Tier 1 — Lesson-Level Architecture (9-Stage Macro-Arc)
Defined in `docs/standards/INSTRUCTIONAL_METHODOLOGY.md`, this governs the **overall learner journey** across an entire episode:
1. **Problem & Motivation** → Establish why the lesson's topic exists via a concrete stakes-driven failure.
2. **Prerequisite Establishment** → Activate or recap prior concepts (`dependencies.earlier`, `familiarity: "introduced_earlier"`).
3. **Anchor Concept** → Introduce and thoroughly ground one representative concept.
4. **Progressive Concept Development** → Extend the anchor to related concepts/variants in dependency order.
5. **Mechanism & Visual Explanation** → Make internal causal chains and formulas transparent.
6. **Comparison & Application** → Contrast alternatives and diagnose common misconceptions.
7. **Retrieval & Understanding Checks** → Interrupt passive viewing with predictions and an application quiz.
8. **Whole-Picture Reconstruction** → Tie mechanisms and rules back to the Stage 1 opening problem.
9. **Summary & Forward Connection** → Consolidate core rules and bridge to the next part/chapter.

### 2.2 Tier 2 — Concept-Level Progression (8-Stage Micro-Arc)
Defined in `docs/standards/LEARNING_PROGRESSION.md` and enforced by `LessonPlan.coreConcepts[*].stages` (`src/schemas/plan.ts`) and `P-02` (`src/pedagogy/structure-rules.ts`):
- `intuition` → `why` → `what` → `how` → `workedExample` → `guided` → `independent` → `limitations`

**Reconciliation Mapping (9-Stage Lesson ↔ 8-Stage Concept ↔ 12-Scene Chapter):**

| 9-Stage Lesson Phase | 8-Stage Concept Mapping | 12-Scene `chapter_part` Envelope |
|---|---|---|
| 1. Problem & Motivation | `intuition` (hook), `why` | `s00` (`chat_story`, 4 beats, fixed) + `s01` tension |
| 2. Prerequisite Establishment | `why` / `intuition` (for dependent concepts) | `s01`–`s02` (or opening beat of concept scene) |
| 3. Anchor Concept | `intuition` → `why` → `what` → `how` of Anchor | `s02`–`s04` |
| 4. Progressive Concept Development | `what` → `how` of Family/Extensions | `s04`–`s07` (within `s03`–`s08` adaptive window) |
| 5. Mechanism & Visual Explanation | `how` → `workedExample` | `s03`–`s08` (`causal_chain`, `formula_breakdown`, `worked_example`, `diagram_flow`) |
| 6. Comparison & Application | `guided`, `limitations`, Misconception Split | `s05`–`s08` (`split_comparison`, `table_compare`) |
| 7. Retrieval & Understanding Checks | `predictionQuestions` + `independent` | Mid-lesson prediction (`s03`–`s08`) + `s09` (`interactive_quiz`, 3 beats, fixed) |
| 8. Whole-Picture Reconstruction | `limitations` + problem callback | `s10` (wisdom/reconstruction + `whereWeAre`) |
| 9. Summary & Forward Connection | Consolidation + `nextPart` bridge | `s10` bridge + `s11` (`summary_thread`, 6 beats / 8 rules, fixed) |

### 2.3 Tier 3 — Scene-Level Implementation (`src/pipeline/layout.ts`)
- **Machine-enforced contracts (preserved):**
  - `chapter_part`: 12 scenes (`s00`=`chat_story` 4 beats, `s09`=`interactive_quiz` 3 beats, `s11`=`summary_thread` 6 beats).
  - `orientation`: 7 scenes (`s00`, `s02`, `s03`, `s04`, `s05`, `s06` fixed templates).
  - `synthesis`: 5 scenes (`s01`, `s03`, `s04` fixed templates).
- **Adaptive envelope (`s01`–`s08` in `chapter_part`):** Template selection, concept grouping, and worked-example vs. comparison allocation adapt to topic complexity within `P-10` diversity rules (≥5 distinct templates, ≤30% per template, no adjacent repeats without `pedagogicalContinuation`).
- **Known limitation of fixed 12-scene layout:** Very simple topics may feel stretched across 12 scenes, while dense multi-formula topics must split cleanly across `p1`/`p2` in `S2` (`course_map.json`) rather than exceeding 12 scenes.

---

## 3. Evaluation of the Nine Core Techniques (T1–T9)

| ID | Educational Purpose & Problem Solved | When to Use & How to Apply | Interactions & Unsuitable Cases | Evaluation Method |
|---|---|---|---|---|
| **T1: Progressive Disclosure** | Prevents cognitive overload; establishes prerequisites before dependent mechanisms. | Always. Sequence: intuition → core → components → relationships → full mechanism → edge cases. | Feeds T3 & T4. **Unsuitable:** Hiding a prerequisite so long that the learner loses context. | `P-02`, `P-03`, L6 rubric T1, dependency check (G-007). |
| **T2: Problem-First Teaching** | Prevents unmotivated definitions; gives the learner a reason to care. | Scene 0 (mandatory) and every major concept/formula introduction in `s01`–`s08`. | Anchors T9 (callback). **Unsuitable:** Artificial mini-stories for minor vocabulary/notation. | `P-01` (s00), L6 rubric T2 (s01–s08). |
| **T3: Anchor-and-Family** | Prevents fragmented memorization of similar concepts by grouping under one base model. | When a part teaches ≥2 related concepts/variants (e.g., 1-yr spot → n-yr spot → curve). | Pairs with T1 & T5. **Unsuitable:** Single-concept lessons with no family variants. | `connectsTo` in S5, L6 rubric T3. |
| **T4: Visual Mental Modelling** | Makes invisible mechanisms, flows, and equations concrete. | Every concept scene (`s02`–`s08`). Visuals must evolve with beat narration (`visual.show`/`visualCues`). | Supports T1 & T5. **Unsuitable:** Decorative icons; `s09` quiz (`visual.show: []` required). | `C-08`, `C-16`, `A-06`, `P-10`, L6 rubric T4. |
| **T5: Comparative Teaching** | Sharpens conceptual boundaries and cures misconceptions. | Misconception busting (`split_comparison` trap vs. reality) and method comparisons (`table_compare`). | Reinforces T3. **Unsuitable:** Comparing two concepts before either is understood. | `P-04` (trap split), L6 rubric T5. |
| **T6: Persistent Key-Takeaway Panel** | Supports working memory by keeping 3–5 active insights visible. | Scene footer `takeaways` (1–3 concise items, `<= 78` chars each) updated as focus shifts. | Complements T7. **Unsuitable:** Restating scene titles or dumping paragraphs (`R-04` risk). | `R-04` length check, L6 rubric T6. |
| **T7: Numbered Conceptual Chunking** | Structures multi-part explanations into digestible objectives. | Multi-step mechanisms, pillars, or `summary_thread` (`s11`). One central objective per scene. | Organizes T1. **Unsuitable:** Arbitrary numbering of unrelated facts. | `P-08` (s11), `lesson_plan` outline, L6 rubric T7. |
| **T8: Self-Check & Deliberate Pause** | Interrupts passive watching via retrieval, prediction, and application. | Mid-lesson `predictionQuestions` (`s03`–`s08`) + `s09` `interactive_quiz` (`pauseAfterMs >= 3200`). | Tests T1–T5. **Unsuitable:** Pure recall trivia or spoiler-marked options. | `P-04` (prediction), `P-06`/`P-07`/`P-09`, L6 rubric T8. |
| **T9: Whole-Picture Reconstruction** | Connects isolated parts back into a unified mental model solving the Scene 0 problem. | `s10` synthesis/wisdom + `whereWeAre` roadmap + `nextPart` bridge; `s11` 8 rules. | Closes T2 loop. **Unsuitable:** Introducing brand-new untaught topics in `s10`/`s11`. | `P-04` (roadmap/bridge), `P-08` (taught-only), L6 rubric T9. |

---

## 4. Design of Missing Learning Capabilities (A–H)

1. **A. Concept Dependency Mapping (G-007):**
   - Distinguish **strict prerequisites** (Concept B cannot be understood without Concept A) from **lateral associations** (`connectsTo`).
   - In `03_concept_register.json`, `familiarity: "introduced_earlier"` must link to `course_glossary.json`, and `lesson_plan` (`S6`) must schedule `new` prerequisite concepts' `what`/`how` scenes no later than dependent concepts' `how`/`workedExample` scenes.
2. **B. Mid-Lesson Problem-First Teaching (G-006):**
   - Require `05_teaching_script.json` (`S7`) to open any scene introducing a **new major concept or formula** in `s01`–`s08` with a 1–2 sentence motivation/limitation statement (why the current model is insufficient) before formal definition or equation display. Minor terms use standard JIT (`P-03`) without artificial stories.
3. **C. Worked-Example Progression:**
   - Across `s04`–`s09`: (1) Full worked example (`worked_example` template) with step-by-step causal narration (`C-13`/`C-14`), (2) Guided/partially-completed reasoning via a mid-lesson `predictionQuestion` (learner predicts a step or direction before reveal), (3) Independent application in `s09` (`interactive_quiz`) using a distinct scenario/number set grounded in `01_source_facts.json`.
4. **D. Misconception Diagnosis:**
   - In `split_comparison` (`trap` vs. `positive`) and `s09` `interactive_quiz.explanation`: explicitly state (a) why the misconception seems plausible, (b) which assumption fails, (c) where the mechanism breaks, and (d) how to derive the correct result.
5. **E. Cognitive-Load Management:**
   - Enforce 1 new major concept per beat (`T1`), plain-language purpose before any `formula` (`T1`/`T4`), `<= 78`-char footer takeaways (`T6`), and progressive `visual.show` / `visualCues` reveals (`T4`) rather than stripping technical depth.
6. **F. Understanding Checkpoints:**
   - Separate **Introduction** (`P-03` JIT definition) → **Explanation** (`causal_chain`/`formula_breakdown`) → **Demonstration** (`worked_example`) → **Guided Prediction** (`P-04` mid-lesson question) → **Independent Application** (`s09` quiz testing mechanism/diagnosis, not mere recall).
7. **G. Whole-Picture Reconstruction (G-009):**
   - `s10` must explicitly recall the Scene 0 `realWorldProblem` actors/failure and explain how the lesson's mechanisms resolve it, before bridging to `nextPart`.
8. **H. Course-Level Continuity:**
   - Use `course_map.json` (`prerequisites`), `01_source_facts.json` (`dependencies.earlier`), and `course_glossary.json` (`priorGlossary` in `S5`) to trigger brief 1-sentence recaps when an `introduced_earlier` concept is needed for reasoning. Never treat prior generated `08_episode.json` files as factual sources.
