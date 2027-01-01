# Gradual building — design specification

**Version:** v1 spec (2026-12-30, docs sync 2027-01-01)  
**Repo:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Implementation:** v1 locked in **Confirmed decisions** and [generation recipe](#generation-recipe-locked-2026-12-29). Production [SKILL.md](../.cursor/skills/gradual-building/SKILL.md) matches [#15](#15--sequential-gradual-ladder-locked). Agensi layout waits until all three skills ship ([#10](#open-questions-still-open)).

---

## Problem

You often know *roughly* what you want (“scary,” “more cartoonish,” “less crayon-like”) but cannot nail the adjective in words. A **single** generated image forces prompt guessing instead of **choosing a level** on a continuum.

## Goal

When a descriptor is fuzzy, the skill produces a **graded set of five images** along one explicit dimension using a **sequential gradual ladder**: grade 1 alone, then each next grade references only the previous image and bumps **named levers** (with **double bump** on grades 2 and 5). The user **picks a Grade (1–5)** that matches their intent. That choice may optionally inform a later art-director run; gradual building can also end after selection.

## Scope

- **Any adjective or style axis** (scary ↔ mild, cute ↔ serious, cartoonish ↔ crayon-like, ornate ↔ minimal, etc.).
- The skill states the **axis** before generating.
- **Series length:** **5** images (fixed for v1).
- **Chaining:** optional. Mentions of [AI Art Director](https://github.com/yaakovb/AI-Art-Director) are **suggestions only**, not a fixed pipeline.

## Non-goals (this skill)

- Multi-axis grids in one run (e.g. scary × cute) unless explicitly scoped later.
- Automatic critique / approval loops (art-director owns that).
- Replacing “extra prompt thinking” (explore ~10 approaches before any image).
- **Default:** five separate files. Optional **contact-sheet preview** in one `GenerateImage` — [alternate only](#14--single-run-contact-sheet-alternate).

---

## Confirmed decisions

### Product (2026-12-24)

| Topic | Decision |
|-------|----------|
| Delivery | **Five separate** `GenerateImage` calls |
| Default series length | **5** |
| GitHub repo | **yaakovb/AI-Art-Gradual-Artist** |
| **`npm` CLI** | **No CLI for v1** — skill-only; see [CLI decision](#cli-decision-locked) and [post-ship review](#post-ship-cli-devils-advocate-review) |
| **`REF`** | **Optional** — style/identity lock when needed |
| After user picks | **Chat for now** — on-disk JSON only if CLI is added |

### Workflow, labels, and files (chat, 2026-12-25–30)

| Topic | Decision |
|-------|----------|
| **Workflow** | **Sequential gradual ladder** — five `GenerateImage` calls; chain grade→grade; four levers; double bump grades **2** and **5**; see [Generation recipe](#generation-recipe-locked-2026-12-29). |
| **Elaboration (#12)** | **Hybrid** — master brief + lever map before grade 1; **slot intent** on each `GenerateImage` ([locked](#12--elaboration-locked)). |
| **User-facing labels** | **Grade 1–5** = axis low → high. **Filename stems** match slots: `lowest`, `low`, `mid`, `high`, `highest`. |
| **Parallelism** | **One `GenerateImage` per step** (sequential on Cloud until prior path exists). Local may use one subagent per grade. |
| **src / handoff** | **No `src/` for v1** — paths and brief pass through the agent + SKILL only. |
| **Constants (#8)** | **Standard defaults** for asset-like subjects; **user-declared** when only one facet should move — see [locked #8](#8--constant-locks-locked). |
| **Failures (#9)** | **Stop** on error; short notice (what/when); present **partial** results if any — see [locked #9](#9--failures-locked). |
| **Levers** | **Four** levers per run; **double bump** grades 2 and 5 only (2026-12-30). |
| **Sample** | `samples/smoke-goblin-evil-gradual-v1/` |

---

## Grades and axis slots

**Grade number = position on axis.** Filename stem = slot name (no `step-NN`).

| Grade | Slot (filename) | Chain step |
|-------|-----------------|------------|
| **1** | `lowest` | Generate; optional user `REF` only |
| **2** | `low` | Ref `[lowest]`; **double bump** |
| **3** | `mid` | Ref `[low]`; single lever |
| **4** | `high` | Ref `[mid]`; single lever |
| **5** | `highest` | Ref `[high]`; **double bump** |

```
axis:  lowest ─── low ─── mid ─── high ─── highest
Grade:    1        2       3       4        5
```

Present **Grades 1→5** in this order.

---

## Generation recipe (locked, 2026-12-29)

**Five sequential `GenerateImage` calls** — no interpolation, no contact sheet by default. **Grade 1** is generated alone; grades **2–5** each use **only the immediately previous grade** as `reference_image_paths`. **No** generic “more AXIS” — each step names the **lever(s)** and a **concrete visible change** (two levers on grades 2 and 5, one on 3 and 4).

```mermaid
flowchart LR
  G1[Grade 1 lowest]
  G2[Grade 2 + 2 levers]
  G3[Grade 3 + 1 lever]
  G4[Grade 4 + 1 lever]
  G5[Grade 5 + 2 levers]
  G1 --> G2 --> G3 --> G4 --> G5
```

### Setup

1. Clarify `SUBJECT`, `AXIS`, optional `REF`, `ASPECT`, optional `LOW_LABEL` / `HIGH_LABEL`.
2. Post **`CONSTANTS`** and **master brief** in chat (what grades 1 and 5 mean on the axis, four lever names).
3. Pick **four high-impact levers** L1–L4 for this `AXIS`. Grade 1 sets all at minimum; grades 2–5 follow the [lever table](#per-grade-generation-no-interpolation) (double bump on 2 and 5).
4. Agent chooses **`runId`**; filenames **`<runId>-lowest.jpg`** … **`<runId>-highest.jpg`**; pass each as `GenerateImage` `filename`, `ASPECT` as `aspect_ratio`, chain returned paths.

### Per-grade generation (no interpolation)

| Grade | Slot | Refs | What changes |
|-------|------|------|----------------|
| **1** | `lowest` | optional user `REF` only | Baseline on `AXIS`; all levers minimum |
| **2** | `low` | `[lowest]` | **Double bump** (first step after grade 1) |
| **3** | `mid` | `[low]` | **One lever** — large obvious delta |
| **4** | `high` | `[mid]` | **One lever** — large obvious delta |
| **5** | `highest` | `[high]` | **Double bump** (highest) |

Assign **four levers** (L1–L4) at setup. Default pairing:

| Grade | Levers moved |
|-------|----------------|
| 1 | all at minimum |
| 2 | **L1 + L2** (double bump — kick off the ladder) |
| 3 | **L3** only (single, LARGE) |
| 4 | **L4** only (single, LARGE) |
| 5 | **L3 + L4** to **maximum** (double bump — land the top) |

**Compound** (grade 5): push both levers to their **extreme** for this run; levers already moved in grades 3–4 **stay** at those levels unless this step maxes them.

Grades **3–4** use **one** lever only (no double bump). Double bump applies **only** to grades **2** and **5**.

Each prompt for grades **2–5** must:

1. Repeat **CONSTANTS** and “match reference composition / identity.”
2. Name the lever(s) for this step (one or two per table above).
3. Include **noticeability**: **obvious at a glance** vs reference — not a subtle tweak. Exaggerate **only** the lever(s) named for this step.
4. **Not** ask for a generic increase on the adjective alone.

**Show prompts:** When the user is calibrating (or asks), present **label + full prompt + image** after each grade.

### Ladder separation check

After **each of grades 2–5**, **Read** the new image **and** the previous one. If the difference on `AXIS` is **not obvious at a glance**, **stop** ([#9](#9--failures-locked)), report the pair, show grades completed so far, and wait — do not silently continue the chain.

### After all five

1. Present **Grades 1–5** (paths or thumbnails).
2. User picks a **Grade**; confirm in **chat**.

### Alternate: contact sheet ([#14](#14--single-run-contact-sheet-alternate))

Optional one-shot five-panel preview when the user asks; not the default ladder.

### Deprecated (smoke history only)

Two-phase anchor chaining, hidden three-lever anchors ([#13](#13--three-hidden-levers-history)), contact-sheet-as-default ([#14](#14--single-run-contact-sheet-alternate)), and mid interpolation — history only.

---

## Agent workflow (summary)

1. Clarify inputs → elaborate brief.  
2. Run [generation recipe](#generation-recipe-locked-2026-12-29).  
3. Present **Grades 1–5**.  
4. Record pick in chat (CLI persistence TBD).  
5. Optional art-director suggestion.

---

## Inputs

| Input | Required | Notes |
|-------|----------|--------|
| `SUBJECT` | yes | What to depict (e.g. “a sword icon”, “the knight from REF”). |
| `AXIS` | yes | The fuzzy dimension (e.g. “scary”, “cartoonish vs crayon”). |
| `CONSTANTS` | yes (in chat) | What must not drift; see [locked #8](#8--constant-locks-locked). |
| `REF` | optional | Pass to `GenerateImage` on **grade 1 only** when style/identity should match a reference. |
| `ASPECT` | default `1:1` | `1:1`, `4:3`, `3:4`, `16:9`, `9:16` (align with art-director). |
| `LOW_LABEL` / `HIGH_LABEL` | optional | Endpoint words for Grades 1 and 5 in chat (filename stems stay `lowest` / `highest`). |

`STEPS` override is **out of scope** for v1 (fixed five-image recipe).

## Generation constraints

- Images **only** via Cursor native `GenerateImage`.
- **One call per image**; filename stems use **axis slots** (`lowest` … `highest`), not `step-NN`.
- Constants: [locked #8](#8--constant-locks-locked).
- Failures: [locked #9](#9--failures-locked).

## Artifacts

- **v1 (locked):** five image paths + chosen **Grade** recorded in **chat** only; on Cloud Agent, copy display paths to `/opt/cursor/artifacts/` when needed. No `runs/` folder in v1.

## Marketplace

Separate listing with this repo URL. Agensi packaging/layout: deferred until all three skills ship ([#10 resolved](#open-questions-still-open)).

## Skill document

[.cursor/skills/gradual-building/SKILL.md](../.cursor/skills/gradual-building/SKILL.md) — workflow checklist aligned with this spec.

---

## CLI decision (locked)

**Yaakov (2026-12-27): v1 ships without an `npm` CLI** — no `package.json`, no `src/`, no `runs/` bookkeeping. The skill passes image paths grade-to-grade via the agent and the checklist in `SKILL.md`.

A CLI is **not** required for the recipe; it would only add persistence, validation, and handoff ergonomics. We explicitly deferred it for v1.

### How v1 works (skill-only)

SKILL provides the grade checklist, lever map, and ref rules. The agent stores paths in the turn, presents Grades 1–5, records the user’s choice in chat.

| Pros (why we chose this) | Cons (accepted for v1) |
|--------------------------|-------------------------|
| No Node/npm for users or marketplace | Agent may confuse gen IDs vs Grades vs slots |
| Fastest path to a working skill | No standard on-disk pick / manifest |
| Recipe can evolve in one file | Art-director chaining relies on chat context |
| Matches “pick in chat” product decision | Harder to automated-test “all five slots filled” |

### What a future CLI would have been (reference)

Illustrative only — **not in v1:**

- `init` / `record` / `refs` / `finalize` → `runs/<id>/manifest.json`, `selection.json`
- Fewer ref mix-ups; durable handoff to art-director

| Pros if we add later | Cons of adding |
|----------------------|----------------|
| Slot → path manifest; chosen Grade on disk | Maintenance, `npm install`, docs drift |
| Testable invariants | Risk of over-building vs art-director |

---

## Post-ship: CLI devil’s advocate review

**Mandatory after v1 is “done”** (SKILL exercised on real runs, docs merged, marketplace path clear—or when Yaakov asks): the **Coding agent** runs a **strong devil’s advocate** session and reports whether we should add a thin CLI.

The agent must **argue for adding a CLI**, not defend the current choice. Yaakov decides whether to open a follow-up.

### Evidence to gather

- Real runs: wrong refs, swapped slots, wrong Grade map, incomplete five images.
- Handoff pain to art-director (user repeating paths/grades).
- Users asking to “save” or “resume” a ladder.
- Marketplace / Agensi needing a standard `runs/` layout.

### Devil’s advocate prompts (use these)

1. **Reliability:** How many failures came from the agent holding paths in chat instead of a manifest? Would `record` after each `GenerateImage` have prevented them?
2. **IDs:** Did anyone confuse generation image 4 with Grade 4? Would fixed slot files make that impossible?
3. **Handoff:** Would `selection.json` (Grade, path to chosen slot, axis, subject) have saved a full re-explain to art-director?
4. **Support:** Can we debug user issues without a run folder? Is chat-only a support dead end?
5. **Parity:** Art-director users already run `npm run art`; are we forcing two ergonomics in one “suite”?
6. **Testing:** Without `npm run check`, can we regression-test the recipe when SKILL edits land?

### Output

Short write-up: **recommend CLI / keep skill-only / hybrid** (e.g. optional CLI), with concrete incidents or “none observed.” File in repo or Project `internal/` per process; link from a GitHub issue if we open one.

---

## Locked guides (#8, #9, #12)

Behavior is specified in [SKILL.md](../.cursor/skills/gradual-building/SKILL.md) and the [generation recipe](#generation-recipe-locked-2026-12-29). Below: locked decisions plus historical option notes.

### #8 — Constant locks (locked)

**Yaakov (2026-12-27):** Use the **standard default** below for asset-like `SUBJECT`s. If the user clearly wants **only one facet** to move on the axis, ask what must not change and record **`CONSTANTS`** in chat before **grade 1**.

**Standard default (asset-like icons, characters, props):**

- Same **subject identity** and **framing** across all five images.
- **Plain light-gray background**, full asset in frame with some padding, **no text** in the image.
- Only **`AXIS`** (and its intensity) changes between slots unless the user opted into narrower constants.

**User-declared:** When the user says e.g. “only scarier **expression**” or “same sword silhouette”, confirm `CONSTANTS` explicitly (pose, camera, background, etc.) and hold them in every `GenerateImage` description.

State the chosen constants in chat **before** grade 1 so the user can correct them.

---

### #8 — Constant locks (reference — options considered)

**Why it matters:** The ladder is one **axis** (e.g. scarier). If pose, camera, or background drift, you are comparing apples to oranges and Grades become meaningless.

**Spectrum:**

| Approach | What the SKILL says | Upside | Downside |
|----------|---------------------|--------|----------|
| **A. Minimal** | “Keep subject identity stable”; no fixed list | Flexible for icons, scenes, characters | Model drifts; uneven ladders |
| **B. Standard (art-director-adjacent)** | Same subject & framing; **plain light-gray background**; full asset in frame with padding; **no text** | Comparable steps; matches art-director habits | Wrong for “scene gets scarier” if background must change |
| **C. Strict checklist** | B + locked **pose** and **camera angle** unless user overrides | Best comparability for game assets | Fights user intent (“only the expression changes”) |
| **D. User-declared constants** | Agent asks: “What must **not** change?” once; writes `CONSTANTS` in brief | Respects intent | Extra question; user may not know |

**Typical failures without locks:** step `high` zooms in; `low` changes outfit; background swaps from gray to black — user picks a Grade for the wrong reason.

---

### #9 — Failures (locked)

**Yaakov (2026-12-27):** If something goes wrong, **stop** the workflow (no automatic retry loops, no silent continuation after a failed or collapsed step).

1. Give a **clear, short** notice: **what** failed and **when** (grade + axis slot + generation image if helpful).
2. Say whether a **partial result** exists.
3. If any images were produced, **present** them (paths/thumbnails), labeled by slot and Grade where known.
4. Do **not** continue to later grades that depend on the missing/failed step unless the user explicitly asks to retry or continue.

---

### #9 — Failed or uneven steps (history — superseded 3-phase recipe)

*Written for an old anchor + interpolation workflow; v1 uses the [sequential ladder](#generation-recipe-locked-2026-12-29) instead.*

**Why it mattered then:** One bad `GenerateImage` could break mid-interpolation. Uneven quality still lets the user pick, but misleads calibration.

**Scenarios:**

1. **Tool error / empty result** — no path to pass forward.
2. **Wrong axis** — image is higher than it should be vs neighbors.
3. **Constants violated** — pose/background drifted but gen “succeeded”.

**Options:**

| Policy | Behavior | Pros | Cons |
|--------|----------|------|------|
| **Retry one slot** | Same phase/slot, up to **N** attempts (e.g. 2); then ask user | Cheap; doesn’t discard good images | May still get uneven ladder |
| **Redo dependent branch** | If `mid-high` fails, redo `high` then `mid-high` | Fixes broken refs | More generations |
| **Redo from mid** | If phase 2/3 unusable, regenerate from `mid` anchor | Clean slate | Expensive |
| **Best-effort** | Show what we have; warn which Grade is suspect | Always finishes | Poor UX for picking |
| **User gate** | After each grade (or on failure), show preview; user says continue / retry | Control | Slower |

---

### #12 — Elaboration (locked)

**Yaakov (2026-12-28, updated for #15): Hybrid**

1. **Master brief (once, in chat before grade 1):** `SUBJECT`, `AXIS`, `CONSTANTS`, what **grade 1** and **grade 5** mean on the axis, and **four internal lever names** (L1–L4). User can correct before any image generates.
2. **Per-grade intent (each `GenerateImage`):** slot name, grade N of 5, match previous image + **CONSTANTS**, **name the lever(s)** for this step and the **concrete visual change** (see [lever table](#per-grade-generation-no-interpolation)). Show full prompts when the user calibrates or asks.

Not the same as **extra prompt thinking** (~10 global approaches); ladder-only unless the user asks for that skill.

---

### #13 — Three hidden levers (history)

**Yaakov (2026-12-29):** Three internal levers with hidden anchor pairing — **superseded** by [#14](#14--single-run-contact-sheet-alternate) (default briefly) then [#15](#15--sequential-gradual-ladder-locked) (current). Kept as a one-line record only; do not implement.

---

### #14 — Single-run contact sheet (alternate)

**Yaakov (2026-12-29):** Optional preview — one `GenerateImage`, five panels left→right. Was the default recipe on 2026-12-29 until [#15](#15--sequential-gradual-ladder-locked); **now alternate only** (see [generation recipe](#generation-recipe-locked-2026-12-29)).

### #15 — Sequential gradual ladder (locked)

**Yaakov (2026-12-30):** Five chained images; four levers; **double bump** grades 2 and 5; noticeable delta per step. Canonical samples: `samples/smoke-goblin-evil-gradual-v1/`.

---

## Open questions still open

_None blocking gradual-building v1 implementation._

**Deferred / resolved:**

| # | Resolution |
|---|------------|
| **6** | Ladder UX: **Grades 1–5** low→high; fixed recipe above (not user-chosen gen order). |
| **4b** | **No CLI for v1** (2026-12-27); [post-ship devil’s advocate review](#post-ship-cli-devils-advocate-review) before any CLI work. |
| **8** | **Constants** — standard asset defaults + user-declared when one facet moves; state in chat before grade 1 (2026-12-27). |
| **9** | **Failures** — stop; short what/when notice; present partial results if any (2026-12-27). |
| **10** | **Agensi / marketplace layout** — decide when **all three** skills are finished (deferred, not blocking v1). |
| **11** | Cloud push access — granted 2026-12-25. |
| **12** | **Elaboration** — **hybrid** master brief + per-slot intent (2026-12-28). |
| **13** | **Three hidden levers** — superseded by #15 (history). |
| **14** | **Contact sheet** — was default 2026-12-29; now alternate only. |
| **15** | **Sequential gradual ladder** + four levers + G2/G5 double bump (2026-12-30). |

---

## References

- Sibling skill: [AI-Art-Director `SKILL.md`](https://github.com/yaakovb/AI-Art-Director/blob/main/.cursor/skills/art-director/SKILL.md)