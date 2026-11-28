# OpenLectern Instructional Gap Analysis

**Date:** 2026-11-28  
**Scope:** Evidence-based gap analysis comparing documented instructional standards against actual code, schemas, gates, and QA checks  
**Status:** Audit-only. No existing files were modified.

---

## Summary of Findings

| Severity | Count | Gap IDs |
|---|---|---|
| **CRITICAL** | 2 | G-001, G-002 |
| **HIGH** | 3 | G-003, G-004, G-005 |
| **MEDIUM** | 5 | G-006, G-007, G-008, G-009, G-010 |
| **LOW** | 2 | G-011, G-012 |

---

## Detailed Gap Register

### G-001: `INSTRUCTIONAL_METHODOLOGY.md` Is Not Injected into Any Pipeline Stage
- **Severity:** CRITICAL
- **Type:** Code-related / Architectural
- **Existing Behaviour:** Each LLM stage in `src/pipeline/stages.ts` injects specific standards files via `standardsText([...])` (defined in `src/pipeline/artifacts.ts` L63–69). The injected standards are the 10 pre-existing documents (`LEARNING_PROGRESSION`, `ORIENTATION_AND_SYNTHESIS`, `SOURCE_GROUNDING`, `FORMULA_RULES`, `JIT_CONCEPT_CLARIFICATION`, `SCENE_STRUCTURE`, `ASSESSMENT`, `NARRATION_CRAFT`, `VISUAL_DESIGN`). `INSTRUCTIONAL_METHODOLOGY.md` is never passed to `standardsText()` in any stage.
- **Expected Behaviour:** The permanent master instructional standard (`docs/standards/INSTRUCTIONAL_METHODOLOGY.md`) should govern lesson planning, script writing, visual design, and quality review across all pipeline execution modes (API LLM and Agent-as-LLM).
- **Why It Matters for Learning:** In API-driven runs or automated pipelines that only read the generated `prompt.md` (without manually reading `AGENTS.md`), the LLM never sees T1–T9, the 9-stage architecture, or the /18 quality rubric. Even in Agent-as-LLM mode, the stage prompt omits the master standard while injecting older, overlapping standards, creating split authority.
- **Evidence:**
  - `src/pipeline/artifacts.ts` L63–69 (`standardsText` reads `docs/standards/<NAME>.md`)
  - `src/pipeline/stages.ts` (S2–S9 `standardsText` calls omit `INSTRUCTIONAL_METHODOLOGY`)
- **Suggested Improvement Direction:** Determine whether to inject `INSTRUCTIONAL_METHODOLOGY` into S6 (`lesson_plan`), S7 (`teaching_script`), S9 (`episode_fill`), and S12 (`review`), or consolidate overlapping rules so a single canonical standard is injected without bloating prompt token budgets.

---

### G-002: `QaReview` Schema Has No Nine-Technique Rubric Fields
- **Severity:** CRITICAL
- **Type:** Code-related / Schema-related
- **Existing Behaviour:** `QaReview` in `src/schemas/qa.ts` (L33–47) only defines:
  - `lang: string`
  - `scores`: 6 integer axes (`accuracy`, `clarity`, `vividness`, `sync`, `visual_quality`, `freshness`) scored 1–5
  - `findings`: array of `{ sceneId?, beatId?, axis, issue, suggestion }`
  - `summary: string`
  Meanwhile, `prompts/tasks/review.md` (v2) instructs the reviewer to score the 9-technique rubric (/18) and check mandatory rejection conditions. `reviewGate` (`src/pipeline/gates.ts` L210–212) only checks `r.lang === input.lang`.
- **Expected Behaviour:** The `review` task output schema and `reviewGate` should capture and validate the nine-technique instructional rubric scores and mandatory rejection flags if L6 is expected to enforce `INSTRUCTIONAL_METHODOLOGY.md`.
- **Why It Matters for Learning:** Even when L6 runs, the reviewer cannot return structured T1–T9 rubric scores or rejection flags in `output.json` without failing Zod validation (`additionalProperties` / strict schema expectations in `output.schema.json`) or having those fields discarded/ignored by `releaseChecks()` (`src/qa/report.ts` L37–41).
- **Evidence:**
  - `src/schemas/qa.ts` L33–47 (`ReviewAxis`, `QaReview`)
  - `src/pipeline/gates.ts` L210–212 (`reviewGate`)
  - `src/qa/report.ts` L37–41 (`releaseChecks` only checks `score < 4` on the 6 `ReviewAxis` scores)
