# OpenLectern QA Review Contract Specification

**Date:** 2026-11-28  
**Phase:** Part 2 — Architecture & Change Specification (Read-Only Planning; No Files Modified)  
**Addresses:** G-002, G-005, G-006, G-008, G-009, G-010, G-012

---

## 1. Design Principles

1. **Preserve existing production axes:** Keep `ReviewAxis` (`accuracy`, `clarity`, `vividness`, `sync`, `visual_quality`, `freshness`, scored 1–5) intact in `src/schemas/qa.ts`. Production quality and instructional methodology are complementary, not interchangeable.
2. **Backward-compatible schema extension:** Add instructional rubric fields as `.optional()` on `QaReview` first (or defaulted) so existing `tests/schemas/` and historical cached reviews do not break, while `reviewGate` requires them for new v3 `review` outputs.
3. **Use existing `Q-REVIEW` check ID:** Emit rubric and mandatory-rejection findings under `id: "Q-REVIEW"` (`src/qa/registry.ts` L64) to avoid breaking `tests/qa/bad-fixtures.test.ts`.

---

## 2. Proposed `QaReview` Contract (`src/schemas/qa.ts`)

Keep `lang`, `scores` (6 axes), `findings`, and `summary`, and add:

```ts
export const TechniqueId = z.enum(["T1", "T2", "T3", "T4", "T5", "T6", "T7", "T8", "T9"]);

export const TechniqueScore = z.object({
  technique: TechniqueId,
  score: z.number().int().min(0).max(2), // 0 = Missing, 1 = Partial, 2 = Proper
  evidence: z.array(z.string().min(1)).default([]), // beat/scene IDs e.g. ["s00b1", "s04b2"]
  issues: z.string().optional(),
});

export const MandatoryRejection = z.object({
  condition: z.number().int().min(1).max(8), // Part C condition 1..8
  location: z.string().min(1), // sceneId or beatId
  reason: z.string().min(1),
});

// Added to QaReview:
// instructionalRubric: z.object({
//   techniques: z.array(TechniqueScore).length(9),
//   total: z.number().int().min(0).max(18),
// }).optional(),
// mandatoryRejections: z.array(MandatoryRejection).default([]),
```

### Validation Rules in `reviewGate` (`src/pipeline/gates.ts`)
- Preserve `r.lang === input.lang`.
- When `instructionalRubric` is present:
  - Verify all 9 techniques `T1`–`T9` appear exactly once.
  - Verify `total === sum(techniques.map(t => t.score))`.
  - Verify any technique with `score > 0` cites at least one `evidence` beat/scene ID.

### Release-Gate Behaviour in `releaseChecks()` (`src/qa/report.ts`)
When `flags.reviews` is present (for each language `r`):
1. **Existing 6-axis check:** Any axis `< 4` → `Q-REVIEW` `HIGH` (unchanged).
2. **Rubric threshold check:**
   - `total < 10` → `Q-REVIEW` `BLOCKER`
   - `10 <= total <= 12` → `Q-REVIEW` `HIGH`
   - `13 <= total <= 15` → `Q-REVIEW` `MEDIUM` (advisory, does not block release)
   - `16 <= total <= 18` → Pass
3. **Mandatory rejection check:**
   - Each entry in `r.mandatoryRejections` → `Q-REVIEW` `BLOCKER` citing `location` and `reason`.

---

## 3. Semantic Responsibilities Delegated to L6 Review

Rather than writing brittle regex heuristics in `src/pedagogy/structure-rules.ts`, L6 `review` (enforced by `prompts/tasks/review.md`) evaluates:
- **G-006 (Mid-lesson T2):** Whether new major concepts/formulas in `s01`–`s08` are motivated before formal definition/equation display.
- **G-008 (Quiz cognitive depth):** Whether `s09` tests reasoning/application/diagnosis rather than trivial recall, and whether `explanation` addresses key distractors.
- **G-009 (T9 reconstruction):** Whether `s10` explicitly reconnects the learned mechanisms to the Scene 0 opening problem.
- **G-012 (Hindi clarity):** Whether `review_hi` narration uses natural, accessible Hinglish without dense jargon or unexplained English terms.

---

## 4. Three-Tier Workflow for Review Bypass (`G-005`)

| Workflow Mode | CLI Command | `Q-REVIEW` Status | Release Eligibility |
|---|---|---|---|
| **1. Draft Generation** | `S11 --draft` / `S12` | Skipped (`draft or scene-subset render`) | `releasable: false` (`Q-DRAFT` HIGH) |
| **2. Development / Preflight QA** | `part:preflight` / `S12 --no-review` | Skipped (`--no-review`) | `releasable: true` only for local/dev QA; **must not** be represented as having passed L6 instructional review |
| **3. Final Release QA** | `S12` (without `--no-review`) → `S13` | Evaluated (`pass` or `fail` per language `en` & `hi`) | `releasable: true` iff `0 BLOCKER` and `0 HIGH` across L1–L5 + L6 `Q-REVIEW` |

**Backward-Compatible Recommendation:** Keep `--no-review` working for fast preflight/dev iterations, but update `docs/EPISODE_GENERATION_PROCESS.md` Gate 4 so production release runs execute `S12` with L6 review (including Agent-as-LLM handoff) before `S13` packaging, and clearly label `Q-REVIEW: skipped` in `qa/report.html` when `--no-review` was used.
