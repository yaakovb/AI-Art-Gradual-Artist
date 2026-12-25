# AI Art Gradual Artist

**Repository:** [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist)  
**Status:** Documentation phase — implementation blocked on remaining [open questions](docs/DESIGN.md#open-questions-still-open) and optional CLI decision.

When a style or mood word is fuzzy (“scary,” “more cartoonish,” “less crayon-like”), this Cursor skill produces a **graded series** along that axis so you can **pick the step** that matches what you meant—instead of guessing a single prompt.

Example: five swords from **least scary → most scary**, each as its own generated image.

## Relationship to other skills

Skills are **optional to chain**. This skill works **standalone** (generate ladder → you pick a step → done). For a polished asset with critique loops afterward, you may **suggest** [AI Art Director](https://github.com/yaakovb/AI-Art-Director) as a follow-on—that is not required.

| Skill | Repo |
|-------|------|
| Art director (generate → critique loop) | [yaakovb/AI-Art-Director](https://github.com/yaakovb/AI-Art-Director) |
| **Gradual building** (this repo) | [yaakovb/AI-Art-Gradual-Artist](https://github.com/yaakovb/AI-Art-Gradual-Artist) |
| Extra prompt thinking | *separate repo TBD* |

## Confirmed product decisions (2026-12-24)

| Topic | Decision |
|-------|----------|
| Delivery | **Five separate** `GenerateImage` outputs (`step-01` … `step-05` by default) |
| Default series length | **5** steps |
| `npm` CLI | **Decide later** (skill may ship first; CLI optional) |
| Repo | **yaakovb/AI-Art-Gradual-Artist** |
| `REF` | **Optional** reference image for style-locked ladders |
| After pick | **Chat for now** — on-disk JSON when/if CLI is added |

## Repository layout (planned)

```
.cursor/skills/gradual-building/SKILL.md   # Agent workflow (outline until implementation)
docs/DESIGN.md                              # Design spec + remaining open questions
runs/<runId>/                               # (future) if/when a CLI is added
```

During docs-only phase, **`SKILL.md` is an outline**, not full executable behavior.

## Usage (future)

In Cursor Agent chat, after implementation:

> Run the gradual-building skill with SUBJECT "a sword icon", AXIS "scary", …

See `docs/DESIGN.md` for inputs and workflow.

## Development

No `npm` scripts yet. Implementation starts after remaining open questions are answered in the Coding thread.

## License

TBD (align with sibling marketplace repos at publish time).