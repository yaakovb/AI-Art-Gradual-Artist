---
name: gradual-building
description: Picks the right level on one fuzzy axis via five sequential images (Grade 1 then chain). Each step references only the previous image and bumps one named lever with an obvious visible delta. No interpolation.
---

# Gradual Building

Five **separate** images on one **axis**. **Grade 1** first; each later grade uses **only the previous image** as ref and pushes **one named lever** — not vague “more AXIS.” Each step must look **clearly different** from the last at a glance.

Spec: [docs/DESIGN.md](../../../docs/DESIGN.md).

## Hard rules

- **Five `GenerateImage` calls**, in order: `lowest` → `low` → `mid` → `high` → `highest` (Grades **1–5**). **No interpolation** (never ref skip-ahead or blend two anchors).
- **Grade 1:** optional user **`REF` only**; no prior generated refs.
- **Grades 2–5:** `reference_image_paths` = **previous slot only**.
- **Double bump** only on grades **2** and **5** (two levers, LARGE deltas). Grades **3–4**: **one** lever each, LARGE delta. Not double bump on every step.
- Enforce **`CONSTANTS`** every call.
- If step **N** is not visibly different from **N−1** on `AXIS`: **stop** ([#9](../../../docs/DESIGN.md#9--failures-locked)).
- On request (or while calibrating): show **slot label + full prompt + image** per grade.
- Do not run art-director or extra-prompt-thinking unless the user asks.

## Inputs

| Input | Required | Default |
|-------|----------|---------|
| `SUBJECT` | yes | — |
| `AXIS` | yes | — |
| `REF` | no | grade 1 only |
| `ASPECT` | no | `1:1` |
| `LOW_LABEL` / `HIGH_LABEL` | no | optional chat labels |

**`runId`:** `<runId>-lowest.jpg`, … `<runId>-highest.jpg`

## Constants

Post **`CONSTANTS`** before grade 1. Default asset-like: same identity/framing, plain light-gray background (or user lock), full subject in frame, no text.

## Setup (before grade 1)

1. Master brief in chat: `SUBJECT`, `AXIS`, `CONSTANTS`, what grades 1 and 5 mean.
2. Pick **four levers** L1–L4 for this axis (e.g. scary sword: lighting-mood, surface-wear, atmospheric-vignette, silhouette-menace).
3. Lever map: G2 **double** L1+L2; G3 **single** L3; G4 **single** L4; G5 **double** L3+L4 (or L4 + compound). Grade **1** = all min.

## Prompt template (grades 2–5)

Include every time:

- Grade **N** of 5 on **`AXIS`**.
- Match reference **CONSTANTS** / composition / identity.
- Grades **2** and **5:** **DOUBLE BUMP** — two levers, large obvious steps.
- Grades **3** and **4:** **one** lever, large obvious step.
- Viewer must see the difference immediately vs reference. Do **not** redesign the subject.

## Orchestrator checklist

```
- [ ] CONSTANTS, brief, four levers assigned to grades 2–5
- [ ] Gen 1 lowest (optional REF)
- [ ] Separation check vs previous → gen 2 low … gen 5 highest
- [ ] Present Grades 1–5; user picks; confirm in chat
```

## Execution modes

| Environment | Ladder |
|-------------|--------|
| **Local** | Sequential or one subagent per grade (still ordered) |
| **Cloud** | **Sequential** (each gen needs prior path); one gen per worker turn |

## On failure (stop)

No auto-retry. What/when; show completed grades. Wait for user.

---

v1 **skill-only** (no CLI). Contact-sheet alternate: [DESIGN #14](../../../docs/DESIGN.md#14--single-run-contact-sheet-alternate).