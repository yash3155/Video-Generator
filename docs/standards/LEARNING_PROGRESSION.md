# Learning Progression Standard

> [!IMPORTANT]
> This standard defines **Tier 2 (Concept-Level Progression)** within the three-tier framework governed by **[Instructional Methodology Standard](INSTRUCTIONAL_METHODOLOGY.md)**. `INSTRUCTIONAL_METHODOLOGY.md` defines the 9-stage **lesson-level** arc (Tier 1); this document governs how each individual **core concept** progresses inside `LessonPlan.coreConcepts[*].stages` (S6, `04_lesson_plan.json`, schema- and validator-enforced by `P-02`).

## Scope & Multi-Concept Flexibility

- A lesson can contain **multiple core concepts** (`coreConcepts` array in `04_lesson_plan.json`), and each core concept maps its own eight-stage progression (`intuition` → `limitations`).
- **Different concepts require different depth:** A central anchor concept may span several scenes across `what`, `how`, and `workedExample`, whereas a supporting concept may compress `intuition` and `why` into a single beat.
- **Stages may overlap:** Multiple stages of a concept (e.g., `intuition` and `why`, or `how` and `workedExample`) may share a scene, provided teaching order (`intuition` → `independent`) is preserved (`P-02`).
- **Minor terms:** Supporting terms and notation that are not core concepts do **not** require a full eight-stage treatment; define them just-in-time per [JIT_CONCEPT_CLARIFICATION.md](JIT_CONCEPT_CLARIFICATION.md) (`P-03`).
- **Do not create eight scenes per concept:** The eight stages are conceptual phases mapped onto the fixed scene layout ([SCENE_STRUCTURE.md](SCENE_STRUCTURE.md)), not eight separate scenes.

## The eight stages (`LessonPlan.coreConcepts[*].stages`)

1. **Intuition (`intuition`).** An everyday analogy or concrete picture the learner already understands (registered in `03_concept_register.json` when appropriate; never reuse analogies across parts).
2. **Why it exists (`why`).** The real dilemma or limitation that made the idea necessary: who was stuck, what went wrong, what was at stake.
3. **What it means (`what`).** The plain definition first, then the notation. Symbols are introduced only after the idea is clear.
4. **How it works (`how`).** The mechanism step by step, explaining cause, mechanism, effect, and why it matters.
5. **Worked example (`workedExample`).** Real numbers from the source (or badged hypotheticals), with every intermediate step shown and spoken.
6. **Guided application (`guided`).** A situation where the learner predicts or reasons through intermediate steps before the answer is revealed (must precede `independent`, validator-enforced `P-04`).
7. **Independent application (`independent`).** The quiz scene (`s09` in `chapter_part`, validator-enforced by `planGate` and `P-02`) with a thinking pause of at least 3000 ms (`P-06`).
8. **Limitations and boundaries (`limitations`).** Where the idea stops working, the assumptions behind it, and the mistakes or traps to avoid.

## Required per part

- At least one inline **prediction question** before a reveal ("Before I show you the third year, guess: will the gap grow or shrink?").
- At least one explicit **causal chain** card: `Condition -> Action -> Mechanism -> Result -> Consequence`.
- A **"Where we are"** course-positioning roadmap in Scene 0 and Scene 10.
- A **COMMON NOVICE TRAP** versus **PROFESSIONAL REALITY** split in Scene 6 or Scene 10.
- Learning outcomes (two to six) stated as observable abilities ("compute the balance after t years with annual compounding").

## Sequencing rules

- Never use a term before it is explained (see the Just-in-Time Concept Clarification standard).
- Concrete before abstract: a scene with a definition must be preceded by a scene that shows the problem.
- Guided application must come before the quiz (P-04).
- The quiz tests only terms registered as introduced in this part or earlier parts (P-07).

## How it is enforced

- P-02: every core concept in the lesson plan has all eight stages mapped to valid scene indexes.
- P-04: causal chain, prediction question, guided application before the quiz, misconception versus reality, and roadmaps in scenes 0 and 10 are all present in the episode.
- Findings carry a repair hint that names the missing stage, and the repair loop re-prompts only the affected scenes.
