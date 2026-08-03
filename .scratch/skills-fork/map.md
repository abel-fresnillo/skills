# Skills fork

## Destination

A complete, working set of 22 custom Claude Code skills in this repo (`skills/engineering/`, `skills/productivity/`) — a personal fork of Matt Pocock's `mattpocock-skills` plugin (the 22 skills listed in its `plugin.json`). Same workflow philosophy (grilling → domain modeling → spec → tickets → implement, plus review/maintenance and meta skills), adapted to this repo's own tracker and renamed per the mapping below. The map is done when every skill in the list has a resolved ticket and a written `SKILL.md` in this repo.

## Notes

- **Domain**: meta/tooling — we are building Claude Code skills, not application code. Consult `writing-great-skills` (source: `/Users/abel/.claude/plugins/cache/claude-plugins-official/mattpocock-skills/1.2.0/skills/productivity/writing-great-skills/SKILL.md`) before writing any skill file.
- **Reference source**: for every ticket, read the original skill's `SKILL.md` (and its `references/` if present) under `/Users/abel/.claude/plugins/cache/claude-plugins-official/mattpocock-skills/1.2.0/skills/{engineering,productivity}/<original-name>/` before drafting the fork.
- **Fidelity**: same philosophy, adapted to my own setup — not a light rebrand, not a deep redesign. Keep the mechanics (grilling loop, ticket types, HITL/AFK split, etc.) but rewrite tracker plumbing, examples, and any Matt-specific branding/links around this repo.
- **Tracker**: this repo has no external tracker configured, so every fork that talks to "the issue tracker" (to-tickets, triage, code-review, setup-skills, pathfinder) should default to the same local-markdown convention this map itself uses (`.scratch/<feature>/...`), until/unless a real tracker is set up later.
- **Layout**: mirrors Matt's categories — `skills/engineering/<name>/SKILL.md`, `skills/productivity/<name>/SKILL.md`.
- **Scope**: exactly the 22 skills below. Nothing added, nothing dropped (confirmed 2026-08-02).
- **Execution override**: this map does NOT follow wayfinder's default "plan, don't do." Each ticket, once its shape is decided, also writes the resulting `SKILL.md` (and any reference files it needs) into this repo. The map tracks both the decision and the build.
- **Rename map** (original → this fork):
  - to-spec → to-spec
  - to-tickets → to-tickets
  - implement → implement
  - tdd → tdd
  - research → investigate
  - prototype → prototype
  - grilling → question
  - domain-modeling → domain-modeling
  - codebase-design → codebase-design
  - diagnosing-bugs → diagnosing-bugs
  - improve-codebase-architecture → improve-architecture
  - triage → triage
  - resolving-merge-conflicts → resolving-merge-conflicts
  - code-review → code-review
  - setup-matt-pocock-skills → setup-skills
  - wayfinder → pathfinder
  - ask-matt → ask-me
  - writing-great-skills → writing-great-skills
  - grill-me → interview-me
  - grill-with-docs → interview-me-with-docs
  - handoff → handoff
  - teach → teach
- Everywhere a forked skill's body references another forked skill by name (e.g. "invokes `/grilling`"), rewrite the reference to the new name (e.g. "invokes `/question`").

## Decisions so far

