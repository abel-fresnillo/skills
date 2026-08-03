Type: grilling
Status: resolved
Blocked by: 07, 12, 13, 14

## Question

Fork `engineering/implement` as `implement` (name unchanged). Source: `.../skills/engineering/implement/SKILL.md`.

Builds a spec or ticket set end to end, driving `tdd` at pre-agreed seams and finishing with `code-review` before committing. Depends on `tdd`, `to-spec`, `to-tickets`, and `code-review` all being written first since it orchestrates them. Decide:

- Keep the same overall shape (consume spec/tickets → build → `/tdd` at seams → `/code-review` → commit)?
- Confirm renamed cross-references (`/tdd`, `/code-review`) are updated in the body.
- Anything about commit granularity or when to stop and check in with you worth adding?

Write `skills/engineering/implement/SKILL.md` in this repo.

## Answer

Built `skills/engineering/implement/SKILL.md` (verbatim port, no reference files — the source is a short, single-section body). Kept the overall shape unchanged (consume spec/tickets → build → `/tdd` at pre-agreed seams → typecheck/test regularly → `/code-review` → commit) — fidelity rule, same precedent every prior ticket (03-19) has set. Confirmed the cross-references need no rewrite: both `tdd` and `code-review` keep their original names in the rename map, so `/tdd` and `/code-review` in the body are already correct as-is. Asked directly (personal-taste, not derivable) whether to add commit-granularity or check-in guidance beyond the source's bare "commit your work to the current branch" — user chose to keep the source's minimal wording unchanged rather than add per-ticket commits or an explicit check-in trigger, so no new behavior was added. Skipped `agents/openai.yaml`, same call as tickets 03-19.
