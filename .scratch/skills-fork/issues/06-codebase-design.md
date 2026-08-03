Type: grilling
Status: resolved

## Question

Fork `engineering/codebase-design` as `codebase-design` (name unchanged). Source: `.../skills/engineering/codebase-design/SKILL.md`.

Reference vocabulary (module, interface, depth, seam, adapter, leverage, locality) used by `improve-architecture` and referenced conceptually by `tdd`. Decide:

- Keep the vocabulary and "design-it-twice" pattern as-is, or adjust terminology to match how you personally think/talk about architecture?
- Any additions/removals to the term list based on your own recurring vocabulary?

Write `skills/engineering/codebase-design/SKILL.md` in this repo.

## Answer

- **Vocabulary/pattern**: asked directly — kept as-is. Matches the map's fidelity rule ("same philosophy adapted, not a light rebrand") and the precedent set by tickets 02-05.
- **Term list**: asked directly — no additions or removals. All 7 terms (module, interface, depth, seam, adapter, leverage, locality) ported unchanged, so `improve-architecture` and `tdd` can reference this vocabulary without translation later.
- Ported `SKILL.md`, `DEEPENING.md`, and `DESIGN-IT-TWICE.md` verbatim — no tracker-specific or cross-skill-reference plumbing to rewrite (the files reference `pathfinder`-adjacent concepts only generically, via "CONTEXT.md" which ticket 03 already established). Skipped the source's `agents/openai.yaml`, same call as tickets 03/04/05.

Written: `skills/engineering/codebase-design/SKILL.md`, `DEEPENING.md`, `DESIGN-IT-TWICE.md`.
