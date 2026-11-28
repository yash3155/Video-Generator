# OpenLectern Regression & Educational Validation Plan

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)

---

## 1. Automated Technical Regression Suite

Run after every Phase C and Phase D change:
```powershell
npm run check
```
This executes:
1. `eslint` — TypeScript & lint rules across `src/` and `tests/`.
2. `tsc --noEmit` — Strict type checking across all schemas, pipeline stages, and Remotion components.
3. `vitest run` — Full unit and integration test suite covering:
   - **Schemas (`tests/schemas/`):** All 10 artifact Zod schemas, including `QaReview` backward compatibility (legacy 6-axis payload vs. v3 payload with `instructionalRubric` + `mandatoryRejections`).
   - **Pedagogy (`tests/pedagogy/`):** `structure.test.ts` (`P-01`, `P-02`, `P-04`, `P-06`, `P-08`..`P-10`), `narration-metrics` (`P-05`, including `BUDGET_FACTOR.hi = 1.3`), and `concept-register` (`P-03`, `P-07`).
   - **Math (`tests/math/`):** LaTeX sanitizer, KaTeX strict compilation, six-way agreement (`C-10`..`C-14`).
   - **QA & Preflight (`tests/qa/`):** `bad-fixtures.test.ts` (100% `QA_CHECK_IDS` coverage) and `preflight.test.ts`.
   - **Remotion (`tests/remotion/`):** Template registry, theme tokens, guard checks.

---

## 2. Pipeline, Provider, TTS, Sync, Rendering & Packaging Verification

Execute on a representative bilingual (`en` & `hi`) part (e.g., `demo` or a `hull` chapter part) after Phase B–D:

1. **LLM Task Protocol & Providers:**
   - Verify `buildTask` generates `prompt.md`, `input.json`, `output.schema.json`, `task.json` with exit code `75` in agent-handoff mode.
   - Verify `node bin/openlectern.mjs task:validate <task_id>` passes Zod + content gates for `concept_register`, `lesson_plan`, `teaching_script`, `episode_fill`, and `review`.
2. **Pre-Compile Preflight:**
   - `node bin/openlectern.mjs run S4 --book <book> --chapter <ch> --part <pt>`
   - `node bin/openlectern.mjs part:preflight --book <book> --chapter <ch> --part <pt>` → must exit `0`.
3. **TTS, Audio & Visual Cue Sync (`S10` + `--stills`):**
   - `node bin/openlectern.mjs run S10 --book <book> --chapter <ch> --part <pt>` → verify Edge/Piper synthesis, `beatAudioHash` freshness (`A-02`), `-16 LUFS` loudness (`A-04`), and word-timestamp alignment (`A-06` = 0 unresolved `visualCues`).
   - `node bin/openlectern.mjs part:preflight --book <book> --chapter <ch> --part <pt> --compiled --stills` → verify 0 `R-04` text overflows and 0 `R-06` caption/panel collisions in Chromium stills.
4. **Rendering, L6 Review, Packaging & Indexing (`S11`–`S14`):**
   - `S11` → verify `H.264` `1920x1080` `30fps` `yuv420p` `AAC` (`R-01`) for both `en` and `hi`.
   - `S12` (with L6 review enabled) → verify `qa/report.json` has `release.releasable === true`, `Q-REVIEW: pass`, `instructionalRubric.total >= 13/18`, and `mandatoryRejections.length === 0`.
   - `S12 --no-review` (dev/preflight check) → verify `Q-REVIEW: skipped` is accurately reported without crashing.
   - `S13` & `S14` → verify `out/<book>/<ch>/` packaging, stale flat-file cleanup, and `out/<book>/index.html` generation.
   - `part:preflight --book <book> --chapter <ch> --part <pt> --release` → must exit `0`.

---

## 3. Educational Quality Validation

Compare a generated lesson before vs. after Phases A–D against five concrete learning criteria:
1. **Prerequisite Ordering:** Every dependent concept's `how`/`workedExample` appears after its prerequisite's `what`/`how`.
2. **Mid-Lesson Motivation:** Major concepts/formulas in `s01`–`s08` are preceded by a problem/limitation statement.
3. **Analogy & Misconception Depth:** Registered analogies appear in narration with limits noted where needed; `s09` `explanation` addresses why key distractors fail.
4. **Whole-Picture Reconstruction:** `s10` explicitly connects the lesson's mechanisms back to the Scene 0 `realWorldProblem`.
5. **Bilingual Clarity:** `en` and `hi` scripts both pass L6 `review` with `>= 13/18` and `>= 4/5` on all 6 production axes.
