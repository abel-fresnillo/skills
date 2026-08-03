Type: grilling
Status: resolved

## Question

Fork `productivity/grill-me` as `interview-me`. Source: `.../skills/productivity/grill-me/SKILL.md`.

Stateless version of the grilling primitive — no codebase, saves nothing. Depends on ticket 02 (`question`), which it wraps. Decide:

- Keep it as a thin "run a `/question` session" wrapper, updated to the new name?
- Any use cases distinct enough from `interview-me-with-docs` to call out explicitly (so it's clear when to reach for which)?

Write `skills/productivity/interview-me/SKILL.md` in this repo.

## Answer

- **Thin wrapper**: kept as-is — `Run a /question session.` mirrors the source's `Run a /grilling session.` verbatim, just renamed per the rename map (`grilling → question`). Matches the map's fidelity rule (same mechanics, not a redesign) and ticket 02's already-settled shape of `/question` as the shared primitive. `disable-model-invocation: true` carried over unchanged from source — this stays a user-invoked alias, never model-fired on its own.
- **Distinct from `interview-me-with-docs`**: called out explicitly. Added one line naming the difference — stateless (nothing saved) vs. stateful (persists to `CONTEXT.md`/ADRs via `domain-modeling`, the on-ramp into `to-spec`) — so it's clear when to reach for which. `interview-me-with-docs` isn't built yet (ticket 17), but the name and shape are already fixed by the rename map and ticket 17's own description, so pointing at it by name follows the same precedent ticket 10 (`handoff`) set for referencing not-yet-built sibling skills.
- **Code review**: both axes came back clean — no hard standards violations, no scope creep, both open decisions resolved consistently with the map. Standards review flagged the forward reference to `interview-me-with-docs` as a "dangling pointer" until ticket 17 lands; accepted as intentional, same call as ticket 10's precedent, not a defect to fix here.

Written: `skills/productivity/interview-me/SKILL.md`.
