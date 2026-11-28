# OpenLectern Instructional Methodology Standard

**Version 1.0 — Project-Wide Authority Document**

This document is the single authoritative source of truth for the instructional design standard that governs every educational video produced by OpenLectern, regardless of subject, chapter, difficulty, or production format.

It is referenced explicitly by AGENTS.md, all task prompts, and the QA review layer. Any conflict between this document and any other file is resolved in favour of this document.

---

## 1. Fundamental Instructional Philosophy

The objective of an educational video is not merely to communicate information.

The objective is to help the learner construct a connected mental model of the subject.

A learner must be able to:

1. Understand **why a concept exists**.
2. Explain **the problem it solves**.
3. Understand **its internal mechanism**.
4. Connect it **to previously learned concepts**.
5. Distinguish it **from related concepts**.
6. Apply it **to a new situation**.
7. Reconstruct the complete explanation **independently**.

The teaching process must move progressively from:

> **Problem → Intuition → Concept → Mechanism → Example → Application → Retrieval → Reconstruction**

Never assume that presenting a definition, formula, diagram, or example automatically produces understanding.

---

## 2. The Nine Core Instructional Techniques

These nine techniques constitute the mandatory instructional methodology for all educational content (documented requirement, evaluated during human/L6 review). They must be applied intelligently throughout the lesson rather than mechanically inserted into every scene. A technique may operate across multiple scenes, beats, or concepts.

### Technique 1 — Progressive Disclosure

**Definition:** Introduce information gradually, allowing the learner to understand one concept or relationship before adding further complexity.

**Educational purpose & learning problem addressed:** Prevents cognitive overload and premature abstraction when learners encounter unfamiliar terminology, notation, or multi-step mechanisms.

**When appropriate & how to apply:**
- Begin with the simplest meaningful version of a concept and establish strict prerequisites before dependent concepts.
- Break complicated mechanisms into smaller stages; explain unfamiliar terminology before using it extensively (see [JIT_CONCEPT_CLARIFICATION.md](JIT_CONCEPT_CLARIFICATION.md)).
- Reveal complex diagrams progressively and introduce formulas only after their purpose is understood.
- **Cognitive-load management:** Group related ideas when they form one coherent mechanism, and separate ideas when the learner would struggle to process them together. Do **not** impose a rigid rule such as "one new concept per beat."

**Relationship with other techniques:** Feeds T3 (Anchor-and-Family) and T4 (Visual Mental Modelling).

**When not to force / Avoid:**
- Do not confuse prerequisite ordering with rigid sequencing; naturally inseparable concepts may be introduced together.
- Avoid presenting a complete formula without explaining its components, or moving forward merely because an outline requires it.

**Good application & evaluation:** Each new step builds cleanly on what was already established; evaluated by `P-02`/`P-03` (validator-enforced) and L6 rubric T1.

---

### Technique 2 — Problem-First Teaching

**Definition:** Introduce the problem or practical need that makes a concept necessary before explaining the concept itself.

**Educational purpose & learning problem addressed:** Prevents unmotivated textbook definitions by giving learners a concrete reason why a concept exists.

**When appropriate & how to apply:**
- **Opening hook:** Present a realistic problem, who is affected, what makes it difficult, and the limitations of an existing approach before introducing the concept as a solution.
- **Mid-lesson major concepts:** When introducing a major new concept, formula, or mechanism later in the lesson, establish its purpose or the limitation it resolves before formal explanation.

**Relationship with other techniques:** Anchors T9 (Whole-Picture Reconstruction), which returns to the opening problem at the end.

**When not to force / Avoid:**
- Do **not** invent artificial mini-stories for minor terminology, notation, or concepts that need no additional motivation.
- Avoid starting a lesson or major topic with an isolated definition without establishing why the learner needs it.

**Good application & evaluation:** The learner can state what goes wrong without the concept; evaluated by `P-01` for Scene 0 (validator-enforced) and L6 rubric T2 for mid-lesson introductions.

---

### Technique 3 — Anchor-and-Family Teaching

**Definition:** Establish one understandable anchor concept and progressively build related concepts as variations, extensions, or specialised cases.

**Educational purpose & learning problem addressed:** Prevents fragmented memorization of closely related concepts by anchoring them to a shared foundation.

