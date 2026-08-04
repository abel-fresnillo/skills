Type: task
Status: resolved
Blocked by: None

## Question

Not a fork ticket — the fork map closed at ticket 22. This is a post-map amendment: align `skills/engineering/implement/SKILL.md` with Anthropic's documented best-practice sequence for an agentic-coding "Implement" phase, researched and pasted in by the user.

Recommended sequence: load context → branch → write failing tests (red) → commit the red checkpoint → implement (green) → automated checks (lint/format/typecheck) → refactor → code review → commit the implementation → update docs → push/open PR → CI.

Current `implement/SKILL.md` (built verbatim in ticket 20) only has: implement → `/tdd` at seams → typecheck/test → `/code-review` → commit. Gaps: no context-loading step, no branch step, no red-checkpoint commit, no lint/format step, no explicit refactor step (ambiguous overlap with `tdd/SKILL.md`'s "belongs to the review stage" line), no docs step.

Decisions needed (asked directly, personal-taste / scope calls):
- Track as new tickets in this same `issues/` convention, logged in `map.md`? Or apply directly?
- Extend `implement`'s scope through push/open PR → CI, or stop at local commit?
- Does `tdd/SKILL.md`'s refactor cross-reference need rewording for clarity?

## Answer

User chose: (1) track as new tickets (this one + 24), logged in `map.md` under a new "Post-map amendments" section rather than folded into the closed "Decisions so far" fork log; (2) `implement` gains **branching only** — context-loading and branch-creation are added at the front of the pipeline, but push/open-PR/CI stays out of scope, so the skill still ends at a local commit, same as today; (3) acceptance criteria move to Given/When/Then in `to-tickets` (ticket 24), so `/tdd`'s red step has a direct oracle.

Rewrote `skills/engineering/implement/SKILL.md` from 5 flat sentences into a numbered `## Process`: load context → branch → red (write failing test from a ticket's Given/When/Then criteria) → commit the failing test → green → automated checks (typecheck + lint + format + full suite) → refactor (behind the green, checked suite) → code review → commit the implementation → update docs. This explicitly **supersedes ticket 20's decision** to keep the commit wording minimal ("commit your work to the current branch," no per-ticket commits) — that was the right call given only the info available at the time, but the newly-supplied Anthropic guidance makes a stronger case for red/green as two separate, named checkpoints, so ticket 20's minimal-wording call is deliberately overridden here, not silently dropped.

Also reworded one line in `skills/engineering/tdd/SKILL.md`'s "Rules of the loop" — the old text ("Refactoring... belongs to the review stage (see the `code-review` skill)") read as if refactor happens *inside* `/code-review`. Refactor is now explicitly `implement`'s own step, positioned after checks and before `/code-review`, with the tests as the safety net — matching Anthropic's step 7/8 split. `/code-review` itself needed no change: it already states it skips anything tooling enforces, so it was already correctly positioned to run after an automated-checks step once one existed.
