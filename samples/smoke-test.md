# Smoke test record

**Date:** 2026-12-28 (Asia/Jerusalem)  
**Agent:** Cloud Coding worker (gradual-building v1)  
**Recipe:** DESIGN 3-phase ladder, hybrid elaboration, no `REF`

## Inputs

| Field | Value |
|-------|--------|
| `SUBJECT` | Cartoon game-style sword icon, simple silhouette, side view |
| `AXIS` | scary |
| `ASPECT` | `1:1` |
| `runId` | `smoke-sword-scary` |

## CONSTANTS (default asset-like)

Same sword silhouette and framing; plain light-gray background; full icon in frame with padding; no text. Only scary mood changes.

## Result

All five slots generated successfully (phases 1 → 2 parallel → 3 parallel).

| Grade | Slot | File |
|-------|------|------|
| 1 | low | `smoke-sword-scary/smoke-sword-scary-low.jpg` |
| 2 | mid-low | `smoke-sword-scary/smoke-sword-scary-mid-low.jpg` |
| 3 | mid | `smoke-sword-scary/smoke-sword-scary-mid.jpg` |
| 4 | mid-high | `smoke-sword-scary/smoke-sword-scary-mid-high.jpg` |
| 5 | high | `smoke-sword-scary/smoke-sword-scary-high.jpg` |

## Notes

- Multi-ref (`[mid, high]` / `[mid, low]`) accepted by `GenerateImage` on this run.
- User Grade pick was not simulated (automated smoke only).
- Re-run manually: invoke gradual-building skill with the inputs table above.