- [Chart the map](map.md) — scope = engineering + productivity (22 skills), same philosophy adapted to own setup, local-markdown tracker, mirror category layout, full rename map above, ask-me rewritten (not dropped) as personal router, keep all 22, no additions for now.
- [Ticket 01 — setup-skills](issues/01-setup-skills.md) — built `skills/engineering/setup-skills/SKILL.md` (+ `issue-tracker-{local,github,gitlab}.md`, `triage-labels.md`, `domain.md`). Kept all four tracker options (not local-only) since the skill runs per-repo and a GitHub/GitLab remote alone doesn't imply that's where issues live; sharpened the default to check for existing open issues on the remote, not just the remote's presence. Kept CONTEXT.md/ADR layout, triage label defaults, and the explore→present→confirm→write HITL flow unchanged from the original. Renamed in-body skill references (wayfinder→pathfinder, including `pathfinder:map`/`pathfinder:<type>` labels) but left the wayfinder ticket-type vocabulary (`research`/`prototype`/`grilling`/`task`) alone — that's ticket 21's call, not this one's.
- [Ticket 02 — question](issues/02-question.md) — built `skills/productivity/question/SKILL.md`. Kept the core loop (one question at a time, recommended answer, wait for confirmation, facts looked up not asked, no acting until confirmed) and Matt's "relentless" tone unchanged — this is the shared primitive `interview-me`, `interview-me-with-docs`, `triage`, `improve-architecture`, and `pathfinder` all inherit. Sharpened the `description` frontmatter with concrete, distinctive trigger phrases (not a negation clause, per `writing-great-skills`' Negation failure mode) so the rename to `/question` doesn't get model-invoked ambiguously. Left the `pathfinder:<type>` ticket-type vocabulary's "grilling" string alone (ticket 21's call, distinct taxonomy).
- [Ticket 03 — domain-modeling](issues/03-domain-modeling.md) — built `skills/engineering/domain-modeling/SKILL.md` (+ `CONTEXT-FORMAT.md`, `ADR-FORMAT.md`). Kept the `CONTEXT.md` + `docs/adr/` persisted-artifact layout unchanged, deferring to ticket 01's already-settled general doc-layout decision. Kept the adversarial challenge-terminology tone unchanged, matching the precedent ticket 02 set for `/question`. No in-body skill references or tracker plumbing to rename, so the fork is a verbatim port of the three files; skipped the source's `agents/openai.yaml` (plugin-packaging metadata, no precedent for it in this repo's deliverables so far).
- [Ticket 04 — investigate](issues/04-investigate.md) — built `skills/engineering/investigate/SKILL.md`. Made the source's generic findings-location line concrete for this repo's local-markdown tracker: `.scratch/<effort>/research/<topic-slug>.md` (sibling to that effort's `issues/`), falling back to `.scratch/research/<topic-slug>.md` when there's no active effort. Kept the "primary sources only, cited" discipline unchanged. Sharpened the `description` frontmatter (matching ticket 02's precedent for a same-weight rename) with a distinctive positive trigger — confirming a library/API's behavior against its docs — so it doesn't read close to `diagnosing-bugs`. Skipped the source's `agents/openai.yaml`, same call as ticket 03. Flagged for ticket 21 (`pathfinder`): when forked from `wayfinder`, its research-ticket step must fire `/investigate` subagents, not `/research`.
- [Ticket 05 — prototype](issues/05-prototype.md) — built `skills/engineering/prototype/SKILL.md` (+ `LOGIC.md`, `UI.md`, verbatim ports — no in-body cross-skill references to rename). Kept the two-branch split and the throwaway-code discipline unchanged. Rewrote rule 6's context-pointer step to point at a ticket file path per this repo's local-markdown tracker, not a URL. `/code-review`'s Spec pass caught that the actual ticket-Resolve mechanic (`## Answer`, `Status: resolved`, map pointer) is scoped to `/pathfinder` in `issue-tracker-local.md`, and that sibling fork `investigate` (ticket 04) correctly leaves that bookkeeping to `pathfinder` rather than doing it itself — `prototype`'s first draft had wrongly done the resolve itself; fixed so it only names the branch and states the verdict (commit message + telling the user), leaving `pathfinder` to resolve the ticket. Deliberately left out a hardcoded `/handoff` reference — ticket 10 isn't built yet and the bridge is already satisfied by the same artifacts (branch, question, ticket path) a resumption doc would need. Skipped `agents/openai.yaml`, same call as tickets 03/04.

- [Ticket 06 — codebase-design](issues/06-codebase-design.md) — built `skills/engineering/codebase-design/SKILL.md` (+ `DEEPENING.md`, `DESIGN-IT-TWICE.md`, verbatim ports). Asked directly (personal-taste questions, not derivable): kept the 7-term vocabulary (module, interface, depth, seam, adapter, leverage, locality) and the "design-it-twice" pattern unchanged, no additions/removals — matches the fidelity rule and lets not-yet-built `improve-architecture` and `tdd` reference this vocabulary as-is later. Skipped `agents/openai.yaml`, same call as tickets 03/04/05.
- [Ticket 07 — tdd](issues/07-tdd.md) — built `skills/engineering/tdd/SKILL.md` (+ `tests.md`, `mocking.md`, verbatim ports). Kept the red-green-refactor discipline, seam-selection guidance, and anti-patterns unchanged. The refactor-belongs-to-`code-review` cross-reference needed no rewrite: `code-review` is one of the rename-map entries that keeps its original name. Asked directly (personal-taste, not derivable): kept the skill framework-agnostic, no framework/tool opinions baked in, matching the original's generic examples. Skipped `agents/openai.yaml`, same call as tickets 03-06.
- [Ticket 08 — writing-great-skills](issues/08-writing-great-skills.md) — built `skills/productivity/writing-great-skills/SKILL.md` (+ `GLOSSARY.md`, verbatim ports). Deferred the as-is-vs-adjust question past ticket 01 as the ticket suggested, then checked against tickets 01-07's Decisions notes: they apply this doc's vocabulary (description sharpening vs. Negation, disclosed reference, skipping `agents/openai.yaml` as plugin-packaging metadata) without friction, so kept as-is — no lessons-learned adjustment earned its keep. Grepped both files for old skill names from the rename map; only hit was `tdd`, which keeps its name unchanged, so no cross-skill rename needed. Skipped `agents/openai.yaml`, same call as tickets 03-07.
- [Ticket 09 — resolving-merge-conflicts](issues/09-resolving-merge-conflicts.md) — built `skills/engineering/resolving-merge-conflicts/SKILL.md` (verbatim port). Asked directly (personal-taste, not derivable): kept the "always resolve from primary sources per hunk, never `--abort`" discipline unchanged, and added no personal rebase/merge preference or bail-to-human trigger. Standalone skill, no cross-skill references to rewrite. Skipped the source's `agents/` dir, same call as tickets 03-08.
- [Ticket 10 — handoff](issues/10-handoff.md) — built `skills/productivity/handoff/SKILL.md`. Asked directly: kept the OS temp dir save location unchanged (handoff docs are one-off disposable dumps, not persistent artifacts, so the `.scratch/`-everything convention doesn't extend to them); kept the "suggested skills" section, updated to reference this fork's own skill names. `/code-review`'s Spec pass caught that the first draft only constrained suggestions by directory (`skills/engineering/`, `skills/productivity/`) without naming any of this fork's renamed skills — too weak a reading of "updated to reference this fork's renamed skills"; fixed to name examples (`question`, `investigate`, `pathfinder`, `code-review`) and explicitly rule out the upstream skill names it was forked from. Skipped `agents/openai.yaml`, same call as tickets 03-09.
- [Ticket 11 — teach](issues/11-teach.md) — built `skills/productivity/teach/SKILL.md` (+ `MISSION-FORMAT.md`, `RESOURCES-FORMAT.md`, `LEARNING-RECORD-FORMAT.md`, `GLOSSARY-FORMAT.md`, verbatim ports). Asked directly (personal-taste, not derivable): kept the file layout and multi-session structure as-is (MISSION.md, RESOURCES.md, learning-records/, lessons/, assets/, NOTES.md), and kept "current directory" as the teaching workspace root unchanged from source — no fixed personal-notes default. No in-body cross-skill references to rewrite; teach is standalone. Skipped `agents/openai.yaml`, same call as tickets 03-10. `/code-review` found zero hard findings on both axes.

## Not yet specified

- Whether any brand-new skills (not in Matt's original 22) get added later — explicitly deferred, not ruled out.
- Whether a real external tracker (GitHub/GitLab Issues) replaces local-markdown later, and what that migration looks like for the forked ticket-based skills.

## Out of scope

- Matt Pocock's unpublished skills — everything under `skills/deprecated/`, `skills/in-progress/`, `skills/misc/`, `skills/personal/` in his source repo (not listed in `mattpocock-skills`' `plugin.json`, so never installed/available anyway). Scope is the 22 published skills only.
