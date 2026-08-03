Type: grilling
Status: resolved

## Question

Fork `engineering/prototype` as `prototype` (name unchanged). Source: `.../skills/engineering/prototype/SKILL.md`.

Used as a `prototype`-type ticket inside `pathfinder`; bridges to/from `handoff`. Decide:

- Keep the two branches as-is (LOGIC.md for logic/state-model questions, UI.md for look/behavior questions)?
- Keep the "throwaway — capture the decision, discard the code" discipline as-is?
- Confirm how it leaves a context pointer on the originating ticket (depends on ticket 01's tracker convention — local-markdown here, so this should point at a ticket file path, not an issue URL).

Write `skills/engineering/prototype/SKILL.md` in this repo.

## Answer

- **Two branches**: kept `LOGIC.md` and `UI.md` as verbatim ports — this is generic prototype-shape guidance, not tracker-specific, and neither file contained cross-references to other forked skills needing a rename.
- **Throwaway discipline**: kept unchanged (rules 1-5 in `SKILL.md`, and both branch files' anti-patterns sections).
- **Context pointer**: rewrote rule 6 to point at a ticket file path instead of a generic "implementation issue," matching this repo's local-markdown tracker (per ticket 01). Initially had `prototype` itself perform the full Resolve mechanic (append `## Answer`, flip `Status: resolved`, update the map) — `/code-review`'s Spec pass caught that `issue-tracker-local.md` scopes that mechanic as "Used by `/pathfinder`," and that the sibling fork `investigate` (ticket 04) deliberately stays silent on ticket bookkeeping, only producing its own artifact. Fixed: `prototype` now only names the branch and states the verdict (commit message + telling the user) — the actual ticket resolve is `pathfinder`'s job, using the same convention, consistent with `investigate`'s precedent. Did not hardcode an explicit `/handoff` mention in the skill body — the bridge to `handoff` (ticket 10, not yet built) is satisfied implicitly by these same artifacts (branch name, question, ticket path) being exactly what a resumption doc would need to capture; inventing a concrete `/handoff` call now would couple this file to an interface ticket 10 hasn't settled yet.
- Skipped the source's `agents/openai.yaml` (plugin-packaging metadata), same call as tickets 03/04.

Written: `skills/engineering/prototype/SKILL.md`, `LOGIC.md`, `UI.md`.
