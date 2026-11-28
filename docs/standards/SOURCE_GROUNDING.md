# Source Grounding Standard

Every claim, number and formula a learner sees or hears must be traceable to the book. This standard explains how OpenLectern keeps lessons faithful, and which checks enforce it.

## The fact ledger is the only source

- Stage S3 turns the research file (`research/notebook_context.md`) into `01_source_facts.json`. It is the only allowed source of claims, numbers and formulas for the part.
- Each fact has an `id` (`F01`, `F02`, ...), a `category` (definition, claim, rule, formula, numerical_example, case_study, historical_event, assumption, limitation, misconception), a `statement`, and a `citation` (chapter, section, page).
- Formula facts carry a typed `formula` object: `latex` (no `$` delimiters), an optional mathjs `expression` with the symbol it `solvesFor`, and `variables[]` with `symbol`, `meaning` and `unit` for every variable.
- Numerical examples carry `numbers`: `inputs`, intermediate `steps`, a `result`, and the declared `rounding`. The content audit (S4) recomputes every step with mathjs and fails on disagreement.
- A part needs at least 10 cited facts. Fewer means the research is too thin: go back to S1 rather than padding.

## Every beat cites facts

- Every beat in `08_episode.json` lists `sourceFactIds`, and every id must resolve to a fact of this part (check L1 schema, C-01). Pure transition beats are the only exception and must set `transition: true`.
- Fact coverage (C-02): at least 85% of the part's facts are taught somewhere, and every formula and worked-example fact is taught.

## Five Categories of Claims & Examples

Distinguish clearly between five types of content:
1. **Source-derived factual claims:** Definitions, rules, historical events, assumptions, and limitations cited in `01_source_facts.json` (`C-01`, `C-02`).
2. **Mathematical results derived from source-supported inputs:** Formula outputs and intermediate steps recomputed and verified by `mathjs` during `S4` (`factsGate`) and `C-13`.
3. **Hypothetical numerical examples:** Illustrative numbers not in the source. As implemented in `src/qa/content.ts` (`sceneIsHypothetical`), a scene is treated as hypothetical when template data sets `isHypothetical: true` (supported on `worked_example` and `data_chart` schemas in `src/remotion/templates/schemas.ts`, including inside `composite_layout` panels) or when any beat sets `visual.hypothetical: true` (`src/schemas/episode.ts`). Hypothetical scenes must display `HYPOTHETICAL EXAMPLE` or `ILLUSTRATIVE MODEL` (`C-03`, `C-04`). Never present invented numerical examples as real-world historical facts.
4. **Pedagogical analogies:** Everyday comparisons used to build intuition. Analogies are **not** factual source claims; if an analogy uses illustrative numbers not in `01_source_facts.json`, badge the scene/beat as hypothetical per above.
5. **Authorised external contextual information:** Only permitted when explicitly supplied in the authorised research input (`research/notebook_context.md`); never invent external facts from memory.

## Numbers on screen & narration (`C-03`, `C-04`)

- Every number on screen or in narration must appear in `01_source_facts.json`, be derived by a recorded computation (worked-example steps, chart generators), or belong to a properly badged hypothetical scene (`isHypothetical: true` or `visual.hypothetical: true`).

## What "faithful" means

- Paraphrase; quote at most two short passages (under 25 words) where the wording matters, and always cite them.
- Never add facts from general knowledge, even true ones. If the book is silent, the research file says `NOT IN SOURCE` and the lesson stays silent too.
- Never change a number to make an example rounder. Keep the author's rounding and units.
- Historical cases keep who, when, where and the numbers exactly as the source gives them.

## Bespoke, not inherited

Visual and narration text is generated from this part's facts. Templates hold structure only. The bespoke-content checks (C-05 to C-09) fail any part whose on-screen strings or narration were copied from another part or from a denylist of known boilerplate, unless this part's own fact ledger contains them.