- **Suggested Improvement Direction:** Extend `QaReview` (or add an optional/structured `instructionalRubric` object) in `src/schemas/qa.ts`, regenerate `schemas/json/`, and update `reviewGate` / `releaseChecks` to enforce the ≥13/18 threshold and 0 mandatory rejection conditions.

---

### G-003: 9-Stage Architecture vs. 8-Stage `LessonPlan` Schema Conflict
- **Severity:** HIGH
- **Type:** Architectural / Schema-related
- **Existing Behaviour:** `LessonPlan` in `src/schemas/plan.ts` (L12–21) hardcodes `coreConcepts[*].stages` as an object with exactly 8 required keys: `intuition`, `why`, `what`, `how`, `workedExample`, `guided`, `independent`, `limitations`. `checkProgression` (`P-02` in `src/pedagogy/structure-rules.ts` L95–116) enforces that these 8 stages map to valid scenes in ascending order (`intuition` → `why` → `what` → `how` → `workedExample` → `guided` → `independent`). `INSTRUCTIONAL_METHODOLOGY.md` defines a 9-stage mandatory lesson architecture.
- **Expected Behaviour:** The lesson architecture documented in `INSTRUCTIONAL_METHODOLOGY.md` and the `LessonPlan` schema / `P-02` gate should map cleanly to one another without forcing authors or LLMs to reconcile two different stage counts.
- **Why It Matters for Learning:** Agents following `INSTRUCTIONAL_METHODOLOGY.md` (9 stages) may attempt to structure plans around 9 stages while `output.schema.json` and `planGate` strictly enforce the 8 `coreConcepts[*].stages` keys. Conversely, an LLM following `LessonPlan` may omit Stage 1 (Problem & Motivation) or Stage 9 (Whole-Picture Reconstruction) at the concept level because they are not keys in `stages`.
- **Evidence:**
  - `src/schemas/plan.ts` L12–21 (`coreConcepts[*].stages`)
  - `src/pedagogy/structure-rules.ts` L95–116 (`checkProgression`)
  - `src/pipeline/gates.ts` L157–161 (`planGate`)
- **Suggested Improvement Direction:** Explicitly document the mapping between the 9-stage lesson-level architecture (which spans Scene 0 hook through Scene 10/11 reconstruction) and the 8-stage per-concept `stages` object in `LessonPlan`, rather than breaking the existing 8-key `LessonPlan` Zod contract.

---

### G-004: Fixed 12-Scene Structure vs. Adaptive Teaching Claims
- **Severity:** HIGH
- **Type:** Architectural / Documentation-only vs. Code-related
- **Existing Behaviour:** `src/pipeline/layout.ts` (L19–29) defines `CHAPTER.sceneCount = 12`, with fixed templates (`0: "chat_story"`, `9: "interactive_quiz"`, `11: "summary_thread"`) and fixed beat counts (`0: 4`, `9: 3`, `11: 6`). `planGate` (`src/pipeline/gates.ts` L148–151) rejects any `chapter_part` `LessonPlan` whose `sceneOutline` indexes are not `0,1,2,3,4,5,6,7,8,9,10,11`. However, `INSTRUCTIONAL_METHODOLOGY.md` states that the architecture is a teaching framework, not a rigid scene-count requirement.
- **Expected Behaviour:** Documentation and code should agree on whether scene counts are fixed (12 for `chapter_part`, 7 for `orientation`, 5 for `synthesis`) or adaptive.
- **Why It Matters for Learning:** If an agent or author believes scene counts are flexible and designs a 9-scene or 14-scene lesson for a complex or simple topic, `planGate` will immediately reject it. Conversely, forcing every `chapter_part` into 12 scenes can cause padding on thin topics or compression on dense topics.
- **Evidence:**
  - `src/pipeline/layout.ts` L19–53 (`CHAPTER`, `ORIENTATION`, `SYNTHESIS`)
  - `src/pipeline/gates.ts` L148–151 (`planGate` scene index check)
