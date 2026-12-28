# Samples

## Canonical smoke test

Use with the gradual-building skill (no `REF` required):

| Field | Value |
|-------|--------|
| `SUBJECT` | Cartoon game-style **sword icon**, simple silhouette, side view |
| `AXIS` | **scary** (ominous / threatening mood) |
| `ASPECT` | `1:1` |
| `runId` | `smoke-sword-scary` |

Expected outcome: five images, Grades 1–5, slots `lowest`, `low`, `mid`, `high`, `highest` (recipe v4: phase 1 anchors `low`+`high`, phase 2 `lowest`+`mid`+`highest`). Example folder: `smoke-sword-scary-v4/`.

See [smoke-test.md](smoke-test.md) for the last recorded agent run (paths and notes).

## Optional reference

`knight-reference.jpg` — copy of the art-director sample knight. Use as `REF` when testing style-locked ladders (optional; not used in the minimal smoke test).