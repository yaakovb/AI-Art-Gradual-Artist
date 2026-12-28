# AI Art Gradual Artist

**Repository:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Status:** v1 skill-only workflow; production `SKILL.md` + smoke samples ship via PR. **No CLI.** Agensi deferred until all three skills ship.

When a style or mood word is fuzzy (“scary,” “more cartoonish,” “less crayon-like”), this Cursor skill produces **five linked images** on one axis so you can **pick a Grade (1–5)** that matches what you meant—not five copies of the same prompt.

The workflow uses a **middle anchor**, then **parallel** higher/lower branches, then **interpolations** (see [generation recipe](docs/DESIGN.md#generation-recipe-locked)).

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
| Images | **Five** separate `GenerateImage` calls with **reference chaining** |
| Workflow | **3 phases** — mid anchor → parallel high/low → parallel interpolations ([details](docs/DESIGN.md)) |
| Labels | **Grade 1–5** (low→high); filenames `low` … `high` |
| `REF` | **Optional** |
| After pick | **Chat** until optional CLI |
| `npm` CLI | **None for v1** — [skill-only](docs/DESIGN.md#cli-decision-locked); [devil’s advocate review](docs/DESIGN.md#post-ship-cli-devils-advocate-review) after ship |

## Repository layout

```
.cursor/skills/gradual-building/SKILL.md   # Agent workflow
docs/DESIGN.md                              # Spec, recipe, CLI tradeoffs
```

## Usage (future)

> Run the gradual-building skill with SUBJECT "a sword icon", AXIS "scary", …

See `docs/DESIGN.md` for inputs, the Grade map, and skill-only vs CLI.

## Development

No `npm` / `src/` for v1. Smoke ladder: [samples/smoke-test.md](samples/smoke-test.md). After v1 is exercised, see DESIGN **post-ship CLI devil’s advocate review**.

## License

TBD (align with sibling marketplace repos at publish time).