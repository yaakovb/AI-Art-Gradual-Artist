# Gradual building — design specification

**Version:** docs draft (2026-12-25)  
**Repo:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Implementation:** blocked until [open questions still open](#open-questions-still-open) are answered. Product fork decisions below are **locked**.

---

## Problem

You often know *roughly* what you want (“scary,” “more cartoonish,” “less crayon-like”) but cannot nail the adjective in words. A **single** generated image forces prompt guessing instead of **choosing a level** on a continuum.

## Goal

When a descriptor is fuzzy, the skill produces a **graded series** along one explicit dimension. The user picks the step that matches their intent. That choice may optionally inform a later art-director run; gradual building can also end after selection.

## Scope

- **Any adjective or style axis** (scary ↔ mild, cute ↔ serious, cartoonish ↔ crayon-like, ornate ↔ minimal, etc.).
- The skill states the **axis** and **endpoints** in the brief before generating.
- **Series length:** default **5** steps (user may override `STEPS` when product allows).
- **Chaining:** optional. Mentions of [AI Art Director](https://github.com/yaakovb/AI-Art-Director) are **suggestions only**, not a fixed pipeline.

## Non-goals (this skill)

- Multi-axis grids in one run (e.g. scary × cute) unless explicitly scoped later.
- Automatic critique / approval loops (art-director owns that).
- Replacing “extra prompt thinking” (explore ~10 approaches before any image).
- **Single composite grid/sheet** delivery (decision: separate images only).

---

## Confirmed decisions (Yaakov, 2026-12-24)

| # | Topic | Decision |
|---|--------|----------|
| 1 | **Delivery format** | **Five separate** `GenerateImage` calls → five files (e.g. `step-01.jpg` … `step-05.jpg`). Not one composite grid. |
| 2 | **Default series length** | **5** |
| 3 | **GitHub repo** | **yaakovb/AI-Art-Gradual-Artist** |
| 4 | **`npm` CLI** | **Decide later** — implementation may start skill-only; CLI for `runs/` bookkeeping is optional follow-up. |
| 5 | **`REF`** | **Optional** — use when style-locked ladders need a reference; skill works without `reference_image_paths`. |
| 7 | **After user picks a step** | **Defer with CLI** — persist selection JSON on disk only if/when a CLI is added; until then, chat acknowledgment. |

---

## Agent workflow (high level)

1. **Clarify inputs** — subject, axis, optional reference, aspect ratio, step count (default 5).
2. **Define the ladder** — axis endpoints, step 1 = low pole → step N = high pole, and what stays constant.
3. **Generate the series** — **N separate** `GenerateImage` calls with monotonic axis progression.
4. **Present results** — show all steps in chat with labels (step index + axis position).
5. **User selection** — user picks step *k*; confirm in chat; on-disk JSON **deferred** until `npm` CLI decision.
6. **Optional follow-on** — *suggested:* art-director with refined `DESC`; user may decline.

```mermaid
flowchart LR
  inputs[Inputs: subject, axis, REF?]
  ladder[Define 1..N ladder]
  gen[N x GenerateImage]
  pick[User picks step]
  optional[Optional: art-director]
  inputs --> ladder --> gen --> pick
  pick -.-> optional
```

## Inputs

| Input | Required | Notes |
|-------|----------|--------|
| `SUBJECT` | yes | What to depict (e.g. “a sword icon”, “the knight from REF”). |
| `AXIS` | yes | The fuzzy dimension (e.g. “scary”, “cartoonish vs crayon”). |
| `REF` | optional | When set, pass to `GenerateImage` as `reference_image_paths` to lock style/identity. |
| `ASPECT` | default `1:1` | `1:1`, `4:3`, `3:4`, `16:9`, `9:16` (align with art-director). |
| `STEPS` | default `5` | Confirmed default; override behavior TBD in SKILL. |
| `LOW_LABEL` / `HIGH_LABEL` | optional | Endpoint names (e.g. “gentle” / “terrifying”). Agent may infer. |

## Generation constraints

- Images **only** via Cursor native `GenerateImage`.
- **One call per step**; filenames under a run folder e.g. `step-01` … `step-N` (extension per tool output, often `.jpg`).
- Each prompt varies **primarily on `AXIS`**; hold pose, framing, subject identity, and background as constant as the model allows (how strict — see open questions).
- Failed generation: retry policy TBD (single step vs whole series).

## Artifacts (future)

- **Skill-only path:** images + selection noted in chat; copy display paths to `/opt/cursor/artifacts/` on Cloud Agent as needed.
- **If CLI is added later:** consider `runs/<runId>/`, `history.json`, `summary.md` mirroring art-director conventions.

## Marketplace

Separate Agensi listing with this repo URL. Packaging rules at publish time TBD.

## Skill document

[.cursor/skills/gradual-building/SKILL.md](../.cursor/skills/gradual-building/SKILL.md) — outline until implementation.

---

## Open questions still open

**Do not implement behavior beyond docs until these are answered in the Coding agent chat** (unless Yaakov says to proceed with stated defaults).

| # | Question |
|---|----------|
| 6 | **Ladder direction:** always low→high in step order, or user chooses polarity per run? |
| 8 | **Constant locks:** mandatory checklist in SKILL (pose, camera, plain background) vs minimal guidance? |
| 9 | **Failed / uneven steps:** retry one step, regenerate all, or best-effort? |
| 10 | **Agensi:** required repo layout beyond `.cursor/skills/` + README? |
| 4b | **`npm` CLI:** skill-only first vs CLI before first marketplace drop; if CLI, schema for persisting picked step. |

### Engineering

| # | Issue |
|---|--------|
| 11 | **Cloud push access:** Repo exists; grant `github.com/yaakovb/AI-Art-Gradual-Artist` on the Project Cloud environment (alongside `ai-art-director`) so the agent token can push. |

---

## References

- Project ideas (Idea 1): Cursor Project store `docs/other-skill-ideas.md`
- Workflow tone: [AI-Art-Director `SKILL.md`](https://github.com/yaakovb/AI-Art-Director/blob/main/.cursor/skills/art-director/SKILL.md)