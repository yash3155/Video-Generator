# OpenLectern Repository Audit

**Date:** 2026-11-28  
**Scope:** Comprehensive audit of repository structure, instructional methodology, implementation, and quality systems  
**Status:** Audit-only. No files were modified.

---

## 1. Repository Structure Reviewed

### Top-Level Layout

```
openlectern/
├── AGENTS.md                   Agent instruction file (recently updated — see §4)
├── CLAUDE.md                   Claude Code configuration  
├── bin/openlectern.mjs         CLI entry point (registers tsx, imports src/cli/index.ts)
├── docs/
│   ├── ARCHITECTURE.md         System overview and 15-stage pipeline description
│   ├── BOOTSTRAP_PROMPT.md     Book-setup wizard instructions
│   ├── DECISIONS.md            Architecture decisions D-001..D-012
│   ├── EPISODE_GENERATION_PROCESS.md   SOP for generating episodes (recently updated)
│   ├── QA.md                   QA overview document
│   └── standards/              10 instructional standards documents (see §2)
├── prompts/
│   ├── research/chapter_extraction.md  Research extraction prompt
│   └── tasks/                  8 LLM task prompt templates (see §3)
├── schemas/json/               JSON Schema files (generated from Zod, committed)
├── src/
│   ├── cli/                    CLI commands and wizard
│   ├── core/                   Filesystem utilities, logging, paths
│   ├── llm/                    LLM provider integrations and task runner
│   ├── math/                   LaTeX sanitizer, KaTeX compiler, six-way verifier
│   ├── pedagogy/               Structure rules, narration metrics, term detector
│   ├── pipeline/               15 stages (S0–S14), gates, layout, artifacts
│   ├── qa/                     QA layers L1–L6, preflight, finding system
│   ├── remotion/               React/Remotion templates, 17 scene templates
│   ├── render/                 Video render, stills, bundling
│   ├── research/               Research connectors and gates
│   ├── schemas/                Zod schemas for all 10 artifacts
│   ├── theme/                  Design tokens
│   └── tts/                    TTS providers (Edge, Piper, OpenAI, ElevenLabs, Google)
├── tests/
│   ├── fixtures/               Bad (49 QA check fixtures), good (1 canon part), math, pedagogy
│   ├── math/                   Math engine unit tests
│   ├── pedagogy/               Structure, narration, terms tests
│   ├── pipeline/               Episode, gates, CLI, speech tests
│   ├── qa/                     Bad-fixtures coverage test, preflight test
│   ├── remotion/               Guard, registry, theme tests
│   └── schemas/                Schema parse tests for all 10 artifact types
└── workspace/
    └── books/hull/             Real content (chapters ch01–ch15, p1–p2 each)
```

### Pipeline Stage Sequence (confirmed in src/pipeline/stages.ts)