- **Suggested Improvement Direction:** Clarify in `INSTRUCTIONAL_METHODOLOGY.md` that OpenLectern's current video engine enforces fixed scene counts per `PartKind` (12 / 7 / 5) and fixed anchor scenes (0, 9, 11 for chapters), while scenes 3–8 are adaptive within that envelope.

---

### G-005: `--no-review` Workflow Bypasses L6 Instructional Quality Gate
- **Severity:** HIGH
- **Type:** Process / Code-related
- **Existing Behaviour:** `docs/EPISODE_GENERATION_PROCESS.md` (Gate 4) instructs running `S12 --no-review`. In `src/pipeline/stages.ts` (L783–788, L826–841), `--no-review` causes `S12` to skip the `review` LLM call entirely. In `src/qa/report.ts` (L42, L55), `Q-REVIEW` is marked `"skipped"` and `release.releasable` still evaluates to `true` as long as `BLOCKER === 0 && HIGH === 0`.
- **Expected Behaviour:** Release-grade lessons should not pass as `releasable: true` without an instructional quality review if the nine-technique audit (≥13/18) is mandatory for release.
- **Why It Matters for Learning:** All automated L1–L5 checks (`S-*`, `P-*`, `C-*`, `A-*`, `R-*`) verify structural, grounding, math, audio, and layout correctness—none of them verify whether an explanation actually builds intuition, uses progressive disclosure across scenes 3–8, or achieves ≥13/18 on T1–T9. Skipping L6 removes the only semantic/pedagogical review layer.
- **Evidence:**
  - `src/pipeline/stages.ts` L783–788 (`reviewSkipReason`) & L826–841
  - `src/qa/report.ts` L37–42, L55 (`Q-REVIEW` skipped, `releasable` unaffected)
  - `docs/EPISODE_GENERATION_PROCESS.md` (Gate 4 `S12 --no-review`)
- **Suggested Improvement Direction:** Distinguish draft/preflight QA (`--no-review` permitted) from final release packaging (`S13`), or run a lightweight/agent-handoff L6 review before `S13` so `Q-REVIEW` is evaluated for release artifacts.

---

### G-006: Mid-Lesson Problem-First (T2) Not Enforced Beyond Scene 0
- **Severity:** MEDIUM
- **Type:** Code-related / Prompt-related
- **Existing Behaviour:** `checkHook` (`P-01` in `src/pedagogy/structure-rules.ts` L78–93) checks that Scene 0 has 4 beats (`novice` asks a question, `mentor` sets the situation, no `DEFINITION_FIRST` match in beat 1). Scenes 1–8 have no check verifying that new major concepts or formulas are preceded by a problem/motivation before their definition or equation is presented.
- **Expected Behaviour:** Under T2 (Problem-First Teaching) and T1 (Progressive Disclosure), major concepts and formulas introduced in scenes 3–8 should also establish the problem/purpose before presenting the formal definition or formula.
- **Why It Matters for Learning:** Beginners often encounter a second or third concept mid-lesson (e.g., in Scene 4 or 6) as an abrupt textbook definition or unmotivated formula, even when Scene 0 had a strong hook.
- **Evidence:**
  - `src/pedagogy/structure-rules.ts` L78–93 (`checkHook` only checks `s.index === 0`)
- **Suggested Improvement Direction:** Add prompt-level guidance in `teaching_script.md` requiring a problem/purpose beat before any formula or new concept in scenes 3–8, and optionally add a non-blocking/MEDIUM heuristic check in `structure-rules.ts` (e.g., checking `isDefinitionFirst` on the opening beat of concept-introducing scenes).

---

