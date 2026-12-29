---
name: gradual-building
description: Picks the right level on one fuzzy style axis via a five-panel contact sheet (Grades 1–5) in a single GenerateImage run. User chooses Grade by panel. Optional full-res hero gen after pick.
---

# Gradual Building

You help the user **pick the right level** on one fuzzy style or mood axis with **one contact sheet**: five panels, **Grade 1 (left) → Grade 5 (right)**, then ask which **Grade** matches what they meant.

Spec: [docs/DESIGN.md](../../../docs/DESIGN.md).

## Hard rules

- **Default ladder = exactly one `GenerateImage`** → `<runId>-sheet.jpg`. Do **not** emit five separate ladder images unless the user explicitly asks for hero-only or an experiment.
- **No axis levers**, no two-phase anchors, no ref-chaining between generated slots.
- Optional user **`REF`** only in `reference_image_paths`.
- Enforce **`CONSTANTS`** in the sheet description.
- On failure or collapsed adjacent panels: **stop** ([#9](../../../docs/DESIGN.md#9--failures-locked)).
- Do not run art-director or extra-prompt-thinking unless the user asks.

## Inputs

| Input | Required | Default |
|-------|----------|---------|
| `SUBJECT` | yes | — |
| `AXIS` | yes | — |
| `REF` | no | — |
| `SHEET_ASPECT` | no | `16:9` (use `9:16` for tall vertical strips if needed) |
| `LOW_LABEL` / `HIGH_LABEL` | no | optional labels for grades 1 and 5 in chat |

**`runId`** → filename **`<runId>-sheet.jpg`**

## Constants

Post **`CONSTANTS`** in chat before generate. Default asset-like: same subject identity/framing, plain light-gray background (or user background lock), full subject in frame, no text; only **`AXIS`** changes across panels.

## Elaboration (hybrid)

1. **Master brief** in chat: `SUBJECT`, `AXIS`, `CONSTANTS`, plain-language meaning of Grade 1 vs 3 vs 5 on the axis.
2. **Single sheet description** for `GenerateImage`: fold panel 1…5 wording into **one** `description`; require clear steps between neighbors.

## Recipe

### Grades on the sheet

```
Panel:   1      2      3      4      5
Grade:  G1     G2     G3     G4     G5
        lowest  low    mid   high   highest  (conceptual; one file)
```

### Orchestrator checklist

```
- [ ] Inputs, CONSTANTS, master brief
- [ ] One GenerateImage → <runId>-sheet.jpg (16:9 or 9:16)
- [ ] Separation check: adjacent panels distinct on AXIS
- [ ] Present sheet; user picks Grade 1–5; confirm in chat
- [ ] (Optional) Hero GenerateImage if user wants full-res single image
```

### Sheet prompt (summary)

Include in one description:

- Contact sheet: **five equal vertical columns**, one row, shared background/constants.
- **Panel 1:** mildest on `AXIS` (Grade 1).
- **Panel 2:** clearly above 1, below mid (Grade 2).
- **Panel 3:** middle of axis (Grade 3).
- **Panel 4:** clearly high, below max (Grade 4).
- **Panel 5:** maximum on `AXIS` (Grade 5).
- Same composition/identity in every panel; **only** axis intensity changes.

### Present and select

Show the sheet; map **left → right** to **Grades 1–5**. Ask which **Grade** fits.

**Cloud display:** `/opt/cursor/artifacts/` and `<img src="…" alt="Grades 1–5 contact sheet" />`.

### Optional hero image

After pick: one `GenerateImage` at user’s preferred `ASPECT` (e.g. `1:1`, `3:4`) with chosen grade intent + same constants (+ `REF` if any).

## On failure (stop)

No auto-retry. Short block: what/when; show partial sheet if any. Wait for user.

---

v1 **skill-only** (no CLI). [CLI devil’s advocate review](../../../docs/DESIGN.md#post-ship-cli-devils-advocate-review) after production use.