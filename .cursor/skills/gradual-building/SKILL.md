---
name: gradual-building
description: Produces a graded series of separate images along one fuzzy style axis (default five steps, e.g. least-to-most scary) so the user can pick the level they meant. Use when a mood or adjective is hard to phrase in a single prompt. Optional follow-on to art-director is suggested only, not required.
---

# Gradual Building

> **DRAFT OUTLINE — not for production use.**  
> Remaining ambiguities: [docs/DESIGN.md](../../../docs/DESIGN.md#open-questions-still-open).  
> **Locked:** separate `GenerateImage` per step (default 5); repo [AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist).

You help the user **pick the right level** on one fuzzy style or mood axis (e.g. how scary) by generating a **graded set of images** along that dimension, then asking which image matches what they meant.

## Hard rules (intended)

- Generate images only with the native `GenerateImage` tool. Never call OpenAI or any other image or vision API.
- **One image per step** — no single composite grid/sheet for the series.
- Vary **one axis at a time**; keep subject identity, pose, and framing as stable as the brief requires.
- Do **not** assume art-director or extra-prompt-thinking unless the user asks.

## Inputs

Ask only for what is missing:

- `SUBJECT`: what to depict (required).
- `AXIS`: the fuzzy dimension (required).
- `REF`: reference image path (optional; use when style or identity should match a reference).
- `STEPS`: number of grades (default **5**).
- `ASPECT`: `1:1` | `4:3` | `3:4` | `16:9` | `9:16` (default `1:1`).
- `LOW_LABEL` / `HIGH_LABEL`: optional endpoint names for step 1 and step N.

## Workflow (placeholder checklist)

```
- [ ] Confirm axis, endpoints (step 1 = low, step N = high), and constants across steps
- [ ] (TBD) Init run folder — depends on future CLI decision
- [ ] For each step 1..N: GenerateImage → save as step-NN
- [ ] Present all steps in chat with labels
- [ ] Record user's chosen step in chat (on-disk JSON deferred until CLI decision)
- [ ] (Optional suggestion) Offer art-director with refined DESC
```

### 1. Define the ladder

State `AXIS`, step count (default 5), endpoint labels, and what must stay fixed before the first generation.

### 2. Generate the series (separate images)

For each step `i` from 1 to `STEPS`:

- Compose a prompt that moves monotonically along `AXIS` from low to high.
- Call `GenerateImage` with `description`, optional `reference_image_paths`, `aspect_ratio`, and `filename` such as `<runId>-step-0i.jpg`.
- Use the path the tool returns (extension may differ from requested).

*Retry / failure policy TBD.*

### 3. Present and select

Show every step with its index and axis position. Ask which step matches their intent.

### 4. Optional follow-on

If the user wants critique loops, **suggest** [art-director](https://github.com/yaakovb/AI-Art-Director) with refined `DESC` and the same `REF` if any. Do not start without explicit request.

## Reporting

Summarize inputs, show all step images in chat (artifacts paths on Cloud Agent when needed), and state the chosen step.

---

See [docs/DESIGN.md](../../../docs/DESIGN.md) for the full specification.