### G-007: Concept Dependency Ordering (T1) Is Not Gate-Checked
- **Severity:** MEDIUM
- **Type:** Code-related
- **Existing Behaviour:** `RegisteredConcept` in `src/schemas/register.ts` (L12, L15) includes `connectsTo` and `familiarity` (`new`, `introduced_earlier`, `assumed_known`). `registerGate` (`src/pipeline/gates.ts` L135–144) only checks duplicate IDs, fact term coverage, and `factIds` validity. `planGate` and `checkProgression` (`P-02`) check stage order *within* each concept, not dependency order *between* concepts.
- **Expected Behaviour:** If Concept B depends on Concept A (`connectsTo` or prerequisite in `01_source_facts.json`), Concept A's `what`/`how` should be taught in an earlier scene (or earlier beat) than Concept B's `how`/`workedExample`.
- **Why It Matters for Learning:** Beginners fail to construct a connected mental model when a dependent concept is used before its prerequisite is established.
- **Evidence:**
  - `src/schemas/register.ts` L12–16 (`connectsTo`, `familiarity`)
  - `src/pipeline/gates.ts` L135–171 (`registerGate`, `planGate`)
  - `src/pedagogy/structure-rules.ts` L95–116 (`checkProgression`)
- **Suggested Improvement Direction:** Add a dependency-ordering check (or prompt-level self-audit in `lesson_plan.md`) verifying that `new` concepts referenced as prerequisites are introduced in earlier scenes than their dependents.

---

### G-008: Assessment Cognitive Depth Not Checked (Format-Only Quiz Gate)
- **Severity:** MEDIUM
- **Type:** Code-related / Prompt-related
- **Existing Behaviour:** `checkQuiz` (`P-06` in `src/pedagogy/structure-rules.ts` L216–242) validates quiz structure: 3 beats, `question`/`thinking`/`reveal` phases, `question` length ≥ 18 words, 4 distinct options, `correctIndex` in 0–3, `pauseAfterMs >= 3000`, non-empty `explanation`, and no spoilers (`P-09`). `P-07` checks that quiz terms were taught earlier. Nothing checks whether the question tests conceptual reasoning/application rather than surface recall or arithmetic plug-and-chug.
- **Expected Behaviour:** Under T8 (Self-Check and Deliberate Pause) and `ASSESSMENT.md`, quiz questions should require applying the lesson's mechanism or diagnosing a misconception, and the reveal explanation should explain why the distractors fail.
- **Why It Matters for Learning:** A quiz can be ≥ 18 words long and still be a trivial definition-matching question, giving learners a false sense of mastery.
- **Evidence:**
  - `src/pedagogy/structure-rules.ts` L216–242 (`checkQuiz`)
- **Suggested Improvement Direction:** Enforce cognitive-depth evaluation in the L6 `review` rubric (T8) and strengthen `teaching_script.md` / `episode_fill.md` prompts to require distractor-rejection explanations in `interactive_quiz.explanation`.

---

### G-009: Whole-Picture Reconstruction (T9) Is Structural, Not Conceptual
- **Severity:** MEDIUM
- **Type:** Code-related / Prompt-related
- **Existing Behaviour:** `checkRequiredElements` (`P-04` in `src/pedagogy/structure-rules.ts` L144–211) verifies that Scene 10 contains a `roadmap` or `whereWeAre` object and a forward-bridge regex/stem match to `nextPart`. `checkSummary` (`P-08` L266–355) checks that Scene 11 has 8 rules, 6 beats, fixed ranges, and stems overlapping with scenes 0–9. Neither checks whether Scene 10/11 reconnects the learned concepts back to the original Scene 0 problem.
- **Expected Behaviour:** Under T9 (Whole-Picture Reconstruction), the closing synthesis (Scene 10) and summary (Scene 11) should explicitly tie the mechanism and rules back to the opening problem from Scene 0.
- **Why It Matters for Learning:** Beginners often remember isolated rules from a summary without remembering how those rules solve the motivating problem introduced at the start.
- **Evidence:**
  - `src/pedagogy/structure-rules.ts` L144–213 (`P-04` roadmap & bridge checks), L266–355 (`P-08` summary checks)
- **Suggested Improvement Direction:** Add explicit Scene 0 problem-callback requirements to `teaching_script.md` for Scene 10, and evaluate T9 reconnection in L6 `review`.

---

