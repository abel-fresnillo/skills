Type: grilling
Status: resolved
Blocked by: 01, 02, 03

## Question

Fork `engineering/triage` as `triage` (name unchanged). Source: `.../skills/engineering/triage/SKILL.md`.

Moves issues/PRs through a state machine (needs-triage → needs-info/ready-for-agent/ready-for-human/wontfix). Depends on ticket 01 for label mapping, ticket 02 (`question`) and ticket 03 (`domain-modeling`) for the "flesh out a request" substep. Decide:

- Keep the same state machine and label vocabulary, or adjust to states that match how you actually triage things?
- Keep the explicit exclusion of tickets `to-tickets` already produced (don't re-triage them)?
- Confirm invocation of `/question` and `/domain-modeling` (renamed) is updated in the body text.

Write `skills/engineering/triage/SKILL.md` in this repo.

## Answer

Built `skills/engineering/triage/SKILL.md` (+ `AGENT-BRIEF.md`, `OUT-OF-SCOPE.md`, verbatim ports — no in-body cross-skill references in either).

- **State machine / label vocabulary**: kept unchanged. Ticket 01's `triage-labels.md` already resolved this as an identity mapping (canonical role = actual label string), so no adjustment was called for.
- **Exclusion of `to-tickets`/`pathfinder`-produced tickets**: kept and made explicit, since this repo's local tracker (`.scratch/<feature-slug>/issues/`) overloads the same directory both flows and triage read from. Added a new "Scope in this repo's tracker" section: `/to-tickets` tickets are stamped `Status: ready-for-agent` at birth, `/pathfinder` tickets carry `Status: claimed`/`resolved` plus a `Type:` line — neither is a raw, unevaluated report, so triage's discovery buckets (unlabeled / `needs-triage` / stale `needs-info`) skip them.
- **Invocation renames**: `/setup-matt-pocock-skills` → `/setup-skills`; `/grilling` → `/question` (the "Grill (if needed)" step, alongside unrenamed `/domain-modeling`).

Skipped `agents/openai.yaml`, same call as tickets 03-14.
