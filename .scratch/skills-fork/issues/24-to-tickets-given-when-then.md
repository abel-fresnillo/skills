Type: task
Status: resolved
Blocked by: 23

## Question

Post-map amendment, companion to ticket 23. `to-tickets/SKILL.md`'s acceptance-criteria templates (`<local-ticket-template>` and `<issue-template>`) currently use plain `- [ ] Criterion 1` bullets. The user's pasted Anthropic-best-practices note flags this directly: "it's worth having each ticket explicitly carry its acceptance criteria in a test-able form (given/when/then works well) — that's what step 3 [write failing tests] above needs to actually write meaningful tests rather than vague ones."

Decide: change the bullet format to Given/When/Then in both templates? Add guidance text, or let the format itself carry the instruction?

## Answer

Changed both `<local-ticket-template>` and `<issue-template>` in `skills/engineering/to-tickets/SKILL.md` so acceptance-criteria bullets read `- [ ] Given <context>, when <action>, then <expected outcome>` instead of `- [ ] Criterion 1`. Added one line under "Draft vertical slices" (step 3) instructing that each criterion be phrased in Given/When/Then form specifically because `/implement`'s red step turns each one directly into a test — this closes the loop ticket 23 opened (red step needs a testable oracle, not a vague bullet). No other part of `to-tickets` needed a change: the "quiz the user before publishing" gate and tracer-bullet slicing default (ticket 13's already-settled calls) are unaffected by this, since it's a phrasing change to the acceptance-criteria bullets only, not a process change.
