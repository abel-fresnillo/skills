Type: grilling
Status: resolved
Blocked by: 01

## Question

Fork `engineering/to-tickets` as `to-tickets` (name unchanged). Source: `.../skills/engineering/to-tickets/SKILL.md`.

Mixed HITL/AFK — drafts tracer-bullet tickets with blocking edges, then quizzes the user for approval before publishing. Depends on ticket 01 for the tracker convention (this map's own ticket format is a live example to follow). Decide:

- Keep the "quiz the user before publishing" approval gate as-is?
- Keep tracer-bullet slicing as the default ticket-sizing philosophy?
- Confirm it can inline a `/prototype` snippet when one exists.

Write `skills/engineering/to-tickets/SKILL.md` in this repo.

## Answer

- **Approval gate**: asked directly — kept as-is. Draft the tracer-bullet breakdown, quiz the user on granularity and blocking edges, iterate until approved, only then publish.
- **Slicing philosophy**: asked directly — kept as-is. Vertical tracer-bullet slices by default (narrow but complete through every layer, demoable alone, sized to a single fresh context window), with the wide-refactor expand-contract exception unchanged.
- **`/prototype` snippet exception**: confirmed — this repo's `prototype` fork (ticket 05) exists and produces exactly this kind of decision-encoding snippet (state machine, reducer, schema, type shape); the exception text carries over unchanged. Same confirmation `to-spec` (ticket 12) already made for its identical exception clause.
- Only rewrite needed: `/setup-matt-pocock-skills` → `/setup-skills` (two occurrences — the tracker-provided-by prereq line, and the "How depends on the tracker ... configured" publish-step line). The local-ticket-template and issue-template already matched this repo's convention verbatim (`.scratch/<feature-slug>/issues/<NN>-<slug>.md`, `Status:` line, `ready-for-agent` triage label per `setup-skills`' `issue-tracker-local.md`/`triage-labels.md`), so no template changes were needed. No other cross-skill references in the body to rename. Skipped `agents/openai.yaml`, same call as tickets 03-12.

Written: `skills/engineering/to-tickets/SKILL.md`.
