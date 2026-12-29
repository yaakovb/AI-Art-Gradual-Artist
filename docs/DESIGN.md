# Gradual building — design specification

**Version:** docs draft (2026-12-29)  
**Repo:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Implementation:** v1 spec locked in **Confirmed decisions** (chat through 2026-12-28). Agensi layout waits until all three skills ship ([#10](#open-questions-still-open)).

---

## Problem

You often know *roughly* what you want (“scary,” “more cartoonish,” “less crayon-like”) but cannot nail the adjective in words. A **single** generated image forces prompt guessing instead of **choosing a level** on a continuum.

## Goal

When a descriptor is fuzzy, the skill produces a **graded set of five images** along one explicit dimension using a **fixed two-phase recipe** (**two anchors** + **one interpolation** + **two extrapolations**), with reference chaining—not five independent copies of the same prompt. The user **picks a Grade (1–5)** that matches their intent. That choice may optionally inform a later art-director run; gradual building can also end after selection.

## Scope

- **Any adjective or style axis** (scary ↔ mild, cute ↔ serious, cartoonish ↔ crayon-like, ornate ↔ minimal, etc.).
- The skill states the **axis** before generating.
- **Series length:** **5** images (fixed for v1).
- **Chaining:** optional. Mentions of [AI Art Director](https://github.com/yaakovb/AI-Art-Director) are **suggestions only**, not a fixed pipeline.

## Non-goals (this skill)

- Multi-axis grids in one run (e.g. scary × cute) unless explicitly scoped later.
- Automatic critique / approval loops (art-director owns that).
- Replacing “extra prompt thinking” (explore ~10 approaches before any image).
- **Five separate full-res files** in the first pass (v1 delivers one **contact sheet**; optional hero regen after pick).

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

### Workflow, labels, and files (chat, 2026-12-25–27)

| Topic | Decision |
|-------|----------|
| **Workflow** | **Single-run recipe:** one `GenerateImage` → **five-panel contact sheet** (Grades 1→5 left→right); see [Generation recipe](#generation-recipe-locked). |
| **Elaboration (#12)** | **Hybrid** — master brief before phase 1; **slot intent** on each `GenerateImage` ([locked](#12--elaboration-locked)). |
| **Anchors** | **Two** on-axis anchors at grades **2** and **4** (`low`, `high`); **one** interpolation (`mid`); extrapolate **lowest** / **highest**. |
| **User-facing labels** | **Grade 1–5** = axis low → high. **Filename stems** match slots: `lowest`, `low`, `mid`, `high`, `highest`. |
| **Parallelism** | **One `GenerateImage` per worker.** Local: **subagents** (2 in phase 1, 3 in phase 2). Cloud: **multiple workers** or **sequential** — never multiple generations in one agent turn. |
| **src / handoff** | **No `src/` for v1** — paths and brief pass through the agent + SKILL only. |
| **Constants (#8)** | **Standard defaults** for asset-like subjects; **user-declared** when only one facet should move — see [locked #8](#8--constant-locks-locked). |
| **Failures (#9)** | **Stop** on error; short notice (what/when); present **partial** results if any — see [locked #9](#9--failures-locked). |
| **Axis levers (#13)** | **Superseded** (2026-12-29) — single-run sheet; no levers. Prior text kept for history below. |

---

## Grades and axis slots

**Grade number = position on axis.** Filename stem = slot name (no `step-NN`).

| Grade | Slot (filename) | Phase |
|-------|-----------------|--------|
| **1** | `lowest` | 2 — extrapolate below anchor `low` |
| **2** | `low` | **1 — anchor** |
| **3** | `mid` | 2 — **only interpolation** (between `low` and `high`) |
| **4** | `high` | **1 — anchor** |
| **5** | `highest` | 2 — extrapolate above anchor `high` |

```
axis:  lowest ─── low ─── mid ─── high ─── highest
Grade:    1        2       3       4        5
```

Present **Grades 1→5** in this order.

---

## Generation recipe (locked, 2026-12-29)

**Five sequential `GenerateImage` calls** — no interpolation, no contact sheet by default. **Grade 1** is generated alone; grades **2–5** each use **only the immediately previous grade** as `reference_image_paths`. **No** “more scary” without naming the **one lever** that jumps this step.

```mermaid
flowchart LR
  G1[Grade 1 lowest]
  G2[Grade 2 + lever]
  G3[Grade 3 + lever]
  G4[Grade 4 + lever]
  G5[Grade 5 + lever]
  G1 --> G2 --> G3 --> G4 --> G5
```

### Setup

1. Clarify `SUBJECT`, `AXIS`, optional `REF`, `ASPECT`, optional `LOW_LABEL` / `HIGH_LABEL`.
2. Post **`CONSTANTS`** and **master brief** in chat.
3. Pick **four high-impact levers** for this `AXIS` (internal names); assign **one lever per step** for grades 2–5. Grade 1 sets all levers at minimum.
4. Choose **`runId`**; filenames **`<runId>-lowest.jpg`** … **`<runId>-highest.jpg`**.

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
| 5 | **L3 + L4** or **L4 + compound** (double bump — land the top) |

Grades **3–4** use **one** lever only (no double bump). Double bump applies **only** to grades **2** and **5**.

Each prompt for grades **2–5** must:

1. Repeat **CONSTANTS** and “match reference composition / identity.”
2. Name the lever(s) for this step (one or two per table above).
3. Include **noticeability**: **obvious at a glance** vs reference — not a subtle tweak. Exaggerate **only** the lever(s) named for this step.
4. **Not** ask for a generic increase on the adjective alone.

**Show prompts:** When the user is calibrating (or asks), present **label + full prompt + image** after each grade.

### Ladder separation check

After each grade (or before present), **Read** against the previous image. If the new grade is **barely or not distinguishable** on `AXIS`, **stop** ([#9](#9--failures-locked)), report the pair, and wait — do not silently continue the chain.

### After all five

1. Present **Grades 1–5** (paths or thumbnails).
2. User picks a **Grade**; confirm in **chat**.

### Alternate: contact sheet ([#14](#14--single-run-contact-sheet-alternate))

Optional one-shot five-panel preview when the user asks; not the default ladder.

### Deprecated (smoke history only)

Two-phase anchor chaining, hidden three-lever anchors ([#13](#13--three-levers-superseded)), and mid interpolation — history only.

---

## Agent workflow (summary)

1. Clarify inputs → elaborate brief.  
2. Run [generation recipe](#generation-recipe-locked).  
3. Present **Grades 1–5**.  
4. Record pick in chat (CLI persistence TBD).  
5. Optional art-director suggestion.

---

## Inputs

| Input | Required | Notes |
|-------|----------|--------|
| `SUBJECT` | yes | What to depict (e.g. “a sword icon”, “the knight from REF”). |
| `AXIS` | yes | The fuzzy dimension (e.g. “scary”, “cartoonish vs crayon”). |
| `REF` | optional | Pass to `GenerateImage` when style/identity should match a reference (often phase 1). |
| `ASPECT` | default `1:1` | `1:1`, `4:3`, `3:4`, `16:9`, `9:16` (align with art-director). |
| `LOW_LABEL` / `HIGH_LABEL` | optional | Endpoint words for Grades 1 and 5 in chat (filenames stay `low` / `high`). |

`STEPS` override is **out of scope** for v1 (fixed five-image recipe).

## Generation constraints

- Images **only** via Cursor native `GenerateImage`.
- **One call per image**; filename stems use **axis slots** (`low` … `high`), not `step-NN`.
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

**Yaakov (2026-12-27): v1 ships without an `npm` CLI** — no `package.json`, no `src/`, no `runs/` bookkeeping. The skill passes image paths between phases via the agent and the checklist in `SKILL.md`.

A CLI is **not** required for the recipe; it would only add persistence, validation, and handoff ergonomics. We explicitly deferred it for v1.

### How v1 works (skill-only)

SKILL provides the phase checklist, mapping table, and ref rules. The agent stores paths in the turn, presents Grades 1–5, records the user’s choice in chat.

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

## Open decisions — guides (#8, #9, #12)

Answer in the Coding chat before fleshing out production `SKILL.md` behavior beyond the locked recipe.

### #8 — Constant locks (locked)

**Yaakov (2026-12-27):** Use the **standard default** below for asset-like `SUBJECT`s. If the user clearly wants **only one facet** to move on the axis, ask what must not change and record **`CONSTANTS`** in chat before phase 1.

**Standard default (asset-like icons, characters, props):**

- Same **subject identity** and **framing** across all five images.
- **Plain light-gray background**, full asset in frame with some padding, **no text** in the image.
- Only **`AXIS`** (and its intensity) changes between slots unless the user opted into narrower constants.

**User-declared:** When the user says e.g. “only scarier **expression**” or “same sword silhouette”, confirm `CONSTANTS` explicitly (pose, camera, background, etc.) and hold them in every `GenerateImage` description.

State the chosen constants in chat **before** phase 1 so the user can correct them.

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

**Yaakov (2026-12-27):** If something goes wrong, **stop** the workflow (no automatic retry loops, no silent best-effort completion of phase 3).

1. Give a **clear, short** notice: **what** failed and **when** (phase + axis slot + generation image if helpful).
2. Say whether a **partial result** exists.
3. If any images were produced, **present** them (paths/thumbnails), labeled by slot and Grade where known.
4. Do **not** continue to later phases that depend on the missing/failed step unless the user explicitly asks to retry or continue.

---

### #9 — Failed or uneven steps (reference — options considered)

**Why it matters:** One bad `GenerateImage` breaks interpolation (phase 3 needs both endpoints). Uneven quality still lets the user pick, but misleads calibration.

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
| **User gate** | After each phase (or on failure), show preview; user says continue / retry | Control | Slower |

**Dependencies:** Phase 3 **cannot** run until phase 2 paths exist for both branches. SKILL should say: **block phase 3** until `low`, `mid`, and `high` paths are valid.

---

### #12 — Elaboration (locked)

**Yaakov (2026-12-28): Hybrid**

1. **Master brief (once, in chat before phase 1):** subject, `AXIS`, `CONSTANTS`, and what **mid / high / low / between** mean for this run. User can correct it before any image generates.
2. **Slot intent (each of five `GenerateImage` calls):** prepend 2–4 sentences to the `description` — axis slot name, how this slot relates on the axis (e.g. “between mid and high on scary”), same constants, which refs.

**Example slot line:** “Slot `mid-high`: between mid and high on scary; keep all CONSTANTS; match refs mid + high.”

Not the same as **extra prompt thinking** (~10 global approaches); ladder-only unless the user asks for that skill.

Each slot intent must reflect [three-lever](#13--three-levers-locked) positions in prose (constants + axis level), without naming levers to the user.

---

### #13 — Three levers (superseded)

**Yaakov (2026-12-29):** Before generating, the agent names **three distinct ways** the image can move on `AXIS`. **Superseded** by [#14](#14--single-run-contact-sheet-locked) — kept for history. **User does not see lever names** — they stay in orchestrator/worker reasoning and in each `GenerateImage` description as applied effects only.

**Why:** A single adjective (“scary,” “cartoony”) makes the model mix unrelated cues run to run. Fixing **which two levers define the anchors** and **which lever adds extreme punch** keeps the ladder comparable.

#### Derive once per run (internal)

1. Name three levers in one short internal line each (e.g. “lighting contrast,” “surface wear,” “silhouette sharpness”).
2. Assign the **same three** for all five slots; only **positions** change.

#### Lever positions by slot

| Slot | Grade | Lever 1 & 2 | Lever 3 |
|------|-------|-------------|---------|
| `low` | 2 | **Low** | **Neutral** (not used to define the anchor) |
| `high` | 4 | **High** | **Neutral** |
| `lowest` | 1 | **Farther low** (beyond `low`) | **Low** — extra punch on the low side |
| `highest` | 5 | **Farther high** (beyond `high`) | **High** — extra punch on the high side |
| `mid` | 3 | **Middle** — pull back from both anchors | **Middle** — same |

**Pairing:** Use the **same** two levers on `low`/`high` and on `lowest`/`highest` (only intensity changes). The **third** lever is the one that stays neutral on anchors and carries extremes + mid rebalance.

Refs ([phase 2](#phase-2--lowest-mid-highest-grades-1-3-5)) still apply; levers shape **wording** inside each description.

#### Internal examples (do not paste lever names to user)

**Sword icon · `AXIS` scary · CONSTANTS locked**

| Lever (internal) | Low end | High end |
|------------------|---------|----------|
| Lighting & atmosphere | Flat, even studio light | Heavy shadow, cold grade, vignette |
| Blade wear story | Clean steel | Rust, stains, violent history |
| Line energy | Soft, ceremonial edges | Angular, predatory silhouette details |

**Gym portrait · `AXIS` cartoony · CONSTANTS locked**

| Lever (internal) | Low end | High end |
|------------------|---------|----------|
| Outline / cel | Barely outlined | Bold ink, flat color blocks |
| Face simplification | Photo-like features | Toon ratios, minimal texture |
| Render family | Semi-real illustration | Graphic animation still |

---

### #14 — Single-run contact sheet (locked)

**Yaakov (2026-12-29):** One `GenerateImage`, five panels in one file, Grades **1→5** left→right. Same **CONSTANTS** in every panel; only **`AXIS`** intensity changes. **No levers**, no anchor phases. User picks a **Grade** by panel; optional later hero gen at full resolution.

Smoke examples: `smoke-sword-scary-single-v2-sheet.jpg`, `smoke-wife-cartoon-single-v2-sheet.jpg` (project media).

---

## Open questions still open

_None blocking gradual-building v1 implementation._

**Deferred / resolved:**

| # | Resolution |
|---|------------|
| **6** | Ladder UX: **Grades 1–5** low→high; fixed recipe above (not user-chosen gen order). |
| **4b** | **No CLI for v1** (2026-12-27); [post-ship devil’s advocate review](#post-ship-cli-devils-advocate-review) before any CLI work. |
| **8** | **Constants** — standard asset defaults + user-declared when one facet moves; state in chat before phase 1 (2026-12-27). |
| **9** | **Failures** — stop; short what/when notice; present partial results if any (2026-12-27). |
| **10** | **Agensi / marketplace layout** — decide when **all three** skills are finished (deferred, not blocking v1). |
| **11** | Cloud push access — granted 2026-12-25. |
| **12** | **Elaboration** — **hybrid** master brief + per-slot intent (2026-12-28). |
| **13** | **Three levers** — tried 2026-12-29; **superseded** by single contact sheet (no levers). |
| **14** | **Single-run contact sheet** — one `GenerateImage`, five panels = Grades 1–5 (2026-12-29). |

---

## References

- Project ideas (Idea 1): Cursor Project store `docs/other-skill-ideas.md`
- Workflow tone: [AI-Art-Director `SKILL.md`](https://github.com/yaakovb/AI-Art-Director/blob/main/.cursor/skills/art-director/SKILL.md)