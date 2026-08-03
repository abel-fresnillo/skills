Type: grilling
Status: resolved

## Question

Fork `engineering/domain-modeling` as `domain-modeling` (name unchanged). Source: `.../skills/engineering/domain-modeling/SKILL.md`.

Invoked by `interview-me-with-docs`, `triage`, `improve-architecture`, `pathfinder`. Decide:

- Keep `CONTEXT.md` + ADR as the persisted artifact, or change the file name/format for this repo's conventions? (Coordinate with ticket 01 `setup-skills`, which owns the general doc-layout decision — this ticket owns how `domain-modeling` specifically writes glossary terms and challenges them live.)
- Anything about how aggressively it should challenge terminology (Matt's version is deliberately adversarial about vague terms) — keep as-is or soften?

Write `skills/engineering/domain-modeling/SKILL.md` in this repo.

## Answer

- **CONTEXT.md/ADR persisted artifact**: kept unchanged — ticket 01 already settled the general doc-layout decision (single-context `CONTEXT.md` + `docs/adr/` by default, `CONTEXT-MAP.md` only on monorepo signals) and this ticket doesn't have a reason to diverge from it for `domain-modeling` specifically. This ticket's own scope — how the skill writes glossary terms and challenges them live — didn't surface anything that argues for a different file/format.
- **Challenge aggressiveness**: kept as-is — same adversarial tone as the original (call out vague/conflicting terms immediately, invent edge-case scenarios to force precision). Matches the map's Fidelity note (same philosophy, not a rebrand) and the precedent ticket 02 set for `/question`, which kept Matt's "interview relentlessly" tone unchanged for the same reason.
- Since `domain-modeling`'s body has no in-body references to other forked skills by name (unlike `setup-skills`, which needed the `wayfinder`→`pathfinder` etc. renames) and no tracker plumbing, the fork is a verbatim port of `SKILL.md`, `CONTEXT-FORMAT.md`, and `ADR-FORMAT.md` — nothing needed rewriting for this repo's conventions. Skipped the source's `agents/openai.yaml` (plugin-packaging metadata, not skill content — no precedent for it in tickets 01/02's deliverables).

Written: `skills/engineering/domain-modeling/SKILL.md`, `CONTEXT-FORMAT.md`, `ADR-FORMAT.md`.