**When appropriate & how to apply:**
1. Select one representative anchor concept and establish its fundamental properties.
2. Introduce related concepts individually, comparing similarities, differences, and relationships around the anchor.

**Example:** Start with a simple single-payment investment, then build toward 1-year spot rate → 2-year spot rate → zero-coupon yield curve.

**Relationship with other techniques:** Pairs with T1 (Progressive Disclosure) and T5 (Comparative Teaching).

**When not to force / Avoid:**
- Do **not** force Anchor-and-Family into a lesson that teaches a single independent concept with no natural family variants.
- Avoid presenting multiple related concepts as disconnected definitions when they share a common mechanism.

**Good application & evaluation:** Related concepts are explicitly framed as extensions of the anchor; evaluated by L6 rubric T3.

---

### Technique 4 — Visual Mental Modelling

**Definition:** Translate abstract concepts into visual representations that explain the actual mechanism, relationships, and behaviour of the subject.

**Educational purpose & learning problem addressed:** Makes invisible processes, cash flows, state transitions, and equation structures concrete.

**When appropriate & how to apply:**
- Use timelines, flow diagrams, state transitions, before-and-after comparisons, charts, or equation breakdowns when visuals materially improve comprehension.
- Visual explanations should evolve with the narration where progressive reveal helps. Preserve all existing visual and quiz rendering contracts (including `visual.show: []` on `interactive_quiz` beats; see [ASSESSMENT.md](ASSESSMENT.md)).

**Relationship with other techniques:** Supports T1 (Progressive Disclosure) and T5 (Comparative Teaching).

**When not to force / Avoid:**
- Do **not** require an animated visual for every concept or beat; a well-designed static diagram, equation, comparison, or clear narration is sometimes more effective.
- Avoid decorative animation, overloaded slides, or showing formulas without explaining their practical meaning.

**Good application & evaluation:** Visuals help the learner imagine a mechanism that would otherwise be abstract; evaluated by `C-08`, `C-16`, `A-06`, `P-10` (validator-enforced) and L6 rubric T4.

---

### Technique 5 — Comparative Teaching

**Definition:** Explain concepts by comparing related approaches, alternatives, conditions, and behaviours.

**Educational purpose & learning problem addressed:** Sharpens conceptual boundaries and diagnoses common misconceptions.

**When appropriate & how to apply:**
- Compare existing vs. new approaches, Method A vs. Method B, normal vs. exceptional conditions, or common misconception vs. professional reality. Keep assumptions consistent across comparisons.
- **Misconception diagnosis:** When an important misconception exists, explain: (1) why the misconception appears plausible, (2) which assumption is incorrect, (3) where the reasoning breaks, and (4) how to reach the correct interpretation. Adapt the depth to the actual misconception.

**Relationship with other techniques:** Reinforces T3 (Anchor-and-Family) and T8 (Self-Check).

**When not to force / Avoid:**
- Compare concepts **only after** the learner has enough understanding of each to distinguish them meaningfully.
- Avoid juxtaposing two definitions without explaining when, why, and how behaviour changes.

**Good application & evaluation:** The learner understands *why* a distinction matters in practice; evaluated by `P-04` (misconception split, validator-enforced) and L6 rubric T5.

---

### Technique 6 — Persistent Key-Takeaway Panel

**Definition:** Maintain a consistent visual area that reinforces the most important concepts throughout the lesson.

**Educational purpose & learning problem addressed:** Supports working memory during multi-step explanations so earlier insights remain accessible.

**When appropriate & how to apply:**
- Distinguish between **active conceptual takeaways** (3–5 core insights the learner tracks across the lesson) and the **scene footer `takeaways` array** in `08_episode.json` (schema-enforced at `max(3)` short items per scene rendered in `POINTS TO REMEMBER`; see [SCENE_STRUCTURE.md](SCENE_STRUCTURE.md) and [VISUAL_DESIGN.md](VISUAL_DESIGN.md)).
- Update scene takeaways as the conceptual focus shifts, keeping statements concise and self-contained.

**Relationship with other techniques:** Complements T7 (Numbered Conceptual Chunking) and T9 (Whole-Picture Reconstruction).

