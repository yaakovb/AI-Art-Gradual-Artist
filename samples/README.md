# Samples

## Canonical smoke example

**Polygon-style bull** — sequential gradual ladder ([recipe](../docs/DESIGN.md#generation-recipe-locked-2026-12-29)): five files in `smoke-bull-polygon-gradual-v1/`.

| Field | Value |
|-------|--------|
| `SUBJECT` | **Bull** character, full body, game-asset style |
| `AXIS` | **Polygon / low-poly stylization** |
| `ASPECT` | `1:1` |
| `runId` | `smoke-bull-polygon-gradual-v1` |

**Levers (internal):** facet coarseness · flat color · geometry simplification · angular stylization. **Double bump** on grades 2 and 5 only.

| Grade | Slot | File |
|-------|------|------|
| 1 | `lowest` | `smoke-bull-polygon-gradual-v1/smoke-bull-polygon-gradual-v1-lowest.jpg` |
| 2 | `low` | `…-low.jpg` |
| 3 | `mid` | `…-mid.jpg` |
| 4 | `high` | `…-high.jpg` |
| 5 | `highest` | `…-highest.jpg` |

See [smoke-test.md](smoke-test.md) for the recorded run notes.