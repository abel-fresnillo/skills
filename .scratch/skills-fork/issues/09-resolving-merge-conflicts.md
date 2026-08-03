Type: grilling
Status: resolved

## Question

Fork `engineering/resolving-merge-conflicts` as `resolving-merge-conflicts` (name unchanged). Source: `.../skills/engineering/resolving-merge-conflicts/SKILL.md`.

Standalone — no relationships to other skills in the set. Decide:

- Keep the "always resolve using primary sources per hunk, never `--abort`" discipline as-is?
- Anything about your own git workflow (rebase vs. merge preference, when to bail to a human) worth folding in?

Write `skills/engineering/resolving-merge-conflicts/SKILL.md` in this repo.

## Answer

- **Discipline**: asked directly — kept as-is. Verbatim port, matching the fidelity rule and the precedent set by tickets 02-08.
- **Personal git workflow**: asked directly — no additions. No rebase/merge preference and no bail-to-human trigger baked in; stays a generic conflict-resolution skill.
- Ported `SKILL.md` verbatim — standalone, no cross-skill references to rewrite. Skipped the source's `agents/` dir, same call as tickets 03-08.

Written: `skills/engineering/resolving-merge-conflicts/SKILL.md`.