**When not to force / Avoid:**
- Do not introduce new visual fields or exceed existing character/layout limits (`R-04`).
- Avoid displaying paragraphs, restating scene titles, or treating the final summary as a substitute for ongoing reinforcement.

**Good application & evaluation:** Each scene's takeaways capture the mechanistic insight of that scene without clutter; evaluated by `R-04` (validator-enforced) and L6 rubric T6.

---

### Technique 7 — Numbered Conceptual Chunking

**Definition:** Organise complex information into meaningful, manageable conceptual units.

**Educational purpose & learning problem addressed:** Reduces cognitive load when a mechanism or topic has multiple distinct components or steps.

**When appropriate & how to apply:**
- Use numbering when a mechanism genuinely has multiple related components, pillars, or steps, giving each unit one central learning objective and connecting it back to the lesson.

**Relationship with other techniques:** Organizes T1 (Progressive Disclosure) and feeds T6 (Persistent Key-Takeaway Panel).

**When not to force / Avoid:**
- Do **not** number unrelated facts simply to satisfy a presentation rule.
- Avoid long, overloaded sections that mix unrelated learning objectives.

**Good application & evaluation:** Numbered chunks reflect real structure in the subject; evaluated by `P-08` (summary rules, validator-enforced) and L6 rubric T7.

---

### Technique 8 — Self-Check and Deliberate Pause

**Definition:** Interrupt passive information consumption and require the learner to retrieve, predict, explain, or apply what has been taught.

**Educational purpose & learning problem addressed:** Distinguishes genuine understanding from passive exposure. Exposure to a definition or worked example is **not** proof of understanding.

**When appropriate & how to apply:**
- **Understanding checkpoints:** Distinguish *introduction* (term defined), *explanation* (mechanism), *demonstration* (worked example), *guided practice* (prediction/partial step), and *independent application* (quiz).
- **Worked-example progression:** Support a natural progression where helpful—(1) fully worked example, (2) explanation of reasoning, (3) partially completed example, (4) guided reasoning/prediction, (5) independent application—without requiring all five steps for every topic.
- **Deliberate pauses:** Include inline prediction questions before reveals and a quiz with a minimum thinking pause of **at least 3000 ms** (`pauseAfterMs >= 3000`, validator-enforced `P-06`; see [ASSESSMENT.md](ASSESSMENT.md)). Reveal explanations should state why the right answer works and, where useful, why key distractors fail.

**Relationship with other techniques:** Validates T1–T5 before T9 (Whole-Picture Reconstruction).

**When not to force / Avoid:**
- Do not rely solely on definition recall, reveal answers without thinking time, or add spoiler markers (`P-09`).

**Good application & evaluation:** Learners must reason or predict before seeing the answer; evaluated by `P-04`, `P-06`, `P-07`, `P-09` (validator-enforced) and L6 rubric T8.

---

### Technique 9 — Whole-Picture Reconstruction

**Definition:** Reconnect all previously taught concepts into one coherent explanation or mechanism.

**Educational purpose & learning problem addressed:** Prevents learners from leaving with isolated facts instead of a connected mental model.

**When appropriate & how to apply:**
- At the end of a major topic or lesson (e.g., Scene 10–11), return to the opening problem (where one exists), reconstruct how the major concepts and mechanisms resolve it, and consolidate the core takeaways.

**Relationship with other techniques:** Closes the loop opened by T2 (Problem-First Teaching) and consolidates T6/T7.

**When not to force / Avoid:**
- Do **not** treat a roadmap or forward bridge alone as proof of conceptual reconstruction.
- Do **not** introduce unrelated new concepts merely to make the conclusion appear comprehensive.

**Good application & evaluation:** The conclusion explicitly reconnects the mechanisms to the opening problem using only taught concepts; evaluated by `P-04`, `P-08` (validator-enforced) and L6 rubric T9.

---

## 3. Three-Tier Instructional Architecture

OpenLectern separates instructional design into three coordinated tiers:

