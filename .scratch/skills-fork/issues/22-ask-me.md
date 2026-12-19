Type: grilling
Status: resolved
Blocked by: 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21

## Question

Fork `engineering/ask-matt` as `ask-me`, rewritten as a personal router (not a straight port — confirmed 2026-08-02 this should be your own router, not Matt's). Source: `.../skills/engineering/ask-matt/SKILL.md`.

This is deliberately last — it's a router/FAQ over the *entire* finished skill set, so it can't be meaningfully written until every other skill in this fork exists under its final name. Decide:

- What situations should route to what skill — rebuild Matt's routing logic using this fork's 21 other (renamed) skills, dropping any aihero.dev-specific opinions/links that don't apply to you.
- Keep `disable-model-invocation: true` (user-invoked only), matching the original?
- Anything you personally get confused about/forget which skill to reach for — bias the router's coverage toward those cases.

Write `skills/engineering/ask-me/SKILL.md` in this repo.

## Answer

Built `skills/engineering/ask-me/SKILL.md`. Asked directly (personal-taste, not derivable): kept `disable-model-invocation: true` unchanged, matching the original — user-invoked only. Asked which of the 21 other skills get personally confused: `/investigate` vs `/diagnosing-bugs`, and `/improve-architecture` vs `/codebase-design` vs `/tdd` — biased the router's coverage toward both. Rebuilt the routing logic (not a straight port): renamed every skill reference per the map's rename table, dropped the aihero.dev "smart zone" link and its `~120k tokens` figure in favor of a link-free description of degraded reasoning, and added `/resolving-merge-conflicts` — a real gap in the original `ask-matt`, which never routed to it at all. Added an explicit contrast paragraph for `/investigate` vs `/diagnosing-bugs` ("why is this failing" vs "what does this actually do"), and reworked the "Codebase health" section for the second confusion cluster. `/code-review`'s Standards pass caught that the first draft of that section asserted a fixed pipeline (`/improve-architecture` → `/codebase-design` → `/tdd`) that doesn't match `/improve-architecture`'s actual step 3 (it hands off to `/interview-me-with-docs` directly, with `/codebase-design` only an optional sub-step inside that interview) — fixed to describe the real relationship and end on a rule-of-thumb instead of an invented chain. `/code-review`'s Spec pass confirmed all 21 other skills are covered under their new names, the aihero.dev drop is clean, and both confusion pairs get real disambiguating text; its only other finding was this ticket's own bookkeeping gap, now closed.

> Note: this skill was later renamed `skill-help` and moved to `skills/general/skill-help/` (ticket 26).
