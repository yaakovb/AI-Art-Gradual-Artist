---
name: gradual-building
description: Use when the user has a fuzzy style or mood word and wants to pick a level from five graded images. Five sequential GenerateImage calls on one axis; double bump grades 2 and 5.
---

# Gradual Building

When a descriptor is fuzzy, produce **five separate images** on one **axis**. **Grade 1** first; each later grade uses **only the previous image** as ref and pushes **named lever(s)** — never vague “more AXIS” alone. Each step must look **clearly different** from the last at a glance.

**Spec (this repo):** [docs/DESIGN.md](../../../docs/DESIGN.md). If this skill folder is copied outside the repo, keep a copy of `DESIGN.md` beside it or drop the link.

## Hard rules

- **Five `GenerateImage` calls**, in order: `lowest` → `low` → `mid` → `high` → `highest` (Grades **1–5**). **No interpolation** (never ref skip-ahead or blend two anchors).
- **Grade 1:** optional user **`REF` only**; no prior generated refs.
- **Grades 2–5:** `reference_image_paths` = **previous slot only**.
- **Double bump** only on grades **2** and **5** (two levers, LARGE deltas). Grades **3–4**: **one** lever each, LARGE delta.
- Enforce **`CONSTANTS`** every call.
- After each of grades **2–5**, **Read** the new image and the previous one. If the difference on `AXIS` is **not obvious at a glance**, **stop**: say which pair, show grades completed so far, wait. Do not continue the chain.
- On request (or while calibrating): show **slot label + full prompt + image** per grade.
- Do not run art-director or extra-prompt-thinking unless the user asks.

## Inputs

| Input | Required | Default |
|-------|----------|---------|
| `SUBJECT` | yes | — |
| `AXIS` | yes | — |
| `CONSTANTS` | yes (state in chat) | asset-like defaults below |
| `REF` | no | grade 1 only |
| `ASPECT` | no | `1:1` |
| `LOW_LABEL` / `HIGH_LABEL` | no | optional chat labels |

### `runId` and files

- **Who picks `runId`:** the agent — short slug for this run (e.g. `smoke-goblin-evil-gradual-v1`), no spaces.
- **Filenames:** `<runId>-lowest.jpg` … `<runId>-highest.jpg`.
- Pass each stem as `GenerateImage` **`filename`** (no directory; the tool chooses save location).
- Pass **`aspect_ratio`** = `ASPECT`.
- Use the **path the tool returns** as the next step’s `reference_image_paths` entry.

## Constants

Post **`CONSTANTS`** in chat before grade 1. Default asset-like: same identity/framing, plain **light-gray** background, full subject in frame, no text. If the user locks a different background or facet, record it here.

## Setup (before grade 1)

1. Master brief in chat: `SUBJECT`, `AXIS`, `CONSTANTS`, what grades **1** and **5** mean on the axis, and the **four lever names** (internal).
2. Pick **four levers** L1–L4 for this axis (concrete visual dimensions, not synonyms for `AXIS`).

### Lever map (default)

| Grade | Levers moved | What to write in the prompt |
|-------|----------------|-----------------------------|
| 1 | all at minimum | Baseline; name each lever at its low/minimum state |
| 2 | **L1 + L2** (double bump) | Name **both** levers and the **concrete visible change** vs reference; LARGE step |
| 3 | **L3** only | Name **L3** and concrete change; L1/L2 stay where grade 2 left them |
| 4 | **L4** only | Name **L4** and concrete change; earlier levers hold |
| 5 | **L3 + L4** to **maximum** (double bump) | Push **both** to max; name each; LARGE step; earlier levers hold unless this step maxes them |

**Levers moved in an earlier grade stay at that level** in later grades unless this step explicitly pushes them further (grade 5 maxes L3 and L4).

**Example levers** (AXIS evil, goblin fighter): face menace · gear nastiness · sickly lighting · body corruption.

## Grade 1 prompt

Include: `SUBJECT`, `AXIS` at minimum, all **CONSTANTS**, all four levers at **minimum**, slot `lowest`, Grade **1 of 5**. No generated reference.

## Prompt template (grades 2–5)

Include every time:

- Grade **N** of 5 on **`AXIS`**; slot name.
- Match reference **CONSTANTS** / composition / identity.
- **Name the lever(s)** for this step and describe the **concrete visible change** — never only “more AXIS” or “increase scary.”
- Grades **2** and **5:** **DOUBLE BUMP** — two levers, large obvious steps.
- Grades **3** and **4:** **one** lever, large obvious step.
- Viewer must see the difference immediately vs reference. Do **not** redesign the subject.

## Worked example (grade 2 snippet)

> Grade 2 of 5, slot `low`, axis evil. Match reference: same goblin, framing, dark-gray background. **DOUBLE BUMP:** (1) **face menace** — sharper brow, crueler grin, predatory eyes; (2) **gear nastiness** — spiked knuckles, dried blood on blade. Obvious jump from grade 1.

(Full ladder prompts: [samples/smoke-test.md](../../../samples/smoke-test.md).)

## Orchestrator checklist

```
- [ ] CONSTANTS + master brief + four levers in chat
- [ ] Gen 1 lowest (optional REF); store returned path
- [ ] After gen 2: separation check vs grade 1 → if OK, store path
- [ ] After gen 3: separation check vs grade 2
- [ ] After gen 4: separation check vs grade 3
- [ ] After gen 5: separation check vs grade 4
- [ ] Present Grades 1–5; user picks; confirm in chat
```

## Execution modes

| Environment | Ladder |
|-------------|--------|
| **Local** | Sequential or one subagent per grade (still ordered) |
| **Cloud** | **Same agent** runs all five `GenerateImage` calls **in order** in one session |

## On failure (stop)

No auto-retry. What/when; show completed grades. Wait for user.

---

v1 **skill-only** (no CLI). Contact-sheet alternate: [DESIGN #14](../../../docs/DESIGN.md#14--single-run-contact-sheet-alternate).