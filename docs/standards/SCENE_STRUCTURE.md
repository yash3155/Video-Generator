# Scene Structure Standard

This standard defines **Tier 3 (Scene-Level Implementation)** within the three-tier framework governed by [INSTRUCTIONAL_METHODOLOGY.md](INSTRUCTIONAL_METHODOLOGY.md).

## Machine-Enforced Scene Contracts (`src/pipeline/layout.ts`)

Scene counts and anchor scenes are **schema- and validator-enforced** per `PartKind` (`planGate`, `storyboardGate`, `P-01`, `P-02`, `P-06`, `P-08`):
- `chapter_part`: **12 scenes** (`s00`–`s11`), with fixed templates at `0` (`chat_story`, 4 beats), `9` (`interactive_quiz`, 3 beats), and `11` (`summary_thread`, 6 beats).
- `orientation`: **7 scenes** (`s00`–`s06`), fixed templates at `0, 2, 3, 4, 5, 6` (see [ORIENTATION_AND_SYNTHESIS.md](ORIENTATION_AND_SYNTHESIS.md)).
- `synthesis`: **5 scenes** (`s00`–`s04`), fixed templates at `1, 3, 4`.

The 9-stage lesson architecture and 8-stage concept progression operate **within** these fixed scene counts—they do not permit changing scene counts or requiring eight scenes per concept.

| Scene | Template (`layout.ts`) | Beats | Purpose |
| --- | --- | --- | --- |
| 0 | `chat_story` (fixed) | 4 (fixed) | Problem-first hook (`P-01`: b1 `novice` question, b2 `mentor` concrete stakes/roles, b3 trap/breakdown, b4 invention/resolution) + `whereWeAre` roadmap (`P-04`). |
| 1 | chosen per topic (`tug_of_war`, etc.) | 1 to 3 | Opposing forces, stakes, or prerequisite setup bridging from Scene 0. |
| 2 | chosen per topic (`progressive_cards`, etc.) | 1 to 4 | Anchor concept or structural overview of the part's core mechanism. |
| 3 to 8 | chosen per concept | 1 to 3 each | **Adaptive instructional envelope:** definitions, mechanisms, formulas, charts, causal chains, worked examples, misconception split, guided prediction, limitations. |
| 9 | `interactive_quiz` (fixed) | 3 (fixed) | Independent application (`P-06`, `P-07`, `P-09`): b1 scenario (>= 18 words) + 4 options, b2 thinking pause (`pauseAfterMs >= 3000`), b3 reveal + explanation. Uses `visual.phase` with `visual.show: []` (`A-06`). |
| 10 | chosen (`chat_story`, `technical_panel`, `roadmap`, etc.) | 2 to 3 | Whole-picture reconstruction tied back to Scene 0 problem + `whereWeAre` / `roadmap` with explicit forward bridge to `nextPart` (`P-04`). |
| 11 | `summary_thread` (fixed) | 6 (fixed) | Exactly 8 rules recapping only concepts taught in scenes `<= quizIdx` (`P-08`). Ranges `[0,0]`, `[1,2]`, `[3,4]`, `[5,6]`, `[7,8]`, `[1,8]` compact overview. |

## Adapting Scenes `s01`–`s08` Without Padding or Compression

Do **not** require a specific teaching technique in a scene merely because of its index. Use the middle scenes (`s01`–`s08`) adaptively:
- **Simple topics (prevent padding):** Avoid artificial filler or repetitive restatements. Use examples or comparisons only where they add clarity, keeping beats concise (`25–75` words) and grounded in `01_source_facts.json`.
- **Complex topics (prevent compression):** Break multi-step mechanisms across adjacent scenes (using `pedagogicalContinuation: true` if continuing a template), establish strict prerequisites before formulas, and split overly dense chapters into `p1`/`p2` in `course_map.json` (`S2`).

### Illustrative Three-Tier Mapping (Guidance Only — Not a Rigid Scene Rule)

| Tier 1 (Lesson Stage) | Tier 2 (Concept Stage) | Illustrative `chapter_part` Scenes |
|---|---|---|
| 1. Problem & Motivation | `intuition`, `why` | `s00`–`s01` |
| 2. Prerequisite Establishment | `why` / recap | `s01`–`s02` (or opening beat of concept scene) |
| 3–4. Anchor & Progressive Development | `what` → `how` | `s02`–`s05` |
| 5–6. Mechanism, Comparison & Guided Practice | `how` → `workedExample` → `guided` → `limitations` | `s03`–`s08` |
| 7. Retrieval & Checks | `predictionQuestions` + `independent` | Inline prediction (`s03`–`s08`) + `s09` |
| 8–9. Reconstruction, Summary & Bridge | `limitations` + consolidation | `s10`–`s11` |

## Diversity engine

- No identical template in adjacent scenes unless the second scene sets `pedagogicalContinuation: true`.
- No template is used for more than 30% of the scenes.
- At least five distinct templates per part.
- Template choice follows concept topology: a process goes to `causal_chain` or `diagram_flow`; a comparison to `split_comparison` or `table_compare`; a quantity over time to `data_chart`; a formula to `formula_breakdown` or `worked_example`.

Check `P-10` enforces these rules and S8 records the justification of every template choice in `07_storyboard.json`.

## Beats

- A beat is one narration unit of 25 to 75 words (1.3x for Hindi) with one visual state (`P-05`).
- Each beat has stable id `sNNbM` (scene number, beat number), a speaker, narration per language, `visual` state (which elements are shown, which is focused, ranges for summaries, quiz phase) and `visualCues` anchored to spoken words.
- Pauses: 260 ms between normal beats, 450 ms at scene transitions, and **at least 3000 ms** for the quiz thinking beat (`P-06`; 3200 ms recommended).

## Layout per scene

Header `COURSE · CHAPTER · PART` with segmented progress pills, scene title, main teaching panel, persistent `POINTS TO REMEMBER` footer (`takeaways` array, schema-enforced max 3 items per scene; keep `<= 78` chars each to avoid `R-04` overflow), and captions centered above the footer.
