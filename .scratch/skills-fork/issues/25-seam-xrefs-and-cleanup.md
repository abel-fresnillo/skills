Type: task
Status: resolved
Blocked by: 24

## Question

Post-map amendment. Two loose ends after ticket 24:

1. `codebase-design` defines **seam** (Feathers), but `tdd` and `diagnosing-bugs` each use the term without pointing at the definition. Make `codebase-design` the single source of truth with explicit cross-references?
2. Commit `59c1b2d` dropped `skills/productivity/teach`, but the map, ticket 11, and `ask-me`'s description still describe 22 skills / "21 other skills". Bring them in line?

## Answer

1. Added pointers, no behavior change: `tdd/SKILL.md` (Seams section) and `diagnosing-bugs/SKILL.md` (Phase 5, "correct seam") now cite `/codebase-design` for the canonical seam definition. `codebase-design`'s Locality definition gained one sentence on why locality makes a module AI-navigable, matching its existing description. These are references only; `/tdd` still doesn't invoke `/codebase-design` (the `ask-me` routing text stays accurate).
2. Map Destination/Scope/rename map now say 21 skills with `teach` dropped; ticket 11 and its map entry are marked as later removed, with their original text kept as the historical record. `ask-me`'s description corrected to "20 other skills". Ticket 22's text is left as written (accurate when resolved).

Out of scope: an uncommitted `ask-me` → `skill-help` rename (new `skills/general/`) was stashed and not carried over. It needs its own ticket (rename, `plugin.json`, count, `/pathfinder` → `/to-spec` wording) if pursued.
