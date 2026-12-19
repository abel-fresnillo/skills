Type: task
Status: resolved
Blocked by: 25

## Question

Post-map amendment. Rename the `ask-me` router to `skill-help`, move it under `skills/general/`, and make sure it routes correctly over this fork's own skills. Open points from review: duplicate with `ask-me`, `plugin.json` entry, stale heading/count, `/pathfinder` → `/to-spec` wording, plugin-namespace note.

## Answer

Moved `skills/engineering/ask-me/` to `skills/general/skill-help/` with `git mv` and removed `ask-me`; no copy remains. Set `name: skill-help`, heading `# Skill Help`, kept the description as "20 other skills". Swapped the `plugin.json` entry. Checked that every other skill in `skills/engineering/` and `skills/productivity/` is named in the router. Resolved the two open points by asking: soften the `/pathfinder` hand-off wording (suggested next step, not an invocation), and no plugin-namespace note (bare names, as the other skills). Left tickets 22 and the map's rename table as history with a pointer to this ticket.

Follow-up not done: verify bare `/skill` names resolve after installing `abel-skills` as a plugin.
