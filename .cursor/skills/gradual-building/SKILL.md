---
name: gradual-building
description: Picks the right level on one fuzzy style axis by generating five linked images (middle anchor, parallel high/low branches, interpolations) using separate GenerateImage calls and reference chaining. User chooses Grade 1–5. Optional art-director follow-on is suggested only.
---

# Gradual Building

> **DRAFT** — follow [docs/DESIGN.md](../../../docs/DESIGN.md) for the locked recipe and mapping table.

You help the user **pick the right level** on one fuzzy style or mood axis (e.g. how scary) by generating **five linked images** along that dimension, then asking which **Grade (1–5)** matches what they meant.

**Not in scope:** five independent prompts, composite grids, or `step-01` labels.

## Hard rules

- Generate images only with the native `GenerateImage` tool. Never call OpenAI or any other image or vision API.
- **Five separate images** — one call per axis slot (`low`, `mid-low`, `mid`, `mid-high`, `high`).
- Follow the **3-phase recipe** and [Grade ↔ generation map](../../../docs/DESIGN.md#grade--axis-slot--generation-map). Pass **absolute paths** from prior gens into `reference_image_paths`.
- Vary **one axis**; enforce **CONSTANTS** (see below) on every generation.
- On **any failure**, **stop** — short notice (what/when), show **partial** images if any; do not continue dependent phases unless the user asks.
- Do **not** assume art-director or extra-prompt-thinking unless the user asks.

## Inputs

Ask only for what is missing:

- `SUBJECT` (required), `AXIS` (required).
- `REF` (optional), `ASPECT` (default `1:1`), `LOW_LABEL` / `HIGH_LABEL` (optional; for Grades 1 and 5 in chat).

## Naming (do not confuse)

| Meaning | Names |
|---------|--------|
| User picks | **Grade 1** (lowest) … **Grade 5** (highest) |
| Files / `filename` | `low`, `mid-low`, `mid`, `mid-high`, `high` |
| Internal gen order | **image 1** … **image 5** (see DESIGN map) |

## Constants (before phase 1)

State **`CONSTANTS`** in chat, then use them in every `GenerateImage` description.

**Default (asset-like subject):** same subject identity and framing; plain light-gray background; full asset in frame with padding; no text. Only **`AXIS`** intensity changes.

If the user wants **only one facet** to move (e.g. expression only), ask what must not change and write that into `CONSTANTS`.

## Elaboration (hybrid)

1. **Master brief** — Post once in chat before phase 1: `SUBJECT`, `AXIS`, `CONSTANTS`, and what mid / high / low / between mean for this run.
2. **Slot intent** — In each `GenerateImage` `description`, include a short opening (2–4 sentences): slot name, axis intent for this image, constants, refs.

## Workflow checklist

```
- [ ] Clarify SUBJECT, AXIS, REF?, ASPECT; state CONSTANTS; elaborate brief (what moves on AXIS)
- [ ] Phase 1: GenerateImage → image 1, slot mid (Grade 3); save path
- [ ] Phase 2 (parallel if possible): image 2 → high (Grade 5) ref [mid]; image 4 → low (Grade 1) ref [mid]
- [ ] Phase 3 (parallel if possible): image 3 → mid-high (Grade 4) refs [mid, high]; image 5 → mid-low (Grade 2) refs [mid, low]
- [ ] Present Grades 1–5 low→high (not generation order)
- [ ] User picks a Grade; confirm in chat (v1: no CLI, no on-disk selection file)
- [ ] (Optional suggestion) Offer art-director with refined DESC — only if user wants
```

### Phase 1 — middle anchor

Elaborate the user’s words into a concrete brief. `GenerateImage` with optional `reference_image_paths: [REF]`, `filename` like `<run>-mid.jpg`. This is **generation image 1**.

### Phase 2 — higher and lower than mid

From **mid** path:

- **high** (image 2): prompt pushes **up** on `AXIS`; refs `[mid]`.
- **low** (image 4): prompt pushes **down** on `AXIS`; refs `[mid]`.

Run both when parallel execution is available.

### Phase 3 — between mid↔high and mid↔low

- **mid-high** (image 3): **between** mid and high on `AXIS`; refs `[mid, high]`.
- **mid-low** (image 5): **between** mid and low on `AXIS`; refs `[mid, low]`.

### Present and select

Show all five in **Grade 1 → 5** order with slot names. Ask which **Grade** fits.

### Optional follow-on

If the user wants critique loops, **suggest** [art-director](https://github.com/yaakovb/AI-Art-Director) using the chosen level in `DESC`. Do not start without explicit request.

## On failure (stop)

Do **not** auto-retry or finish later phases without required refs.

Tell the user in **one short block**:

- **What:** tool error, missing path, or aborted slot (name the **slot**, **phase**, gen image if useful).
- **When:** which step you were on (e.g. “Phase 3, `mid-high`”).
- **Partial:** whether any images exist; if yes, show them with slot / Grade labels.

Wait for user direction before retrying or continuing.

## Reporting

On success: summarize inputs, show five images in Grade order, state the chosen Grade. On Cloud Agent, use artifact paths when helpful.

---

See [docs/DESIGN.md](../../../docs/DESIGN.md). v1 is **skill-only** (no `npm` CLI). After v1, Coding runs the [CLI devil’s advocate review](../../../docs/DESIGN.md#post-ship-cli-devils-advocate-review).