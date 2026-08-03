Type: grilling
Status: resolved
Blocked by: 01, 02, 03, 04, 05

## Question

Fork `engineering/wayfinder` as `pathfinder`. Source: `.../skills/engineering/wayfinder/SKILL.md` — this is the skill actively driving the current effort (this very map). Depends on `setup-skills`, `question`, `domain-modeling`, `investigate`, and `prototype` all being written first, since it orchestrates all of them by name.

Decide:

- Keep the full map/ticket/frontier/fog vocabulary as-is (Destination, Notes, Decisions so far, Not yet specified, Out of scope; research/prototype/grilling/task ticket types; native-blocking-first tracker convention)?
- Confirm renamed cross-references (`/question`, `/domain-modeling`, `/investigate`, `/prototype`) are updated throughout the body, including the ticket-type names (does "grilling" ticket type get renamed to "question" too, for consistency with the skill rename?).
- Confirm its local-markdown tracker doc (the `issue-tracker-local.md`-equivalent) matches whatever ticket 01 (`setup-skills`) settles on, since `pathfinder` reads that doc's "Wayfinding operations" section at runtime.
- This is self-referential: once written, this repo's own `pathfinder` should be able to reconstruct or continue this very map. Worth a sanity check — reread this map with the new skill file once it's done.

Write `skills/engineering/pathfinder/SKILL.md` in this repo (plus its local-tracker reference doc, coordinated with ticket 01).

## Answer

Built `skills/engineering/pathfinder/SKILL.md` (verbatim-shape port — mechanics untouched, pure rename). Kept the full map/ticket/frontier/fog vocabulary as-is: Destination/Notes/Decisions-so-far/Not-yet-specified/Out-of-scope, the HITL/AFK split, native-blocking-first convention — fidelity rule, same precedent tickets 01-20 set. Cross-reference renames applied throughout: `/grilling`→`/question` (3 sites), `/research`→`/investigate` (subagent, matching ticket 04's flag), `/setup-matt-pocock-skills`→`/setup-skills`, `wayfinder:map`/`wayfinder:<type>`→`pathfinder:*`; `/domain-modeling` and `/prototype` unchanged (unrenamed in the map). Decided **against** renaming the "grilling" ticket-*type* to "question": the local tracker's `Type:` vocabulary (`research`/`prototype`/`grilling`/`task`, fixed by ticket 01 in `issue-tracker-local.md`) is a closed enum this very ticket file already uses (`Type: grilling`, line 1) — renaming it would require rewriting every existing and future ticket's `Type:` line and the tracker doc, for a cosmetic win only; the skill *name* (`grilling`→`question`) and the ticket-*type word* are already treated as separate vocabularies elsewhere (ticket 02's answer noted this split explicitly). Kept the "Wayfinding operations" section-name citation (not renamed to "Pathfinding") because that's the literal, unrenamed heading ticket 01 shipped in `issue-tracker-local.md`/`-github.md`/`-gitlab.md` — the citation must match the heading it points at, not the new skill name. Confirmed the local-markdown tracker doc already matches: `issue-tracker-local.md`'s "Wayfinding operations" section already reads "Used by `/pathfinder`" and defines map/child-ticket/blocking/frontier/claim/resolve in this fork's terms — ticket 01 anticipated this rename, no further edit needed. Self-referential sanity check: re-read `map.md` + `.scratch/skills-fork/issues/` against the new `pathfinder/SKILL.md` — the map body (Destination/Notes/Decisions-so-far/Not-yet-specified) and every ticket file (`Type:`/`Status:`/`Blocked by:`/`## Question`/`## Answer`) match the templates `pathfinder` expects; a fresh `pathfinder` session could load this map and continue it. Skipped `agents/openai.yaml`, same call as tickets 03-20. `/code-review` (Spec axis) caught that this bookkeeping — `## Answer`, `Status: resolved`, this map entry — was initially missing after the build; closed now.
