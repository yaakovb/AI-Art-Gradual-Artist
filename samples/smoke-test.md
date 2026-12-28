# Smoke test record

**Date:** 2026-12-28 (Asia/Jerusalem)  
**Agent:** Cloud Coding worker (gradual-building v1)  
**Recipe:** DESIGN 3-phase ladder, hybrid elaboration, no `REF`

## Inputs

| Field | Value |
|-------|--------|
| `SUBJECT` | Cartoon game-style sword icon, simple silhouette, side view |
| `AXIS` | scary |
| `ASPECT` | `1:1` |
| `runId` | `smoke-sword-scary` |

## CONSTANTS (default asset-like)

Same sword silhouette and framing; plain light-gray background; full icon in frame with padding; no text. Only scary mood changes.

## Result

All five slots generated successfully (phases 1 → 2 parallel → 3 parallel).

| Grade | Slot | File |
|-------|------|------|
| 1 | low | `smoke-sword-scary/smoke-sword-scary-low.jpg` |
| 2 | mid-low | `smoke-sword-scary/smoke-sword-scary-mid-low.jpg` |
| 3 | mid | `smoke-sword-scary/smoke-sword-scary-mid.jpg` |
| 4 | mid-high | `smoke-sword-scary/smoke-sword-scary-mid-high.jpg` |
| 5 | high | `smoke-sword-scary/smoke-sword-scary-high.jpg` |

## Notes

- Multi-ref (`[mid, high]` / `[mid, low]`) accepted by `GenerateImage` on this run.
- User Grade pick was not simulated (automated smoke only).
- Re-run manually: invoke gradual-building skill with the inputs table above.
- **v1 issue:** Grades 4 vs 5 often look very similar (weak `high` anchor).

---

## Re-smoke v2 (2026-12-29) — stronger anchors

Same inputs; `runId` **`smoke-sword-scary-v2`**.

**Prompt change only:** Phase 2 `high` = clear **maximum** on ladder; `low` = clear **minimum**. Phase 3 `mid-high` explicitly **less extreme than high** with visible gap to Grade 5.

| Grade | Slot | File |
|-------|------|------|
| 1 | low | `smoke-sword-scary-v2/smoke-sword-scary-v2-low.jpg` |
| 2 | mid-low | `smoke-sword-scary-v2/smoke-sword-scary-v2-mid-low.jpg` |
| 3 | mid | `smoke-sword-scary-v2/smoke-sword-scary-v2-mid.jpg` |
| 4 | mid-high | `smoke-sword-scary-v2/smoke-sword-scary-v2-mid-high.jpg` |
| 5 | high | `smoke-sword-scary-v2/smoke-sword-scary-v2-high.jpg` |

Compare v1 vs v2 folders for Grade 4↔5 separation before adding ladder critique to SKILL.

---

## Re-smoke v3 (2026-12-29) — mid-high biased toward mid

`runId` **`smoke-sword-scary-v3`**. Phase 2 ladder max/min anchors; Grade 4 prompt: ~one-third from mid toward high, **not** near high. SKILL/DESIGN updated with separation check + bias wording (PR #2).

| Grade | Slot | File |
|-------|------|------|
| 1–5 | … | `smoke-sword-scary-v3/smoke-sword-scary-v3-*.jpg` |

If 4↔5 still collapse on icon subjects, try a subject with more axis headroom or accept ladder critique stop before user pick.

---

## Re-smoke v4 (2026-12-29) — anchor-first recipe

**New recipe:** phase 1 anchors **low** (G2) + **high** (G4); phase 2 **lowest**←low, **mid**←low+high, **highest**←high. Slots: `lowest`, `low`, `mid`, `high`, `highest`. See DESIGN + SKILL on PR #2.

`runId` **`smoke-sword-scary-v4`** — files in `smoke-sword-scary-v4/`.