1. **Tier 1 — Lesson-Level Architecture (this document, 9 stages):** Describes the overall learner journey across a lesson. **These 9 stages do not represent 9 compulsory scenes**, do not require one scene per stage or equal narration length, and may overlap or span multiple scenes.
2. **Tier 2 — Concept-Level Progression ([LEARNING_PROGRESSION.md](LEARNING_PROGRESSION.md), 8 stages):** Governs how each core concept is taught (`intuition`, `why`, `what`, `how`, `workedExample`, `guided`, `independent`, `limitations` in `LessonPlan.coreConcepts[*].stages`, schema- and validator-enforced via `P-02`).
3. **Tier 3 — Scene-Level Implementation ([SCENE_STRUCTURE.md](SCENE_STRUCTURE.md), `src/pipeline/layout.ts`):** Enforces fixed scene counts per `PartKind` (`chapter_part`: 12 scenes; `orientation`: 7; `synthesis`: 5) and fixed anchor scenes (`s00`, `s09`, `s11`), while middle scenes (`s01`–`s08`) provide an adaptive instructional envelope.

> [!IMPORTANT]
> The 9-stage architecture is a **lesson-level teaching framework**. It is **not** permission to alter machine-enforced scene counts (`12` / `7` / `5`) or `LessonPlan` schema fields.

| Stage | Name | Purpose |
|---|---|---|
| 1 | Problem and Motivation | Why does this topic matter? Who is affected? What goes wrong without it? |
| 2 | Prerequisite Establishment | Identify and activate strict prerequisites; bridge gaps before dependent reasoning. |
| 3 | Anchor Concept | Select and thoroughly explain one representative concept (when a family exists) with basic intuition. |
| 4 | Progressive Concept Development | Expand the anchor into related concepts one relationship at a time. |
| 5 | Mechanism and Visual Explanation | Show how the concept operates using purposeful visuals and step-by-step examples. |
| 6 | Comparison and Application | Compare related approaches; diagnose misconceptions; demonstrate scenarios, limitations, exceptions. |
| 7 | Retrieval and Understanding Checks | Deliberate pauses (`>= 3000 ms` in quiz); prediction and application questions requiring independent reasoning. |
| 8 | Whole-Picture Reconstruction | Return to opening problem; reconstruct complete mechanism; connect taught concepts. |
| 9 | Summary and Forward Connection | Summarise essential takeaways from taught material; bridge to next topic. |

### Stage-Level Requirements

**Stage 1 — Problem and Motivation**
- What problem are we solving?
- Why does this problem matter?
- Where does it occur in practice?
- What will the learner understand by the end?

**Stage 2 — Prerequisite Establishment**
- Identify all prerequisite concepts.
- Build a dependency map.
- Identify missing foundations.
- Explain necessary prerequisites.
- Do not assume that previous exposure equals mastery.

**Stage 3 — Anchor Concept**
- Select a representative concept.
- Establish its basic intuition.
- Explain its fundamental mechanism.
- Use a simple, relatable example.

**Stage 4 — Progressive Concept Development**
- Expand the anchor into related concepts.
- Explain one relationship at a time.
- Increase complexity gradually.
- Reuse examples to maintain continuity.
- Explain why each subsequent concept is needed.

**Stage 5 — Mechanism and Visual Explanation**
- Show how the concept operates.
- Use evolving diagrams and numerical examples.
- Connect visual elements to narration.
- Explain internal relationships and cause-and-effect.

**Stage 6 — Comparison and Application**
- Compare related approaches.
- Demonstrate practical scenarios.
- Explain limitations and exceptions.
- Show how the concept behaves under different conditions.

**Stage 7 — Retrieval and Understanding Checks**
- Insert deliberate pauses.
- Ask conceptual and numerical questions.
- Require independent reasoning.
- Explain answers and misconceptions.

**Stage 8 — Whole-Picture Reconstruction**
- Return to the original problem.
- Reconstruct the complete mechanism.
- Connect all concepts.
- Present the final conceptual model.

**Stage 9 — Summary and Forward Connection**
- Summarise essential takeaways.
- Explain what has been established.
- Identify remaining questions.
- Introduce the next topic only when its conceptual dependency is clear.

---

## 4. Prerequisite and Concept Dependency Management

Before planning a lesson, distinguish **strict prerequisites** (Concept B cannot be understood or computed without Concept A) from **related concepts and optional associations** (`connectsTo` in `03_concept_register.json`). Do not assume every conceptual relationship is a strict prerequisite.

