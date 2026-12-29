# Samples

## Canonical smoke test

Use with the gradual-building skill (no `REF` required):

| Field | Value |
|-------|--------|
| `SUBJECT` | Cartoon game-style **sword icon**, simple silhouette, side view |
| `AXIS` | **scary** (ominous / threatening mood) |
| `SHEET_ASPECT` | `16:9` |
| `runId` | `smoke-sword-scary` |

Expected outcome: **one** contact sheet `<runId>-sheet.jpg` — five panels left→right = Grades 1–5 on `AXIS`. No levers, no multi-phase gens. Optional hero image after user picks a grade.

See [smoke-test.md](smoke-test.md) for the last recorded agent run (paths and notes).

## Optional reference

`knight-reference.jpg` — copy of the art-director sample knight. Use as `REF` when testing style-locked ladders (optional; not used in the minimal smoke test).