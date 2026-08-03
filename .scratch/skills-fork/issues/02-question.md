Type: grilling
Status: resolved

## Question

Fork `productivity/grilling` as `question`. Source: `.../skills/productivity/grilling/SKILL.md`.

This is the shared primitive invoked by `interview-me`, `interview-me-with-docs`, `triage`, `improve-architecture`, and `pathfinder` — get its mechanics right first since everything downstream inherits them. Decide:

- Keep the core loop as-is (one question at a time, recommend an answer, wait for confirmation before acting)?
- Anything about tone/style to make it your own (Matt's version has a particular voice — keep, soften, or change it)?
- Confirm the new name `/question` doesn't read ambiguously in the skill's own trigger description (it needs to clearly mean "interrogate a plan/decision," not "ask a question about code").

Write `skills/productivity/question/SKILL.md` in this repo.

## Answer

- **Core loop**: kept as-is — one question at a time, recommended answer offered, wait for confirmation before acting, facts looked up rather than asked, decisions never acted on until confirmed. This is the primitive every downstream fork (`interview-me`, `interview-me-with-docs`, `triage`, `improve-architecture`, `pathfinder`) inherits; nothing about this fork's scope argues for changing the mechanics.
- **Tone**: kept Matt's voice ("Interview me relentlessly") unchanged. Matches the map's Fidelity note — same philosophy adapted to my own setup, not a rebrand — and there's no signal that a softer tone is wanted.
- **Name disambiguation**: disambiguated through positive specificity, not negation — per `writing-great-skills`' Failure modes section ("Negation: steering by prohibition backfires... prompt the positive"), added concrete, distinctive trigger phrases ("grill me" / "quiz me" / "interrogate this plan") rather than an explicit "not for looking up facts" clause. Those phrases are specific enough that ordinary code Q&A won't match them, so the renamed skill doesn't get model-invoked ambiguously. The body text (the actual instructions) is otherwise unchanged from the source.
- Confirmed no other written file in this repo references the `grilling` *skill* by old name (`/grilling`) needing a rename — the only surviving "grilling" strings are the `pathfinder:<type>` ticket-type vocabulary in `setup-skills`'s reference docs, which ticket 01 and ticket 21 both intentionally leave alone (separate taxonomy, not this skill's name).
- **Code review fix**: the Standards-axis review caught that an earlier draft's description clause "one question at a time, until you reach shared understanding" duplicated body text (`writing-great-skills`' Duplication failure mode) — trimmed, leaving the description to do only its job (triggers), matching the source's shape.

Written: `skills/productivity/question/SKILL.md`.
