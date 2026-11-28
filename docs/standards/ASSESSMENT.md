# Assessment Standard

Each chapter part ends its teaching with an interactive quiz (Scene 9, `interactive_quiz`). The quiz is the "independent application" stage of the learning progression: it must test genuine understanding rather than passive recall, and it must be fair.

## Structure & Rendering Contract (`P-06`, `A-06`)

- **Three fixed beats (validator-enforced `P-06`):**
  - **b1 (`visual.phase: "question"`):** A scenario of at least 18 words that describes a concrete situation, followed by the question. Four options A to D appear in a 2x2 grid.
  - **b2 (`visual.phase: "thinking"`):** Minimum thinking pause of **at least 3000 ms** (`pauseAfterMs >= 3000`, validator-enforced `P-06`; 3200 ms recommended), spinner visible, all four options visible. The narration invites the learner to commit to an answer ("Pause and pick one before I reveal it").
  - **b3 (`visual.phase: "reveal"`):** The correct option turns green with a check badge; the other options fade to 45% opacity; an explanation banner appears.
- **Visual array contract (`visual.show: []`):** Quiz option visibility is controlled by `visual.phase` (`question`, `thinking`, `reveal`), **not** by adding sequential element IDs to `visual.show`. Keep `visual.show: []` on all three quiz beats (`A-06` BLOCKER otherwise).
- Exactly four distinct options; `correctIndex` is `0` to `3`.

## Cognitive Depth & Question Design (Documented / Human-Review)

Distinguish **recall** (quoting a definition or formula) from **conceptual understanding** (applying a mechanism, predicting directional change, or diagnosing an error):
- **Prediction checkpoints (mid-lesson, `P-04`):** Useful before a worked-example reveal or mechanism step so the learner commits to an expectation before seeing the outcome.
- **Application questions (Scene 9):** Construct a novel scenario (using source-grounded or distinct grounded numbers) where the learner must apply the mechanism, compute a result, or identify which assumption fails.

## Option Quality & Misconception-Based Distractors

- Options must be plausible and distinct; no jokes or near-duplicates.
- Design wrong options to reflect **specific misconceptions** (e.g., forgetting compounding frequency, confusing rate direction, or omitting an adjustment term), with computed numbers grounded in `01_source_facts.json` (or badged hypotheticals).
- Keep options similar in length and grammar so the answer cannot be guessed from surface form.

## Reveal Explanation

- The reveal explanation must state **why the correct answer is right** (recomputing key numbers when applicable and citing the relevant facts).
- Where useful, explain **why important distractors are incorrect** (identifying the broken assumption or misconception). Do not force every distractor explanation to follow an identical format or length.

## No spoilers (check P-09)

The answer is identified only by `correctIndex`. Options never contain spoiler markers, in any language. The check uses this pattern on every option string:

```
/\((?:correct|answer|true|right|उचित|सही|उत्तर)\)/i
```

## Fairness (check P-07)

The quiz may test only terms registered as introduced in this part or earlier parts. A quiz that relies on a term from a later chapter, or a term never explained, is a HIGH finding.

## Orientation and Synthesis

Orientation and Synthesis videos also contain a quiz with the same three-beat structure; their questions test the course-level ideas taught in that video.
