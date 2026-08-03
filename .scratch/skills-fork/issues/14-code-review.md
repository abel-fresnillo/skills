Type: grilling
Status: resolved
Blocked by: 01

## Question

Fork `engineering/code-review` as `code-review` (name unchanged). Source: `.../skills/engineering/code-review/SKILL.md`.

Two-axis review (Standards vs. Spec) of the diff since a fixed point, via two parallel sub-agents. Depends on ticket 01 for how it discovers the spec location and coding standards doc. Decide:

- Keep the two-axis (Standards/Spec) split and parallel-subagent structure as-is?
- Where do "this repo's documented coding standards" live for repos this fork is used on — does `setup-skills` need to also ask about/create that doc?
- Confirm it's still invoked by `implement` at the end of a build, and that `tdd`'s refactor hand-off still points here.

Write `skills/engineering/code-review/SKILL.md` in this repo.

## Answer

- **Two-axis split / parallel-subagent structure**: kept as-is. No reason found to diverge — the separation (Standards vs. Spec, reported without merging) is the mechanic this whole map is preserving, and nothing about this repo's setup argues for collapsing it to one pass or making it sequential.
- **Coding-standards doc location**: kept the source's generic discovery (`CODING_STANDARDS.md`, `CONTRIBUTING.md`, or whatever else the repo documents) — no `setup-skills` change needed. Unlike the issue-tracker convention, which every ticket-aware skill must agree on ahead of time, the standards doc is read fresh at review time by a grep-style lookup, not a persisted per-repo config decision; ticket 01's already-resolved `setup-skills` build made no provision for one and nothing here requires reopening it. The always-on Fowler smell baseline (source step 3) still applies underneath whatever the repo documents, unchanged.
- **`implement` / `tdd` cross-references**: confirmed both still hold. `implement` (ticket 20, not yet built) still ends with "use `/code-review` to review the work" — `code-review` is one of the rename-map entries that keeps its original name, so that reference needs no rewrite once ticket 20 is written. `tdd`'s already-built refactor hand-off (`skills/engineering/tdd/SKILL.md`: "Refactoring ... belongs to the review stage (see the `code-review` skill)") already points here correctly, confirmed by grep — no edit needed.
- Only rewrite needed: `/setup-matt-pocock-skills` → `/setup-skills` in the tracker-provided-by prereq line. No other cross-skill references in the body to rename. Skipped `agents/openai.yaml` (plugin-packaging metadata), same call as tickets 03-13.

Written: `skills/engineering/code-review/SKILL.md`.