For every major concept, identify:
- Its strict prerequisite knowledge (from earlier parts via `dependencies.earlier` / `course_map.json` `prerequisites`, or earlier in the current part).
- Which concepts depend on it.
- Whether the prerequisite is already mastered or needs a brief recap.

**Example dependency chain:**

> Present Value → Discount Factor → Zero-Coupon Spot Rate → Zero Curve → Bootstrapping → Forward Rate → Forward Rate Agreements and Swaps

**Course-level continuity rules:**
- Teach strict prerequisites before depending on them.
- Do not assume a learner remembers a concept simply because it appeared in an earlier chapter (`familiarity: "introduced_earlier"`).
- Recall prerequisite concepts briefly when relevant to the current reasoning, while avoiding unnecessary repetition of entire earlier lessons.
- Never treat historical generated episodes as authoritative sources of new factual claims (see §6).

---

## 5. Content Accuracy and Knowledge Management

The instructional methodology does not replace subject-matter verification.

For each new lesson:
1. Identify authoritative subject-matter sources.
2. Extract relevant facts and concepts.
3. Verify definitions.
4. Verify mathematical formulas.
5. Independently validate numerical examples.
6. Check units, assumptions, and conventions.
7. Identify limitations and exceptions.
8. Distinguish simplified illustrations from real-world practice.
9. Flag ambiguous or unsupported claims.

> [!CAUTION]
> Never use an AI-generated explanation as an authoritative factual source merely because it exists in the project.

When errors are found:
- Correct them.
- Explain the correction where necessary.
- Update the lesson plan.
- Ensure the incorrect explanation is not propagated into later production stages.

Accuracy and instructional quality must be independently evaluated.

---

## 6. Subject-Independent Methodology and Historical Content Separation

The instructional methodology must remain independent of historical generated content.

The agent must distinguish:

**A. Instructional methodology** — the nine core teaching techniques and mandatory lesson architecture defined in this document.

**B. Subject-matter knowledge** — the actual technical or educational content being taught, obtained from appropriate authoritative sources.

**C. Historical project artefacts** — previously generated scripts, videos, slides, lesson plans, summaries, and production outputs.

> [!WARNING]
> Historical artefacts are not automatically authoritative.

**Mandatory rules:**
- Never automatically use historical generated videos as teaching templates.
- Never assume that an old lesson's structure is suitable for a new lesson.
- Never copy old explanations without verifying their accuracy.
- Never reuse old examples without checking their relevance.
- Never let historical production choices override the instructional standard.
- Never treat previous exposure as evidence of learner mastery.
- Never reproduce old mistakes for the sake of consistency.

Historical material may only be used when explicitly relevant to the current user request. If used, independently validate its accuracy and suitability.

**The methodology governs historical and future content equally. Historical content must never govern the methodology.**

---

## 7. Scene and Slide Design Requirements

Every scene must have a defined instructional purpose. The lesson planner must specify:

| Field | Description |
|---|---|
| Scene identifier | Unique ID (e.g., s03) |
| Learning objective | What the learner will understand after this scene |
| Central question | The core question this scene answers |
| Prerequisite concepts | What must be established before this scene |
| Main teaching technique | Which of the nine techniques is primary |
| Narration | The spoken content |
| Visual explanation | What is shown and how it evolves |
| Numerical or practical example | A concrete worked case |
| Key takeaway | The one sentence the learner retains |
| Interaction or self-check | How retrieval is triggered |
| Transition | How this scene leads to the next |

### Visual Requirements

- One primary idea per screen.
- Consistent visual language and colour coding.
- Progressive diagram construction.
- Clear labels and annotations.
- Visual consistency across connected scenes.
- No unnecessary decorative elements.
- No excessive information density.

### Narration Requirements

- Natural, conversational language.
- Clear explanations for unfamiliar terms.
- Explain the reason before the formula where possible.
- Explain every important variable in a formula.
- Demonstrate numerical calculations step by step.
- Use consistent terminology.
- Avoid unnecessary jargon.
- Make conceptual transitions explicit.

---

## 8. Instructional Quality Audit

Every lesson must be evaluated against all nine techniques before production approval.

### Scoring Rubric

Use this scoring system:
- **0** = Missing
- **1** = Partially implemented
- **2** = Properly implemented

