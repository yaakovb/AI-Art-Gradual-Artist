# Smoke test record — polygon bull

**Date:** 2026-12-30 (Asia/Jerusalem)  
**Recipe:** Sequential gradual ladder ([#15](../docs/DESIGN.md#generation-recipe-locked-2026-12-29)); double bump grades 2 and 5; no `REF`

## Inputs

| Field | Value |
|-------|--------|
| `SUBJECT` | Bull, full body, centered, plain light-gray background |
| `AXIS` | Polygon / low-poly stylization |
| `ASPECT` | `1:1` |
| `runId` | `smoke-bull-polygon-gradual-v1` |

## CONSTANTS

Same bull pose and framing; plain light-gray background; full subject in frame; no text. Only polygon stylization changes between grades.

## Lever map

| Grade | Step |
|-------|------|
| 1 | All levers minimum |
| 2 | **Double:** facet coarseness + flat color |
| 3 | **Single:** geometry simplification |
| 4 | **Single:** angular stylization |
| 5 | **Double:** geometry + stylization (max) |

## Result

| Grade | Slot | File |
|-------|------|------|
| 1 | `lowest` | `smoke-bull-polygon-gradual-v1/smoke-bull-polygon-gradual-v1-lowest.jpg` |
| 2 | `low` | `…-low.jpg` |
| 3 | `mid` | `…-mid.jpg` |
| 4 | `high` | `…-high.jpg` |
| 5 | `highest` | `…-highest.jpg` |

## Notes

- Each grade after 1 uses only the previous image as reference.
- Re-run: invoke gradual-building skill with the inputs above (agent derives lever wording per step).