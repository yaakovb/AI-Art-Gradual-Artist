---
name: gradual-building
description: Picks the right level on one fuzzy style axis via five linked images — two anchors (low, high), one mid interpolation, extrapolated lowest/highest. One GenerateImage per worker; subagents locally, workers or sequential on Cloud. User chooses Grade 1–5.
---

# Gradual Building

You help the user **pick the right level** on one fuzzy style or mood axis by generating **five linked images**, then asking which **Grade (1–5)** matches what they meant.

Spec: [docs/DESIGN.md](../../../docs/DESIGN.md).

## Hard rules

- **One `GenerateImage` per worker** — orchestrator never fires multiple generations in one turn on Cloud. Local Cursor may use **subagents** (one gen each).
- **Five slots:** `lowest`, `low`, `mid`, `high`, `highest` (= Grades **1–5**). No `step-NN`, no `mid-low` / `mid-high`.
- Pass **absolute paths** in `reference_image_paths` per the recipe below.
- Enforce **`CONSTANTS`** on every description.
- On failure: **stop**, short what/when, show partials ([#9](../../../docs/DESIGN.md#9--failures-locked)).
- Do not run art-director or extra-prompt-thinking unless the user asks.

## Inputs

| Input | Required | Default |
|-------|----------|---------|
| `SUBJECT` | yes | — |
| `AXIS` | yes | — |
| `REF` | no | — |
| `ASPECT` | no | `1:1` |
| `LOW_LABEL` / `HIGH_LABEL` | no | optional labels for grades 1 and 5 in chat |

**`runId`** for filenames: `<runId>-lowest.jpg`, `<runId>-low.jpg`, …

## Execution modes

| Environment | Phase 1 (2 images) | Phase 2 (3 images) |
|-------------|---------------------|---------------------|
| **Local** (has `Task` / subagents) | 2 subagents in parallel | 3 subagents in parallel |
| **Cloud** | 2 **workers** in parallel, **or** 2 sequential runs | 3 workers in parallel, **or** 3 sequential runs |

Each worker: read master brief + slot intent → single `GenerateImage` → return absolute path to orchestrator.

Orchestrator **waits** for phase 1 paths before starting phase 2.

## Constants

Post **`CONSTANTS`** in chat before phase 1. Default asset-like: same subject identity/framing, plain light-gray background (or user background lock), full subject in frame, no text; only **`AXIS`** changes.

## Elaboration (hybrid)

1. **Master brief** once in chat (`SUBJECT`, `AXIS`, `CONSTANTS`, what each slot means on the axis). **Do not** show lever names to the user ([#13](../../../docs/DESIGN.md#13--three-levers-locked)).
2. **Three levers (internal):** before phase 1, name three distinct ways this `AXIS` can move; use the same levers for all five slots. See [lever positions](../../../docs/DESIGN.md#13--three-levers-locked).
3. **Slot intent** at the start of each worker’s `description` (2–4 sentences): constants, axis slot, refs, and **applied** lever effects in natural language (no A/B/C labels).

## Recipe

### Grades (present in this order)

| Grade | Slot | Phase |
|-------|------|--------|
| 1 | `lowest` | 2 |
| 2 | `low` | 1 anchor |
| 3 | `mid` | 2 interpolate |
| 4 | `high` | 1 anchor |
| 5 | `highest` | 2 |

```
lowest ─── low ─── mid ─── high ─── highest
  G1       G2      G3      G4       G5
```

### Orchestrator checklist

```
- [ ] Inputs, CONSTANTS, master brief; derive three levers (internal only)
- [ ] Phase 1: workers → `low` (G2) + `high` (G4); collect paths
- [ ] Phase 2: workers → `lowest` (G1), `mid` (G3), `highest` (G5); collect paths
- [ ] Separation check on AXIS (esp. high↔highest, low↔lowest)
- [ ] Present Grades 1–5; user picks; confirm in chat
- [ ] (Optional) Suggest art-director only if user wants
```

### Worker prompts (summary)

Apply [three levers](../../../docs/DESIGN.md#13--three-levers-locked) inside each description (user never sees lever names).

**Phase 1 — no prior generated refs** (optional user `REF` only):

| Slot | Intent |
|------|--------|
| `low` | Grade **2** anchor on `AXIS`; **two** levers at **low**, third **neutral** |
| `high` | Grade **4** anchor on `AXIS`; **two** levers at **high**, third **neutral** |

**Phase 2:**

| Slot | Refs | Intent |
|------|------|--------|
| `lowest` | `[low]` | Grade **1**: same two levers **farther low** + third lever **low** for punch |
| `mid` | `[low, high]` | Grade **3**: **all three levers mid** — rebalance between anchors |
| `highest` | `[high]` | Grade **5**: same two levers **farther high** + third lever **high** for punch |

### Present and select

Show **Grades 1→5** with slot names. Ask which **Grade** fits.

**Cloud display:** copy to `/opt/cursor/artifacts/` and embed `<img src="…" alt="Grade N slot" />` when needed.

### Optional art-director

Suggest only if user wants critique loops; do not start without explicit request.

## On failure (stop)

No auto-retry. Short block: what, when (phase + slot), partial images if any. Wait for user.

---

v1 **skill-only** (no CLI). [CLI devil’s advocate review](../../../docs/DESIGN.md#post-ship-cli-devils-advocate-review) after production use.