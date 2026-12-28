# Samples

## Canonical smoke test

Use with the gradual-building skill (no `REF` required):

| Field | Value |
|-------|--------|
| `SUBJECT` | Cartoon game-style **sword icon**, simple silhouette, side view |
| `AXIS` | **scary** (ominous / threatening mood) |
| `ASPECT` | `1:1` |
| `runId` | `smoke-sword-scary` |

Expected outcome: five images, Grades 1–5 on the scary axis, filenames `smoke-sword-scary-low.jpg` … `smoke-sword-scary-high.jpg` (plus `mid-low`, `mid`, `mid-high`).

See [smoke-test.md](smoke-test.md) for the last recorded agent run (paths and notes).

## Optional reference

`knight-reference.jpg` — copy of the art-director sample knight. Use as `REF` when testing style-locked ladders (optional; not used in the minimal smoke test).