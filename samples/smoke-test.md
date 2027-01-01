# Smoke test record — evil goblin fighter

**Date:** 2026-12-30 (Asia/Jerusalem)  
**Recipe:** Sequential gradual ladder; double bump grades 2 and 5; no `REF`

## Inputs

| Field | Value |
|-------|--------|
| `SUBJECT` | Goblin fighter, full body, game character |
| `AXIS` | Evil / menace |
| `ASPECT` | `1:1` |
| `runId` | `smoke-goblin-evil-gradual-v1` |

## CONSTANTS

Same goblin identity and framing; **plain dark-gray background** (user lock for this smoke run — skill default is light-gray); full character in frame; no text. Only evil intensity changes between grades.

## Lever map

| Grade | Step |
|-------|------|
| 1 | All levers minimum |
| 2 | **Double:** face menace + gear nastiness |
| 3 | **Single:** sickly lighting |
| 4 | **Single:** body corruption |
| 5 | **Double:** sickly lighting + body corruption to **maximum** |

## Known deviations (model drift)

The images are usable for calibration but **do not perfectly honor CONSTANTS**:

| Grade | Issue |
|-------|--------|
| 3 (`mid`) | Background shifts to black with green fog (not plain dark-gray). |
| 4–5 (`high`, `highest`) | Pose moves toward a crouch; feet/weapon partially cropped vs grade 1. |
| 5 (`highest`) | Green fog from grade 3 is reduced or absent. |

**Sickly lighting** was an explicit lever from grade 3 onward, so some background/atmosphere change was intentional; pose/crop drift was not.

## Prompts (abbreviated)

**Grade 1 — `lowest`:** Full-body goblin fighter, game character, neutral stance, plain dark-gray background. Evil/menace at minimum: friendly-ish goblin face, clean simple gear, even lighting, healthy skin. Grade 1 of 5.

**Grade 2 — `low`:** Match grade 1 composition and background. **DOUBLE BUMP:** face menace — crueler expression, sharper brows; gear nastiness — spiked knuckles, stained blade. Obvious step up in evil. Grade 2 of 5.

**Grade 3 — `mid`:** Match reference. **Single lever — sickly lighting:** green-tinted sickly light, darker mood (large visible change). Face/gear hold grade 2. Grade 3 of 5.

**Grade 4 — `high`:** Match reference identity. **Single lever — body corruption:** warts, veins, twisted posture hints. Earlier levers hold. Grade 4 of 5.

**Grade 5 — `highest`:** Match reference. **DOUBLE BUMP to max:** sickly lighting and body corruption at extreme — maximally evil goblin. Grade 5 of 5.

## Result

| Grade | Slot | File |
|-------|------|------|
| 1 | `lowest` | `smoke-goblin-evil-gradual-v1/smoke-goblin-evil-gradual-v1-lowest.jpg` |
| 2 | `low` | `…-low.jpg` |
| 3 | `mid` | `…-mid.jpg` |
| 4 | `high` | `…-high.jpg` |
| 5 | `highest` | `…-highest.jpg` |

**Pick:** _(not recorded — smoke run for recipe validation)_