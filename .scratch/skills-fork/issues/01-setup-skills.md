Type: task
Status: resolved

## Question

Fork `engineering/setup-matt-pocock-skills` as `setup-skills`. Source: `.../skills/engineering/setup-matt-pocock-skills/SKILL.md` (+ its `issue-tracker-*.md` reference docs).

This is the foundational skill every ticket-aware fork (`to-spec`, `to-tickets`, `code-review`, `triage`, `pathfinder`) assumes has already run. Decide and write:

- What "issue tracker" setup means for this repo by default — local-markdown (`.scratch/<feature>/`) per the map's Notes, but should `setup-skills` still offer GitHub/GitLab as options for future repos, or hardcode local-markdown only?
- What the `CONTEXT.md` / ADR doc layout should look like for repos this fork is used on (keep Matt's convention, or adjust?).
- What the triage label vocabulary should be (only matters if `triage` fork is kept — it is).
- Whether this skill should be interactive/HITL like the original ("explore, present, confirm, write") — default to yes unless there's a reason to change it.

Write the resulting `skills/engineering/setup-skills/SKILL.md` (plus any `issue-tracker-*.md` references it needs) in this repo.

## Answer

- **Issue tracker default**: kept all four options (local markdown, GitHub, GitLab, other) rather than hardcoding local-only — `setup-skills` runs per-repo on whatever repo it's invoked in, not just this one, and a GitHub/GitLab remote existing doesn't mean issues belong there (this repo is the proof: it has a GitHub remote but tracks work as local markdown). Sharpened the default heuristic: recommend local markdown unless the repo already has open issues on GitHub/GitLab (checked via `gh issue list`/`glab issue list`), not just a matching remote.
- **CONTEXT.md/ADR layout**: kept identical to the original — single-context (`CONTEXT.md` + `docs/adr/`) by default, multi-context (`CONTEXT-MAP.md`) only on monorepo signals. No reason to diverge; this is generic doc-layout convention, not tracker-specific.
- **Triage label vocabulary**: kept the five canonical defaults (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`), editable per-repo in `triage-labels.md`. No evidence this repo or a future one needs different names yet.
- **HITL**: kept the explore → present → confirm → write flow unchanged — nothing about this fork's scope argues for a scripted/non-interactive version.
- Renamed all in-body skill references per the map's rename table: `wayfinder` → `pathfinder` throughout the "Wayfinding operations" sections and their `pathfinder:map`/`pathfinder:<type>` label conventions; `grill-with-docs` → `interview-me-with-docs` and `improve-codebase-architecture` → `improve-architecture` in `domain.md`'s pointer sentence; the source's stray `qa` reference (not one of the 22 forked skills) swapped for `code-review` in the explainer, so the explainer's skill list now reads `to-tickets`, `triage`, `to-spec`, `code-review`, `pathfinder`. Left the wayfinder ticket-type vocabulary (`research`/`prototype`/`grilling`/`task`) untouched — that's `pathfinder`'s own taxonomy (ticket 21), not this ticket's concern, and it already matches what this map's own issue files use.

Written: `skills/engineering/setup-skills/SKILL.md`, `issue-tracker-local.md`, `issue-tracker-github.md`, `issue-tracker-gitlab.md`, `triage-labels.md`, `domain.md`.