| Stage | File produced | LLM call | Standards injected |
|---|---|---|---|
| S0 | book.config.json | No | — |
| S1 | notebook_context.md | No | — |
| S2 | course_map.json | Yes | LEARNING_PROGRESSION, ORIENTATION_AND_SYNTHESIS |
| S3 | 01_source_facts.json | Yes | SOURCE_GROUNDING, FORMULA_RULES |
| S4 | 02_content_audit.json | No (gate only) | — |
| S5 | 03_concept_register.json | Yes | JIT_CONCEPT_CLARIFICATION |
| S6 | 04_lesson_plan.json | Yes | LEARNING_PROGRESSION, SCENE_STRUCTURE, ASSESSMENT [+ ORIENTATION_AND_SYNTHESIS if non-chapter] |
| S7 | 05_teaching_script.json+.md | Yes | NARRATION_CRAFT, JIT_CONCEPT_CLARIFICATION, SCENE_STRUCTURE, ASSESSMENT |
| S8 | 06_visual_brief.json + 07_storyboard.json | Yes (×2) | VISUAL_DESIGN, SCENE_STRUCTURE / VISUAL_DESIGN, FORMULA_RULES, ASSESSMENT, SOURCE_GROUNDING |
| S9 | 08_episode.json | Yes | VISUAL_DESIGN, FORMULA_RULES, ASSESSMENT, SOURCE_GROUNDING |
| S10 | 09_episode_compiled.json + audio/ | No | — |
| S11 | render/*.mp4 + stills | No | — |
| S12 | qa/report.json + .html | Yes (review call) | — |
| S13 | out/<book>/<chapter>/*.mp4 | No | — |
| S14 | out/<book>/index.html | No | — |

**Critical finding:** `INSTRUCTIONAL_METHODOLOGY.md` (created in the previous session) is **not injected into any stage's `standards` array** in `src/pipeline/stages.ts`. It exists as a documentation file but has no code path connecting it to actual LLM prompts. The old 10 standards files ARE injected; the new master document is not.

---

## 2. Canonical Standards Documents

### Existing (pre-audit) documents in `docs/standards/`

| File | Content | Injected by stages | Code check |
|---|---|---|---|
| LEARNING_PROGRESSION.md | 8-stage progression (intuition → why → what → how → workedExample → guided → independent → limitations) | S2, S6 | P-02 (checkProgression in structure-rules.ts) |
| SCENE_STRUCTURE.md | 12-scene canonical layout, beat counts, diversity rules | S6, S7, S8 | P-01, P-04, P-06, P-08, P-10 |
| ASSESSMENT.md | Interactive quiz 3-beat structure, option quality, spoiler rules | S6, S7, S9 | P-06, P-07, P-09, R-08 |
| NARRATION_CRAFT.md | Sentence metrics, collegiate voice, word budget, banned fillers | S7 | P-05 |
| JIT_CONCEPT_CLARIFICATION.md | Term definition at first mention, re-gloss rules | S5, S7 | P-03 |
| VISUAL_DESIGN.md | Layout rules, takeaway constraints, cue anchoring | S8, S9 | A-06, C-08, C-16, R-04, R-06 |
| SOURCE_GROUNDING.md | Citation, number grounding, fact coverage | S3, S9 | C-01..C-04 |
| FORMULA_RULES.md | LaTeX escaping, KaTeX compilation, six-way agreement | S3, S8, S9 | C-10..C-14 |
| ORIENTATION_AND_SYNTHESIS.md | Orientation (7-scene) and Synthesis (5-scene) structures | S2, S6 | Covered by layout.ts kindLayout() |
| QA_SEVERITY.md | BLOCKER/HIGH/MEDIUM/LOW taxonomy | Not injected (documentation only) | qa/finding.ts |
| **INSTRUCTIONAL_METHODOLOGY.md** | **NEW: 9 techniques, 9-stage architecture, /18 audit rubric** | **NOT INJECTED** | **NO CODE CHECK** |

### Duplicate / Redundant Content

The `INSTRUCTIONAL_METHODOLOGY.md` created in the previous session overlaps significantly with:

- `LEARNING_PROGRESSION.md`: The 8-stage progression is a subset of Stages 3–8 of the 9-stage architecture.
- `SCENE_STRUCTURE.md`: Scene 0 (hook) and T2 (Problem-First) address the same requirement from different angles.
- `ASSESSMENT.md`: Section T8 (Self-Check) and the existing Assessment standard cover the same requirement.
- `NARRATION_CRAFT.md`: T1/T7 requirements overlap with existing narration clarity rules.

**This creates dual authority for the same rules.** When a stage's `standards` array includes `SCENE_STRUCTURE` but not `INSTRUCTIONAL_METHODOLOGY`, the stage never sees T1–T9. When an agent reads AGENTS.md but the stage's prompt does not include the master document, the agent sees two different authority structures.

---

## 3. Task Prompt Templates

### Audit of Prompt Files (post previous session edits)

| File | Version | Methodology reference | Gate enforcement | Gap |
|---|---|---|---|---|
| lesson_plan.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | Zod+planGate (P-02 eight stages, misconception, predictionQuestions, causalChain) | The T1–T9 nine-technique requirement added to the prompt has **no corresponding gate**. An LLM can ignore T1–T9 and still pass all gates. |
| teaching_script.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | scriptGate (P-01, P-03, P-05, structure checks) | Same: nine-technique narration rules in the prompt are not gate-checked. |
| review.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | reviewGate (only checks lang field) | The Part B nine-technique rubric and Part C rejection conditions **are not validated by any gate**. The review output schema does not contain the rubric fields. |
| source_facts.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | factsGate (≥10 facts, id format, bookId/chapterId/partId match) | T2/T3/T8 requirements are prompt-only. |
| storyboard.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | storyboardGate (diversity, topology fit, beat coverage) | Topology→technique mapping is prompt-only. |
| episode_fill.md | v2 | INSTRUCTIONAL_METHODOLOGY.md | fillGate (episode checks, cue checks) | T6/T7/T8/T9 requirements are prompt-only. |
| concept_register.md | v1 | None | registerGate (concept ids, familiarity, term coverage) | No methodology reference. No anchor-and-family (T3) guidance. |
| course_map.md | v1 | None | courseMapGate (bookId, chapter coverage, acyclicity, minute ranges) | No methodology reference. No dependency map requirement. |

---

## 4. Instructional Methodology Assessment

### What the existing system enforces in code

The existing pedagogy engine (`src/pedagogy/`) enforces a coherent and well-tested set of instructional rules:

**Enforced by code (gates + tests):**
- **P-01**: Scene 0 must be a 4-beat problem-first hook; `novice` speaker on beat 1; definition-first opening blocked; beat 1 must contain a question mark.
- **P-02**: 8-stage learning progression (`intuition`, `why`, `what`, `how`, `workedExample`, `guided`, `independent`, `limitations`) must be mapped for each core concept.
- **P-03**: Every technical term, acronym, and symbol is detected, must be in the concept register, expanded at first mention, and given a plain definition.
- **P-04**: Causal chain card, prediction question before reveal, guided application before quiz, misconception split, roadmaps in scenes 0 and 10.
- **P-05**: Sentence length 8–22 words average (max 35); beat word budget 25–75; banned filler phrases.
- **P-06**: Quiz: exactly 3 beats, scenario ≥ 18 words, 4 options, `pauseAfterMs ≥ 3000`, reveal with explanation.
- **P-07**: Quiz tests only terms introduced before scene 9.
- **P-08**: Summary: exactly 8 rules, 6 beats, ranges `[0,0],[1,2],[3,4],[5,6],[7,8],[1,8]`; rules must match narration 1-to-1; rules must cover only taught content.
- **P-09**: No spoiler markers in quiz options.
- **P-10**: Template diversity: no adjacent repeats unless `pedagogicalContinuation: true`; max 30% per template; ≥5 distinct; topology→template fit.

**Enforced by tests:** 100% bad-fixture coverage (49 fixture files, one per check ID including P-01..P-10 and C-01..C-19 and A-01..A-07 and R-01..R-08 and Q-*).

**Enforced at task-validate time:** All `BLOCKER` and `HIGH` findings from contentGates block the pipeline and cause agent hand-off or repair retry.

### What the existing system does NOT enforce in code

The following important teaching requirements exist only in documentation or prompt text, with no corresponding automated gate:

1. **Concept dependency ordering** (T1 Progressive Disclosure): No code checks that a term's first use in narration comes after all its prerequisites have been taught. P-03 checks that each term is explained at first mention, but does not verify that prerequisite concepts have been taught before the dependent concept.

2. **Problem motivation before concept introduction at the mid-lesson level** (T2 Problem-First): P-01 enforces this for Scene 0 only. Mid-lesson scenes (1–8) have no gate preventing a bare definition opening.

3. **Anchor-and-family teaching structure** (T3): No gate. The concept register has `connectsTo` and `analogy` fields in its schema but nothing checks whether the lesson uses one concept as the anchor for a family.

4. **Nine-technique instructional quality scoring** (T1–T9, /18 rubric): No automated gate. This is intended for the L6 review, but the `QaReview` schema (confirmed in `src/schemas/qa.ts`) does not contain rubric score fields. The reviewGate only validates that `lang` matches.

5. **Historical artefact separation**: No gate. INSTRUCTIONAL_METHODOLOGY.md documents this rule, but nothing in the pipeline prevents reusing content from previous chapters.

6. **Stage 1 (Problem Motivation) in nine-stage architecture**: The existing 8-stage progression begins with `intuition`, not with the motivating problem. The problem is addressed by P-01 (hook) but only for Scene 0. If a lesson teaches three concepts across scenes 1–8, the second and third concepts have no mandatory problem-first setup.

7. **Whole-picture reconstruction (T9)**: P-04 requires a forward bridge in Scene 10 (the `whereWeAre` roadmap) but does not require Scene 10 to explicitly reconnect all taught concepts to the original problem from Scene 0.

8. **Independent problem-solving development**: No gate checks whether assessment (quiz) questions require genuine reasoning versus definition recall. P-06 ensures the quiz format is correct but not the cognitive level of the question.

---

## 5. Identified Contradictions

### Contradiction 1: Nine-stage architecture vs. eight-stage learning progression

**Location A:** `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` (created this session) — 9 stages: Problem/Motivation, Prerequisite Establishment, Anchor Concept, Progressive Development, Mechanism/Visual, Comparison/Application, Retrieval/Checks, Whole-Picture Reconstruction, Summary/Forward.

**Location B:** `docs/standards/LEARNING_PROGRESSION.md` and `src/schemas/plan.ts` — 8 stages: `intuition`, `why`, `what`, `how`, `workedExample`, `guided`, `independent`, `limitations`.

**Location C:** `src/pipeline/layout.ts` and `src/pipeline/stages.ts` — CHAPTER kind has exactly `12` scenes and `sceneCount: 12`. The P-02 check in `src/pedagogy/structure-rules.ts` calls `checkProgression(ep, plan)`, which validates the 8-stage schema fields against the episode.

**Impact:** The 9-stage architecture has no schema enforcement. It is authoritative in INSTRUCTIONAL_METHODOLOGY.md but the actual pipeline schema (`LessonPlan` Zod type) uses 8 stages. Any agent told to follow the 9-stage framework will produce a `04_lesson_plan.json` that violates P-02 if it tries to add new stage fields, or will silently map nine stages to eight schema fields with no validation.

### Contradiction 2: Fixed 12-scene structure vs. adaptive teaching

**Location A:** `src/pipeline/layout.ts` — `CHAPTER.sceneCount = 12`; `fixedTemplates: { 0: "chat_story", 9: "interactive_quiz", 11: "summary_thread" }`; `beatCounts: { 0: 4, 9: 3, 11: 6 }`.

**Location B:** `src/pedagogy/structure-rules.ts` `checkProgression()` — validates that scene indices match a 12-scene layout: "if indexes !== want" is HIGH.

**Location C:** `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` — "This architecture is a teaching framework, not a rigid scene-count requirement."

**Impact:** The documentation says the nine-stage architecture is not rigid but the code enforces an exact 12-scene layout with three scenes locked. For topics that need 10 or 14 scenes, the code wins. The documentation's "not rigid" claim is false with respect to the actual engine.

### Contradiction 3: Mandatory `visual.show: []` on quiz beats vs. element-based shows

**Location A:** `docs/EPISODE_GENERATION_PROCESS.md` and `src/qa/preflight.ts` — explicitly checks `visual.show: []` on interactive_quiz beats and raises A-06 BLOCKER if non-empty.

**Location B:** `docs/standards/ASSESSMENT.md` — "options visible during thinking pause" and "options turn green on reveal" — implies that options must be visible.

**Location C:** `src/remotion/templates/schemas.ts` and the interactive_quiz template — `phase` controls option visibility independently of `visual.show`; options are always rendered but controlled by the `phase` field.

**Impact:** No actual conflict — `visual.show` controls sequential element animation while `phase` controls quiz state. But the documentation in ASSESSMENT.md creates confusion because it says "options visible" without explaining that this is managed by `phase` not `visual.show`. Agents following documentation may try to put option element IDs in `visual.show`, triggering A-06 BLOCKERs.

### Contradiction 4: `--no-review` workflow vs. expert instructional review

**Location A:** `docs/EPISODE_GENERATION_PROCESS.md` — Gate 4: "Run S12 --no-review (releasable: true)" as a standard workflow step.

**Location B:** `src/pipeline/stages.ts` S12 — `--no-review` skips the L6 LLM review call and writes `review: null` in the QA report. The `Q-REVIEW` check in the registry is only triggered on `release` mode.

**Location C:** `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` — Part B nine-technique audit "Every lesson must be evaluated against all nine techniques before production approval."

**Impact:** The standard workflow (`S12 --no-review`) bypasses the only stage that could enforce the nine-technique audit. The methodology says every lesson must be evaluated; the standard workflow explicitly skips that evaluation. `release` mode (Gate 5) does require `Q-REVIEW` to pass but it only checks that a review exists (the `lang` field), not its content.

### Contradiction 5: Source-grounding rules vs. analogies and hypotheticals

**Location A:** `src/pipeline/gates.ts` `factsGate` and C-03/C-04 checks — every number on screen or in narration must come from `01_source_facts.json` or be badged `isHypothetical: true`.

**Location B:** `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` T3 (Anchor-and-Family) and T2 (Problem-First) — analogies and "relatable examples" are required for conceptual understanding. `docs/standards/NARRATION_CRAFT.md` — "One fresh, domain-appropriate analogy per core concept."

**Location C:** `src/schemas/register.ts` — `analogy` field on `RegisteredConcept` is optional and unvalidated. No gate checks whether the analogy appears in any scene.

**Impact:** Analogies that use numbers (e.g., "if a pizza costs $10...") not in the source facts will fail C-03/C-04. The methodology requires fresh analogies; the grounding gate restricts inventing numbers. The workaround (marking hypothetical) works but is not documented in the analogy guidance.

### Contradiction 6: Fixed sentence length limits vs. complex concept depth

**Location A:** `src/pedagogy/narration-metrics.ts` — `SENTENCE_LIMITS = { avgMin: 8, avgMax: 22, max: 35 }`. P-05 is HIGH if any sentence exceeds 35 words.

**Location B:** `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` — "Make abstract mechanisms visible. Explain relationships explicitly." Some causal chain explanations, by their nature, require compound sentences to show mechanism ("When X happens because Y causes Z, the result is W, which means...").

**Location C:** `src/pedagogy/narration-metrics.ts` — Hindi budget factor `1.3` is applied to max words per beat but NOT to sentence length. Hindi sentences can be grammatically longer than English without violating linguistic norms.

**Impact:** The 35-word sentence cap can prevent adequate causal explanations. The cap is enforced as HIGH (release-blocking). Hindi narration has an extended word budget per beat but the same sentence-length cap, which may be linguistically inappropriate.

### Contradiction 7: QA documentation (docs/QA.md) vs. actual implemented checks

**Location A:** `docs/QA.md` (recently updated) — claims "49 automated checks" and lists C-01..C-19, A-01..A-07, R-01..R-08, etc.

**Location B:** `src/qa/registry.ts` — `QA_CHECKS` array is the authoritative list. Contains: S-01..S-05, P-01..P-10, C-01..C-19 (via run.ran.push at end of content.ts), A-01..A-07, R-01..R-08, Q-MOCK, Q-DRAFT, Q-REVIEW, Q-FALLBACK.

**Location C:** `tests/qa/bad-fixtures.test.ts` — iterates `QA_CHECK_IDS` and asserts 100% fixture coverage. The fixture directory confirms: S-01..S-05, P-01..P-10, C-01..C-15 (bad fixtures), A-01..A-07, R-01..R-08, Q-DRAFT, Q-FALLBACK, Q-MOCK, Q-REVIEW. C-16, C-17, C-18, C-19 appear in `run.ran.push` in content.ts but have **no bad fixture** in `tests/fixtures/bad/`.

**Impact:** Checks C-16 through C-19 are listed in `run.ran` but have no corresponding bad fixture in the test suite. They either (a) are covered by a fixture not labeled C-16/C-17/C-18/C-19, or (b) are not independently tested. This is a test coverage gap, not a documentation gap.

### Contradiction 8: Duplicate methodology and learning progression

Before the previous session, `LEARNING_PROGRESSION.md` was the sole learning-stage document. After the previous session, `INSTRUCTIONAL_METHODOLOGY.md` exists and contains a superset. The subordination callout added to `LEARNING_PROGRESSION.md` helps but does not remove the duplicate content. Both documents continue to describe the learning stages in different terms (8 stages vs. 9 stages, different naming conventions).

**Impact:** Agents reading `LEARNING_PROGRESSION.md` from the stage's `standards` injection see one framework. Agents reading `INSTRUCTIONAL_METHODOLOGY.md` from AGENTS.md or task prompts see a different framework. The two frameworks have different stage names, different counts, and different emphasis. No reconciliation procedure exists.

---

## 6. Instructional Gaps for Beginners

### Gap A: Concept dependency ordering is not enforced

The system registers `connectsTo` on each concept and `dependencies.earlier` in `source_facts.json`, but no gate checks that Scene X does not introduce Concept B (which depends on Concept A) before Scene Y (where Concept A is taught). A lesson that presents "bootstrapping" before "zero rates" will pass all current gates.

### Gap B: Mid-lesson scenes have no problem-first requirement

P-01 requires Scene 0 to be a problem-first hook. Scenes 1–8 have no corresponding requirement. An agent can open Scene 3 with a bare definition ("A zero rate is...") and pass all current gates, violating the fundamental instructional philosophy.

### Gap C: Assessment questions are not evaluated for cognitive level

P-06 checks the structural correctness of the quiz (3 beats, 4 options, thinking pause) but not the cognitive depth. A quiz question that is pure recall ("What is the formula for a forward rate?") passes all gates equally with one that requires genuine reasoning ("Given a rising zero curve, predict whether the 2-year forward rate is above or below the 2-year spot rate, and explain why").

### Gap D: No synthesis requirement within a lesson

T9 (Whole-Picture Reconstruction) exists in INSTRUCTIONAL_METHODOLOGY.md and partially in P-04 (forward bridge in Scene 10). However, P-04 as implemented checks for the presence of a roadmap element and a forward-bridge narration, not for explicit reconnection of all taught concepts to the Scene 0 problem. The check is structural, not conceptual.

### Gap E: Course-level concept dependency is documented but not gated

`source_facts.json` has a `dependencies.earlier` field listing prerequisite chapters. `course_map.json` has a `prerequisites` field. These are schema-validated (the prerequisite graph must be acyclic per courseMapGate). However, nothing checks whether a lesson's narration actually recaps or references the specific prerequisite concepts it depends on when those concepts are needed.

### Gap F: Analogy freshness is registered but not verified against episodes

`03_concept_register.json` has an `analogy` field per concept and `course_glossary.json` tracks analogies used across parts. The analogies-used denylist prevents reuse across parts (documented in NARRATION_CRAFT.md). However, nothing checks whether the analogy registered in the concept register actually appears in the lesson's narration.

### Gap G: The QaReview schema does not support the nine-technique audit

`src/schemas/qa.ts` defines `QaReview` as `{ lang: string, scores: { accuracy, clarity, vividness, sync, visual_quality, freshness }, findings: [...], summary: string }`. The review prompt (review.md v2) now requests a Part B nine-technique audit table, but the output schema has no place for it. If an agent fills in the rubric in the JSON output, Zod will reject the extra fields or ignore them (strict mode depends on schema configuration). The `reviewGate` only checks `lang`. The rubric scores will not be stored, validated, or enforced.

---

## 7. What Is Enforced in Code vs. Documented

### Code-enforced (confirmed by test fixtures and gate functions)

| Rule | Code location | Test |
|---|---|---|
| Scene 0: 4-beat hook, novice speaker, no definition first | structure-rules.ts checkHook() | tests/pedagogy/structure.test.ts, tests/fixtures/bad/P-01 |
| 8-stage progression mapped for each core concept | structure-rules.ts checkProgression() | tests/fixtures/bad/P-02 |
| JIT term definition at first mention | concept-register.ts checkTermIntroductions() | tests/fixtures/bad/P-03 |
| Causal chain, prediction question, misconception, roadmaps | structure-rules.ts checkRequired() | tests/fixtures/bad/P-04 |
| Sentence ≤35 words, beat 25–75 words, no fillers | narration-metrics.ts checkNarrationCraft() | tests/fixtures/bad/P-05 |
| Quiz: 3 beats, thinking ≥3s, 4 options, spoiler-free | structure-rules.ts checkQuiz()/checkSummary() | tests/fixtures/bad/P-06, P-09 |
| Quiz tests only taught terms | concept-register.ts checkQuizTerms() | tests/fixtures/bad/P-07 |
| Summary: 8 rules, 6 beats, range alignment, no preview | structure-rules.ts checkSummary() | tests/fixtures/bad/P-08 |
| Template diversity: no repeats, max 30%, ≥5 distinct | structure-rules.ts checkDiversity() | tests/fixtures/bad/P-10 |
| Number grounding, formula coverage, fact coverage | content.ts contentChecks() | tests/fixtures/bad/C-01..C-04 |
| LaTeX escaping, KaTeX, six-way agreement | math/*.ts | tests/fixtures/bad/C-10..C-14 |
| VisualCue anchors valid and verbatim in narration | content.ts cueChecks() | tests/fixtures/bad/A-06 |
| Audio freshness, duration, loudness | qa/audio.ts audioChecks() | tests/fixtures/bad/A-01..A-05 |
| Video container, overflow, contrast, caption | qa/render.ts renderChecks() | tests/fixtures/bad/R-01..R-08 |
| Legacy artifact rejection | qa/preflight.ts | tests/qa/preflight.test.ts |

### Documented but not code-enforced

| Rule | Documentation location | Enforcement gap |
|---|---|---|
| Concept dependency ordering (prerequisite before dependent) | INSTRUCTIONAL_METHODOLOGY.md T1 | No code |
| Mid-lesson problem-first (scenes 1–8) | INSTRUCTIONAL_METHODOLOGY.md T2 | P-01 covers only scene 0 |
| Anchor-and-family teaching structure | INSTRUCTIONAL_METHODOLOGY.md T3 | No code; `connectsTo` field exists but unused by gates |
| Nine-technique quality rubric (/18) | INSTRUCTIONAL_METHODOLOGY.md §8, review.md v2 | No gate; QaReview schema has no rubric fields |
| Mandatory rejection conditions (Part C, review.md) | review.md v2 | No gate validates these; reviewGate only checks `lang` |
| Whole-picture reconnection (conceptual, not structural) | INSTRUCTIONAL_METHODOLOGY.md T9 | P-04 checks structural presence only |
| Assessment cognitive depth | INSTRUCTIONAL_METHODOLOGY.md T8 | No code; P-06 checks format only |
| Analogy in narration matches registered analogy | NARRATION_CRAFT.md | Analogy field in register, but no episode-narration check |
| Historical artefact non-authority | INSTRUCTIONAL_METHODOLOGY.md §6 | No code |

---

## 8. File Inventory: Canonical vs. Duplicate vs. Obsolete

### Canonical files

- `src/pedagogy/structure-rules.ts` — definitive implementation of P-01, P-02, P-04, P-06, P-08, P-09, P-10
- `src/schemas/plan.ts` — definitive schema for 8-stage lesson plan
- `src/pipeline/layout.ts` — definitive source of scene count, fixed templates, and kind layouts
- `src/qa/registry.ts` — definitive list of all 49 QA check IDs
- `tests/fixtures/good/demo-ch01-p1/` — the canonical passing episode used for all mutation tests
- `tests/fixtures/qa/clean/` — the canonical clean fixture used for preflight tests

### No duplicates found

No obsolete legacy files (`02_lesson_plan.json`, `03_math_blueprint.json`, `04_pedagogical_script.json`) exist in the `docs/standards/` or `src/` directories. The workspace (`workspace/books/hull/`) was not inspected for content data.

### Potentially conflicting documents

- `docs/standards/LEARNING_PROGRESSION.md` and `docs/standards/INSTRUCTIONAL_METHODOLOGY.md` — both describe the lesson stages with different counts (8 vs. 9) and different terminology. The relationship is documented via a callout in LEARNING_PROGRESSION.md but the content overlap remains.
- `docs/QA.md` and `src/qa/registry.ts` — the doc claims "49 checks"; the registry is the authoritative list. The doc was recently updated to reference INSTRUCTIONAL_METHODOLOGY.md but still refers to 6 L6 axes while the updated review prompt now has three parts.

---

*Audit complete. No files were modified.*
