Type: grilling
Status: resolved
Blocked by: 01

## Question

Fork `engineering/to-spec` as `to-spec` (name unchanged). Source: `.../skills/engineering/to-spec/SKILL.md`.

AFK — synthesizes the current conversation into a PRD-style spec, publishes to the tracker. Depends on ticket 01 (`setup-skills`) for how "publish to the issue tracker" resolves under the local-markdown convention. Decide:

- Keep the "do NOT interview the user, just synthesize" stance as-is?
- Confirm the spec template/sections match what `implement` and `to-tickets` (tier-1 siblings) expect to consume.
- Confirm it can still inline a `/prototype` snippet when one exists.

Write `skills/engineering/to-spec/SKILL.md` in this repo.

## Answer

Asked directly (personal-taste, not derivable): keep the "do NOT interview the user, just synthesize" AFK stance unchanged — no lesson from tickets 01-11 pushed against it, and it's the defining trait that distinguishes this skill from `/question`. Kept the full spec template (Problem Statement, Solution, User Stories, Implementation Decisions, Testing Decisions, Out of Scope, Further Notes) verbatim: confirmed by reading both source `SKILL.md`s directly rather than assuming. `to-tickets`' source explicitly consumes "the spec" as free-form prose (fetch a path/URL, read its full body and comments) — no section-by-section parsing. `implement`'s source is a single line ("Implement the work described by the user in the spec or tickets") with no stated fetch/read mechanism at all, so it can't be over- or under-fitted to any particular template shape — it just takes whatever's handed to it. Neither sibling parses specific headings, so there's no structural coupling for the template to align to. The `/prototype` snippet-inlining exception in "Implementation Decisions" still holds: this repo's `prototype` fork (ticket 05) preserved the same "primary source, decision-rich snippet" mechanics the exception clause expects. Only change from source: renamed the `/setup-matt-pocock-skills` reference to `/setup-skills`. Left "publish it to the project issue tracker" generic rather than hardcoding the local-markdown path (`.scratch/<feature-slug>/spec.md`) — `issue-tracker-local.md` already resolves what "publish" means, and the same sentence has to work unchanged if the user later switches to the GitHub/GitLab tracker docs ticket 01 also built. Standalone skill, no other in-body cross-skill references to rewrite. Skipped the source's `agents/` dir, same call as tickets 03-11.
