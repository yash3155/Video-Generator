# Standards Consistency Report

**Date:** 2026-11-28  
**Phase:** Part 3 — Phase A (Standards Reconciliation)

---

## Consistency Verification Checklist

1. **Nine-Stage vs. Eight-Stage Reconciliation:**
   - **Verified:** `INSTRUCTIONAL_METHODOLOGY.md` (§3) owns Tier 1 (9-stage lesson-level arc); `LEARNING_PROGRESSION.md` owns Tier 2 (8-stage `LessonPlan.coreConcepts[*].stages`); `SCENE_STRUCTURE.md` owns Tier 3 (illustrative mapping onto 12/7/5 scenes). No standard claims 9 scenes or 8 scenes per concept.
2. **Fixed-Scene Compatibility:**
   - **Verified:** `SCENE_STRUCTURE.md` matches `src/pipeline/layout.ts` (`chapter_part`: 12 scenes, fixed `0: chat_story` 4 beats, `9: interactive_quiz` 3 beats, `11: summary_thread` 6 beats; `orientation`: 7; `synthesis`: 5).
3. **Quiz & Visual Compatibility:**
   - **Verified:** `ASSESSMENT.md`, `SCENE_STRUCTURE.md`, and `INSTRUCTIONAL_METHODOLOGY.md` (T4, T8) all state `pauseAfterMs >= 3000` (`P-06`) and `visual.show: []` with `visual.phase` controlling option visibility (`A-06`).
4. **Narration & Bilingual Consistency:**
   - **Verified:** `NARRATION_CRAFT.md` and `SCENE_STRUCTURE.md` both reflect `25–75` words/beat (`1.3x` for Hindi via `BUDGET_FACTOR.hi`), `8–22` avg / `35` max words/sentence (`P-05`), and `s00b1` `speaker: "novice"` (`P-01`) followed by single-instructor narration.
5. **Source-Grounding Consistency:**
   - **Verified:** `SOURCE_GROUNDING.md` and `NARRATION_CRAFT.md` align on `isHypothetical: true` / `visual.hypothetical: true` (`src/qa/content.ts`) for illustrative numbers, and clearly separate analogies from factual source claims.
6. **Enforcement Terminology:**
   - **Verified:** `INSTRUCTIONAL_METHODOLOGY.md` (§9) explicitly distinguishes **Documented / Human-review** requirements from **Schema-** and **Validator-enforced** checks.

## Remaining Contradictions Outside Part 3 Scope
- `prompts/tasks/teaching_script.md` (`v2`) still instructs `"narrator"`/`"mentor"` only (contradicting `P-01` `s00b1` `novice` speaker) — **scheduled for Phase B**.
- `prompts/tasks/review.md` (`v2`) still requests Part B/Part C fields absent from `src/schemas/qa.ts` (`QaReview`) — **scheduled for Phase C**.
- `docs/EPISODE_GENERATION_PROCESS.md` and `docs/QA.md` still reference `--no-review` in Gate 4 / 6-axis L6 — **scheduled for Phase B/C**.
