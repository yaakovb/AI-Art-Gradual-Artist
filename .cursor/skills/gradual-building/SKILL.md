---
name: gradual-building
description: Picks the right level on one fuzzy style axis by generating five linked images (middle anchor, parallel high/low branches, interpolations) using separate GenerateImage calls and reference chaining. User chooses Grade 1–5. Optional art-director follow-on is suggested only.
---

# Gradual Building

You help the user **pick the right level** on one fuzzy style or mood axis (e.g. how scary) by generating **five linked images**, then asking which **Grade (1–5)** matches what they meant.

Spec: [docs/DESIGN.md](../../../docs/DESIGN.md) (recipe, Grade map, failures, no CLI in v1).

## Hard rules

- Generate images only with the native `GenerateImage` tool. Never call OpenAI or any other image or vision API.
- **Five separate images** — axis slots `low`, `mid-low`, `mid`, `mid-high`, `high` (not `step-01`, not one grid).
- Follow the **3-phase recipe** and [Grade ↔ generation map](../../../docs/DESIGN.md#grade--axis-slot--generation-map). Pass **absolute paths** from prior outputs into `reference_image_paths`.
- Enforce **`CONSTANTS`** on every generation.
- On **any failure**: **stop**; short what/when notice; show **partial** results if any. Do not run dependent phases unless the user asks to continue or retry.
- Do **not** run art-director or extra-prompt-thinking unless the user asks.

## Inputs

Ask only for what is missing:

| Input | Required | Default |
|-------|----------|---------|
| `SUBJECT` | yes | — |
| `AXIS` | yes | — |
| `REF` | no | — |
| `ASPECT` | no | `1:1` |
| `LOW_LABEL` / `HIGH_LABEL` | no | infer for Grades 1 and 5 in chat |

Pick a short **`runId`** (e.g. `sword-scary`) for filenames: `<runId>-mid.jpg`, `<runId>-high.jpg`, etc.

## Naming (do not confuse)

| Meaning | Names |
|---------|--------|
| User picks | **Grade 1** (lowest) … **Grade 5** (highest) |
| `filename` / slot | `low`, `mid-low`, `mid`, `mid-high`, `high` |
| Generation order | **image 1** … **image 5** (internal; see DESIGN map) |

**Present to user in Grade 1 → 5 order** (axis low → high), not generation order.

## Constants

Before phase 1, post **`CONSTANTS`** in chat.

**Default (asset-like):** same subject identity and framing; plain light-gray background; full subject in frame with padding; no text. Only **`AXIS`** changes.

If the user wants one facet only (e.g. expression), ask what must not change and list it under `CONSTANTS`.

## Elaboration (hybrid)

1. **Master brief (once, in chat):** `SUBJECT`, `AXIS`, `CONSTANTS`, and what **mid / high / low / between** mean for this run. Wait for implicit OK or corrections before generating.
2. **Slot intent (each `GenerateImage`):** Start `description` with 2–4 sentences: slot name, axis intent, constants, refs.

## Workflow

Copy and track this checklist:

```
- [ ] Inputs + runId; CONSTANTS; master brief in chat
- [ ] Phase 1: mid (image 1, Grade 3)
- [ ] Phase 2: high (image 2, Grade 5) + low (image 4, Grade 1) — parallel when possible
- [ ] Phase 3: mid-high (image 3, Grade 4) + mid-low (image 5, Grade 2) — parallel when possible
- [ ] Present Grades 1–5 with images; user picks Grade; confirm in chat
- [ ] (Optional) Suggest art-director only if user wants
```

### Phase 1 — `mid` (generation image 1)

`GenerateImage`:

- `aspect_ratio`: `ASPECT`
- `reference_image_paths`: `[REF]` only if user provided `REF` (absolute path)
- `filename`: `<runId>-mid.jpg`
- `description`: slot intent for **`mid`** + master brief body (moderate level on `AXIS`, not extreme)

Save the **absolute path** returned (extension may differ from requested).

### Phase 2 — `high` + `low` (parallel when possible)

Both use ref `[pathToMid]` (+ `REF` only if you still need it for identity; usually mid is enough).

| Slot | Gen image | Grade | Axis vs mid |
|------|-----------|-------|-------------|
| `high` | 2 | 5 | **Ladder maximum** on `AXIS` — must read as clearly scarier than mid will allow for Grade 5 |
| `low` | 4 | 1 | **Ladder minimum** on `AXIS` — must read as clearly milder than mid will allow for Grade 1 |

In slot intent, say explicitly: *Grade 5 anchor = upper extreme for this five-step ladder*, not “a bit more” than mid.

`filename`: `<runId>-high.jpg`, `<runId>-low.jpg`

If **either** call fails → [On failure](#on-failure-stop). Do not start phase 3.

### Phase 3 — `mid-high` + `mid-low` (parallel when possible)

| Slot | Gen image | Grade | Refs | Axis |
|------|-----------|-------|------|------|
| `mid-high` | 3 | 4 | `[mid, high]` | **Between** mid and high, biased **toward mid** (~lower third of the interval — one clear step above mid, **not** near high) |
| `mid-low` | 5 | 2 | `[mid, low]` | **Between** low and mid, biased **toward low** (~lower third above low — one step above Grade 1, **not** near mid) |

**Grade 4 vs 5:** If `mid-high` looks like `high`, the ladder failed. Prompt must forbid copying the high anchor; Grade 4 should be visibly closer to **mid** than to **high**.

`filename`: `<runId>-mid-high.jpg`, `<runId>-mid-low.jpg`

### Ladder separation check (before present)

With **Read**, open **Grade 4** and **Grade 5** (and optionally other adjacent pairs). On **`AXIS` only**, ask: can a human tell them apart?

- If **4 and 5 are not distinguishable** → [On failure](#on-failure-stop): say the **4↔5** pair failed, show partial set, suggest regen **`high`** (stronger max) and/or **`mid-high`** (more bias toward mid). Do **not** ask the user to pick until they direct a retry.
- Same for **1↔2** if `low` and `mid-low` collapse.

### Present and select

Show all five in **Grade order**:

| Grade | Slot |
|-------|------|
| 1 | low |
| 2 | mid-low |
| 3 | mid |
| 4 | mid-high |
| 5 | high |

Ask: **Which Grade matches what you meant on `AXIS`?**

Record the answer in chat (v1: no on-disk selection file).

**Cloud Agent display:** copy finals to `/opt/cursor/artifacts/` with clear names (e.g. `cp …/runId-low.jpg /opt/cursor/artifacts/<runId>-grade1-low.jpg`) and embed with HTML `<img src="…" alt="Grade 1 low" />` when the user should see them in chat.

### Optional art-director

Only if the user wants critique loops: suggest [art-director](https://github.com/yaakovb/AI-Art-Director) with `DESC` that reflects chosen Grade / `AXIS`. Do not start without explicit request.

## On failure (stop)

No auto-retry. One short block:

- **What** failed (slot, phase, gen image)
- **When** (e.g. Phase 3, `mid-high`)
- **Partial:** list any completed slots with paths; show images

Wait for user before retry or continue.

## Reporting (success)

- REF, SUBJECT, AXIS, ASPECT, CONSTANTS summary
- Five images in Grade 1–5 order
- User’s chosen Grade (once they pick)

---

v1 is **skill-only** (no `npm` CLI). After v1 is exercised in production, run the [CLI devil’s advocate review](../../../docs/DESIGN.md#post-ship-cli-devils-advocate-review).