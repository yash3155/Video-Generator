# OpenLectern Video Pipeline Protection Specification

**Date:** 2026-11-28  
**Scope:** Mapping of immutable pipeline contracts, critical dependencies, regression risks, and safe isolation zones for instructional improvements  
**Status:** Audit-only. No existing files were modified.

---

## 1. Pipeline Contracts That Must Remain Stable

Any future instructional upgrade must preserve the following machine-enforced contracts across S0–S14:

### Stage Sequence & Identifiers (`src/pipeline/stages.ts`)
- Stage IDs `S0` through `S14` are fixed and used in CLI commands, repair loops (`QaCheckMeta.repairStage` in `src/qa/registry.ts`), and cache fingerprints.
- Artifact filenames defined in `A` (`src/pipeline/artifacts.ts` L8–19) must not be renamed or removed:
  - `01_source_facts.json` (`A.facts`)
  - `02_content_audit.json` (`A.audit`)
  - `03_concept_register.json` (`A.register`)
  - `04_lesson_plan.json` (`A.plan`)
  - `05_teaching_script.json` / `.md` (`A.scriptJson`, `A.scriptMd`)
  - `06_visual_brief.json` (`A.brief`)
  - `07_storyboard.json` (`A.storyboard`)
  - `08_episode.json` (`A.episode`)
  - `09_episode_compiled.json` (`A.compiled`)

### Zod Schemas & JSON Schemas (`src/schemas/*.ts`, `schemas/json/`)
- All 10 artifact schemas (`book.ts`, `course.ts`, `facts.ts`, `audit.ts`, `register.ts`, `plan.ts`, `script.ts`, `storyboard.ts`, `episode.ts`, `compiled.ts`, `qa.ts`) are validated at stage boundaries and in `tests/schemas/`.
- All 17 Remotion scene templates (`src/schemas/episode.ts` L67–85; `src/remotion/templates/schemas.ts`) are discriminated unions on `template`. Adding or altering required fields on any template breaks existing fixtures and Remotion rendering.

### LLM Task & Agent-as-LLM Protocol (`src/llm/kinds.ts`, `src/llm/task.ts`, `src/llm/runner.ts`)
- Registered `TASK_SCHEMAS` keys (`src/llm/kinds.ts` L20–31): `ping`, `research_extract`, `course_map`, `source_facts`, `concept_register`, `lesson_plan`, `teaching_script`, `storyboard`, `episode_fill`, `review`.
- Task folder structure (`writeTaskFolder` in `src/llm/task.ts` L100–110): `prompt.md`, `input.json`, `output.schema.json`, `task.json`, plus agent-written `output.json` and optional `feedback.md`.
- Task hash formula (`buildTask` in `src/llm/task.ts` L53): `hashOf({ kind, templateVersion, input })` — excludes provider, model, timestamp, and filesystem paths.
- Exit code **75** (`AWAITING_AGENT`) for Agent-as-LLM handoff must remain intact.

### Scene, Beat, and Layout Contracts (`src/pipeline/layout.ts`, `src/schemas/episode.ts`)
- Scene ID regex: `/^s\d{2}$/` (`src/schemas/episode.ts` L58).
- Beat ID regex: `BeatId` (`sNNbM`).
- `kindLayout()` (`src/pipeline/layout.ts` L19–59):
  - `chapter_part`: `sceneCount = 12`, `hook = 0`, `quiz = 9`, `summary = 11`, `fixedTemplates = { 0: "chat_story", 9: "interactive_quiz", 11: "summary_thread" }`, `beatCounts = { 0: 4, 9: 3, 11: 6 }`.
  - `orientation`: `sceneCount = 7`, `hook = 0`, `quiz = 5`, `summary = 6`.
  - `synthesis`: `sceneCount = 5`, `hook = 0`, `quiz = 3`, `summary = 4`.

---

## 2. Critical Downstream Dependencies

1. **TTS Synthesis & Fallback (`S10`):**
   - Primary Edge TTS → Piper fallback chain (`FallbackTts` in `src/tts/`).
   - Audio cache key `beatAudioHash(spoken, voice, rate, ttsId)` (`src/pipeline/stages.ts` L820) depends on exact `spokenText` output; `A-02` (`src/qa/registry.ts` L47) fails if audio hash is stale relative to `08_episode.json`.
2. **Visual Cue Synchronization (`A-06`):**
   - `visualCues[].anchor[lang]` (`src/schemas/episode.ts` L26–29) must match a spoken word in that beat's narration so `S10` resolves a word timestamp (`A-06` BLOCKER in `src/qa/registry.ts` L51).
   - `interactive_quiz` beats must keep `visual.show: []` (enforced by `cueChecks` / `part:preflight`).
3. **Render & Layout Verification (`S11` / `L5`):**
   - Remotion renders `1920x1080` (draft `960x540`) at `30 fps`, `yuv420p`, `H.264` + `AAC` (`R-01`), plus per-beat stills used for `R-04` (text overflow) and `R-06` (caption/panel overlap).