### G-010: Nine-Technique Rejection Conditions Have No Automated Gate
- **Severity:** MEDIUM
- **Type:** Code-related
- **Existing Behaviour:** `prompts/tasks/review.md` (v2) defines Part C mandatory rejection conditions (e.g., unexplained formula, missing retrieval practice, disconnected conceptual blocks), but `reviewGate` (`src/pipeline/gates.ts` L210–212) and `releaseChecks` (`src/qa/report.ts` L37–41) have no field or logic to read or block on Part C rejection conditions.
- **Expected Behaviour:** If a reviewer flags a mandatory instructional rejection condition, `S12` should emit a `BLOCKER` or `HIGH` finding so `release.releasable` becomes `false`.
- **Why It Matters for Learning:** Without schema-backed rejection flags, a reviewer's instructional rejection can be buried in free-text `summary` while all 6 `QaReview.scores` happen to be ≥ 4, allowing the episode to pass as releasable.
- **Evidence:**
  - `src/schemas/qa.ts` L34–46 (`QaReview`)
  - `src/pipeline/gates.ts` L210–212 (`reviewGate`)
  - `src/qa/report.ts` L37–41 (`releaseChecks`)
- **Suggested Improvement Direction:** Pair with G-002: add `instructionalRejection: boolean` (or `rejectionReasons: string[]`) to `QaReview` and map `true` to a `BLOCKER`/`HIGH` `Q-REVIEW` finding in `releaseChecks()`.

---

### G-011: Analogy Registration vs. Narration Verification Gap
- **Severity:** LOW
- **Type:** Code-related / Prompt-related
- **Existing Behaviour:** `RegisteredConcept` (`src/schemas/register.ts` L13) has an optional `analogy: string` field. However, no gate in `src/pedagogy/` or `src/qa/content.ts` verifies that a registered analogy is actually used or explained in `05_teaching_script.json` or `08_episode.json`.
- **Expected Behaviour:** When a concept has a registered analogy in `03_concept_register.json`, the teaching script should incorporate it (or explain where the analogy breaks down).
- **Why It Matters for Learning:** Analogies planned in S5 can be silently dropped during S7 script generation without any warning.
- **Evidence:**
  - `src/schemas/register.ts` L13 (`analogy: z.string().optional()`)
- **Suggested Improvement Direction:** Add a prompt reminder in `teaching_script.md` to use registered analogies from `03_concept_register.json` (and note their limits), or add a `LOW`/`MEDIUM` advisory check.

---

### G-012: Hindi Readability Grade Not Measured in Narration Craft (`P-05`)
- **Severity:** LOW
- **Type:** Code-related
- **Existing Behaviour:** `checkNarrationCraft` (`P-05` in `src/pedagogy/narration-metrics.ts` L107–159) scales `BEAT_WORD_BUDGET.max` (75) and `SENTENCE_LIMITS.max` (35) by `BUDGET_FACTOR.hi = 1.3` (giving 98 words/beat and 46 words/sentence for Hindi). However, `fleschKincaidGrade` (L60–66, L89) only runs when `lang.split("-")[0] === "en"`, leaving `grade` `undefined` for Hindi.
- **Expected Behaviour:** Bilingual parity (`AGENTS.md`) aims for equal clarity in both `en` and `hi`. While Flesch-Kincaid is English-specific, Hindi narration currently has no readability-complexity check beyond word/sentence counts and banned English fillers.
- **Why It Matters for Learning:** Overly dense Sanskritized Hindi vocabulary or nested clauses can pass `P-05` as long as sentences stay under 46 words.
- **Evidence:**
  - `src/pedagogy/narration-metrics.ts` L14–21 (`AUDIENCE_MAX_GRADE`, `BUDGET_FACTOR`), L89 (`grade: lang.split("-")[0] === "en" ? fleschKincaidGrade(text) : undefined`)
- **Suggested Improvement Direction:** Keep `BUDGET_FACTOR.hi = 1.3` as-is (do not tighten sentence caps for Hindi), and optionally add Hindi-specific jargon/filler checks or rely on bilingual L6 review (`review_hi`) for Hindi clarity.