| Technique | Score |
|---|---:|
| T1: Progressive Disclosure | /2 |
| T2: Problem-First Teaching | /2 |
| T3: Anchor-and-Family | /2 |
| T4: Visual Mental Modelling | /2 |
| T5: Comparative Teaching | /2 |
| T6: Persistent Key-Takeaway Panel | /2 |
| T7: Numbered Conceptual Chunking | /2 |
| T8: Self-Check and Deliberate Pause | /2 |
| T9: Whole-Picture Reconstruction | /2 |
| **Total** | **/18** |

### Quality Interpretation

| Score | Verdict |
|---|---|
| 16–18 | Strong instructional implementation |
| 13–15 | Acceptable, with targeted improvements |
| 10–12 | Significant weaknesses requiring revision |
| Below 10 | Rework before production |

> [!NOTE]
> A high score cannot compensate for a serious factual error, missing prerequisite, or broken conceptual explanation.

### Mandatory Rejection Conditions

Reject a lesson for revision if any of the following are true:

- The learner cannot understand why the topic matters.
- Major concepts are introduced without adequate foundations.
- Formulas are presented without explaining their meaning.
- Visuals fail to explain the underlying mechanism.
- The lesson contains disconnected conceptual blocks.
- There is no meaningful retrieval practice.
- The conclusion fails to reconnect the concepts.
- Important factual or numerical errors remain unresolved.

> [!IMPORTANT]
> The audit must cite actual scenes and examples as evidence. Do not award points merely because a technique is mentioned in the script.

---

## 9. How This Standard Integrates with the OpenLectern Pipeline

This table distinguishes **documented/human-review requirements** (evaluated by authors and L6 reviewers) from **schema- and validator-enforced** pipeline checks:

| Pipeline Stage | File | Methodology Focus & Enforcement Status |
|---|---|---|
| S3 — Fact extraction | `01_source_facts.json` | Accuracy, `dependencies.earlier`, `realWorldProblem` (Schema + `factsGate` validator-enforced) |
| S4 — Content audit | `02_content_audit.json` | Formula compilation, mathjs recomputation (Validator-enforced) |
| S5 — Concept register | `03_concept_register.json` | JIT term registration (Validator-enforced `registerGate`); anchor/dependency notes (Documented) |
| S6 — Lesson plan | `04_lesson_plan.json` | 8-stage concept mapping & scene count (Schema + `planGate`/`P-02` validator-enforced); 9-stage arc & T1–T9 (Documented / Prompt) |
| S7 — Teaching script | `05_teaching_script.json/.md` | Scene 0 hook (`P-01`), JIT (`P-03`), craft (`P-05`) (Validator-enforced); mid-lesson T2 & T9 callback (Documented / Prompt) |
| S8 — Visual brief / Storyboard | `06_visual_brief.json`, `07_storyboard.json` | Template diversity & topology fit (`P-10` validator-enforced); T4/T5 visual intent (Documented) |
| S9 — Episode fill | `08_episode.json` | Required elements (`P-04`), quiz (`P-06`, `P-09`), summary (`P-08`), grounding (`C-01`–`C-15`) (Validator-enforced) |
| S10 — Bilingual compile | `09_episode_compiled.json` | Audio freshness & cue timestamps (`A-01`–`A-06` validator-enforced) |
| S12 — QA / Review | `qa/report.json` | L1–L5 automated checks (Validator-enforced); L6 6-axis review (`Q-REVIEW` validator-enforced); T1–T9 /18 rubric (Documented / Human-review requirement) |

---

## 10. Final Non-Negotiable Principle

Every future educational video must be designed around the learner's understanding, not around the amount of information that can be delivered.

The instructional process must:
- Establish the need to learn.
- Build from understandable foundations.
- Introduce complexity gradually.
- Make abstract mechanisms visible.
- Explain relationships explicitly.
- Reinforce important concepts.
- Test independent reasoning.
- Reconstruct the complete picture.

The learner must not have to independently connect disconnected explanations, discover missing prerequisites, or guess why one concept leads to another. **The teaching methodology must perform that conceptual connection explicitly, progressively, and logically.**

This is a permanent project-wide instructional standard. Apply it to every new educational lesson by default, regardless of subject, chapter, difficulty, or production format.