4. **Release Gating (`S12` → `S13`):**
   - `QaReport.release.releasable` (`src/qa/report.ts` L55) is `true` iff `summary.BLOCKER === 0 && summary.HIGH === 0`.
   - `Q-MOCK` (`src/qa/report.ts` L28–31) blocks release if `llmMock` or `ttsMock` is true.
   - `Q-DRAFT` (`src/qa/report.ts` L32–35) blocks release if `--draft` or `--scenes` was used.

---

## 3. Components That Must Not Be Disturbed

- **`src/schemas/*.ts` & `schemas/json/`** — Do not alter existing required fields or break backward compatibility with `tests/fixtures/good/` and `tests/schemas/`.
- **`src/qa/registry.ts`** — `QA_CHECKS` IDs (`S-01..S-05`, `P-01..P-10`, `C-01..C-15`, `A-01..A-07`, `R-01..R-08`, `Q-*`) are coupled to `tests/qa/bad-fixtures.test.ts`, which asserts fixture coverage across `QA_CHECK_IDS`.
- **`src/pipeline/layout.ts`** — Scene counts, fixed templates, and fixed beat counts are assumed by `planGate`, `scriptGate`, `storyboardGate`, `checkHook`, `checkQuiz`, and `checkSummary`.
- **`src/pipeline/artifacts.ts`** — Artifact filenames (`A`) and `standardsText()` loader.
- **`src/llm/task.ts` & `src/llm/kinds.ts`** — Task folder format, `<!-- openlectern-template: <kind> v<N> -->` header parsing, and `{{var}}` strict substitution.

---

## 4. Potential Regression Risks

| Change | Regression Risk | Impact |
|---|---|---|
| Modifying `standardsText()` arguments in `src/pipeline/stages.ts` | Changes `vars` or `input` passed to `buildTask` | May alter prompt length/token budget or invalidate cached LLM tasks if included in `input` |
| Changing `QaReview` schema (`src/schemas/qa.ts`) | Breaks `TASK_SCHEMAS.review`, `schemas/json/`, and any cached `review` outputs | Requires regenerating JSON schemas and updating `tests/schemas/` |
| Changing `LessonPlan` schema (`src/schemas/plan.ts`) | Breaks `planGate`, `checkProgression` (`P-02`), and `tests/fixtures/good/` | High blast radius across S6, S7, S9, and QA |
| Adding new QA check IDs to `src/qa/registry.ts` | Fails `tests/qa/bad-fixtures.test.ts` unless corresponding bad fixtures are added | Blocks `npm run check` (`vitest run`) |
| Altering `EpisodeBeat` or `Scene` templates (`src/schemas/episode.ts`) | Breaks `mergeEpisode`, `S10` timeline compilation, and Remotion rendering | Video render failure or `R-04`/`R-06` layout regressions |
| Tightening `P-05` word/sentence limits for Hindi (`src/pedagogy/narration-metrics.ts`) | False-positive `HIGH` findings on valid Hindi narration | Blocks Hindi releases in `S12` |

---

## 5. Isolation Zone: Prompt/Standards-Only vs. Code Changes

### Safe to Improve via Standards & Prompts Alone (Zero Video-Pipeline Risk)
These changes require **no** schema, gate, compiler, TTS, or Remotion modifications (note: bumping `vN` in a `prompts/tasks/*.md` header intentionally invalidates the task hash for future runs):
1. Clarifying how the 9-stage methodology maps onto the fixed 12-scene `chapter_part` layout (scenes 0–11) so `INSTRUCTIONAL_METHODOLOGY.md` and `SCENE_STRUCTURE.md` do not contradict each other.
2. Adding explicit mid-lesson problem-first instructions (T2) for scenes 3–8 in `prompts/tasks/teaching_script.md`.
3. Adding conceptual reconnection instructions (T9) for Scene 10 (tying back to Scene 0's problem) in `prompts/tasks/teaching_script.md`.
4. Strengthening `prompts/tasks/episode_fill.md` to ensure `interactive_quiz.explanation` explains why distractors are wrong (T8) and uses registered analogies from `03_concept_register.json`.
5. Refining `docs/EPISODE_GENERATION_PROCESS.md` to clarify when `--no-review` is allowed (draft/preflight) vs. when L6 review should run.

### Requires Code Changes (Carries Regression Risk — Must Be Explicitly Scoped & Tested)
1. Injecting `INSTRUCTIONAL_METHODOLOGY` via `standardsText()` in `src/pipeline/stages.ts` (S6/S7/S9/S12).
2. Extending `QaReview` (`src/schemas/qa.ts`), `reviewGate` (`src/pipeline/gates.ts`), and `releaseChecks` (`src/qa/report.ts`) to store and enforce the /18 rubric and mandatory rejection flags.
3. Adding automated gates for concept dependency ordering (`connectsTo` in `register.ts` / `planGate`) or mid-lesson `isDefinitionFirst` checks in `src/pedagogy/structure-rules.ts`.
4. Adding any new `QA_CHECKS` entries (requires matching fixtures in `tests/fixtures/bad/` and passing `npm run check`).
