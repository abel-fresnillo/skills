Type: grilling
Status: resolved
Blocked by: 02, 03

## Question

Fork `engineering/grill-with-docs` as `interview-me-with-docs`. Source: `.../skills/engineering/grill-with-docs/SKILL.md`.

Same relentless interview as `interview-me`, but stateful — persists learnings to `CONTEXT.md`/ADRs via `domain-modeling`. This is the entry point of the "main flow" chain (idea → spec → tickets → implement). Decide:

- Keep it as a thin "run `/question`, using `/domain-modeling`" wrapper, updated to new names?
- Confirm it's the documented on-ramp into `to-spec` for new feature ideas in this fork's version of the workflow docs.

Write `skills/engineering/interview-me-with-docs/SKILL.md` in this repo.

## Answer

- **Thin wrapper**: kept as-is — `Run a /question session, using the /domain-modeling skill.` mirrors the source's `Run a /grilling session, using the /domain-modeling skill.` verbatim, just renamed per the rename map (`grilling → question`; `domain-modeling` unchanged). Matches the map's fidelity rule and ticket 16's already-settled precedent for `interview-me`'s identical two-line wrapper shape (wrapper line + one cross-reference line, nothing else). `disable-model-invocation: true` carried over unchanged — user-invoked only. Description expanded from the source's single sentence to two, adding "Stateful — persists learnings to `CONTEXT.md`/ADRs." — mirrors the sentence ticket 16 added to `interview-me`'s description ("Stateless — nothing is saved."), still a human-facing one-liner per `disable-model-invocation: true`.
- **On-ramp into `to-spec`**: confirmed — this is the entry point of the main flow chain, and there's no separate workflow doc in this repo yet (`README.md` is an empty placeholder) to check it against. First draft authored a new "Entry point for new feature ideas" section into the skill body to record that; `/code-review` correctly flagged this as scope creep against ticket 16's strict thin-wrapper precedent and as duplication of what `/domain-modeling` (the skill this one delegates to) already documents — the ticket asked to *confirm* the on-ramp role, not write new prose describing it into the skill. Cut the section; the confirmation and its reasoning live here in the ticket instead, matching the map's usual place for recording decisions.
- **Code review**: `/code-review` (Standards + Spec axes) caught the added section as duplication/scope creep on first pass; fixed by reverting the skill to a strict two-line wrapper matching ticket 16's shape. No other findings on either axis.

Written: `skills/engineering/interview-me-with-docs/SKILL.md`.
