Type: grilling
Status: resolved

## Question

Fork `engineering/research` as `investigate`. Source: `.../skills/engineering/research/SKILL.md`.

AFK skill — delegates reading legwork to a background agent, writes cited findings to a Markdown file. Used as a `research`-type ticket inside `pathfinder`. Decide:

- Where should findings files live in this repo's convention (Matt's version writes to a specific location/branch pattern — confirm it fits the local-markdown tracker chosen for this fork, e.g. alongside `.scratch/<effort>/` or its own `research/` area)?
- Keep the "primary sources only, cited" discipline as-is?
- Confirm the `wayfinder`→`pathfinder` fork's research-ticket step (fires `/research` subagents in parallel) gets updated to say `/investigate` instead — flag this as a cross-reference for ticket 21 (`pathfinder`).

Write `skills/engineering/investigate/SKILL.md` in this repo.

## Answer

- **Findings location**: made the source's generic "match existing convention, or put it somewhere sensible" concrete for this repo's local-markdown tracker — `.scratch/<effort>/research/<topic-slug>.md`, a sibling to that effort's `issues/` (matching this very map's own layout). Falls back to `.scratch/research/<topic-slug>.md` at the repo root for a question with no active effort, with the skill saying so explicitly rather than guessing silently.
- **"Primary sources only, cited" discipline**: kept unchanged — no reason surfaced to soften it, and it's the whole point of delegating legwork to a background agent instead of trusting a summary.
- **Cross-reference flag for ticket 21 (`pathfinder`)**: recorded below in the map's decision log — when `pathfinder` is forked from `wayfinder`, its research-ticket step must fire `/investigate` subagents, not `/research`. Not actionable yet since `pathfinder` doesn't exist in this repo until ticket 21.
- **Description frontmatter**: unlike ticket 03 (`domain-modeling`, name unchanged), this is a `research`→`investigate` rename as significant as ticket 02's `grilling`→`question`, so — matching ticket 02's precedent — sharpened the trigger phrasing rather than carrying it over verbatim. Added "a library or API's actual behavior confirmed against its docs or source" as a distinctive positive trigger, since a bare "topic researched" reads close to this repo's `diagnosing-bugs` fork ("diagnose"/"debug this", "broken/throwing/failing/slow"). Per `writing-great-skills`' Negation failure mode, disambiguated through positive specificity rather than an explicit "not for bugs" clause.
- No in-body references to other forked skills to rename (the source doesn't name `research` anywhere in its own body) and no tracker plumbing beyond the findings-location line above, so the fork is otherwise a verbatim port of the three-step job list. Checked the full source directory (not just `SKILL.md`) per ticket 03's precedent: it also carries `agents/openai.yaml` (plugin-packaging metadata — `display_name`/`short_description` only), which is skipped for the same reason ticket 03 gave — no precedent for it in this repo's deliverables so far.

Written: `skills/engineering/investigate/SKILL.md`.
