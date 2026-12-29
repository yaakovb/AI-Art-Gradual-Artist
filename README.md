# AI Art Gradual Artist

**Repository:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Status:** v1 skill-only workflow; production `SKILL.md` + smoke samples ship via PR. **No CLI.** Agensi deferred until all three skills ship.

When a style or mood word is fuzzy (“scary,” “more cartoonish,” “more low-poly”), this Cursor skill produces **five linked images** on one axis so you can **pick a Grade (1–5)** that matches what you meant.

The workflow is a **sequential gradual ladder**: grade 1, then each next step references only the previous image and bumps named **levers** (see [generation recipe](docs/DESIGN.md#generation-recipe-locked-2026-12-29)).

## Relationship to other skills

Skills are **optional to chain**. Standalone: run gradual building → pick a Grade → done. You may **suggest** [AI Art Director](https://github.com/yaakovb/AI-Art-Director) afterward; that is not required.

| Skill | Repo |
|-------|------|
| Art director (generate → critique loop) | [yaakovb/AI-Art-Director](https://github.com/yaakovb/AI-Art-Director) |
| **Gradual building** (this repo) | [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist) |
| Extra prompt thinking | *separate repo TBD* |

## Confirmed decisions (summary)

| Topic | Decision |
|-------|----------|
| Images | **Five** sequential `GenerateImage` calls (chain grade → grade) |
| Workflow | Gradual ladder + lever map; double bump on grades 2 and 5 ([details](docs/DESIGN.md)) |
| Labels | **Grade 1–5** (low→high); filenames `low` … `high` |
| `REF` | **Optional** |
| After pick | **Chat** until optional CLI |
| `npm` CLI | **None for v1** — [skill-only](docs/DESIGN.md#cli-decision-locked); [devil’s advocate review](docs/DESIGN.md#post-ship-cli-devils-advocate-review) after ship |

## Repository layout

```
.cursor/skills/gradual-building/SKILL.md   # Agent workflow
docs/DESIGN.md                              # Spec, recipe, CLI tradeoffs
samples/smoke-bull-polygon-gradual-v1/      # Canonical example images
```

## Usage (future)

> Run the gradual-building skill with SUBJECT "polygon style bull", AXIS "low-poly stylization", …

See `docs/DESIGN.md` for inputs, the Grade map, and skill-only vs CLI.

## Development

No `npm` / `src/` for v1. Smoke ladder: [samples/smoke-test.md](samples/smoke-test.md). After v1 is exercised, see DESIGN **post-ship CLI devil’s advocate review**.

## License

TBD (align with sibling marketplace repos at publish time).