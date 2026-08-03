Type: grilling
Status: resolved
Blocked by: 18

## Question

Fork `engineering/diagnosing-bugs` as `diagnosing-bugs` (name unchanged). Source: `.../skills/engineering/diagnosing-bugs/SKILL.md`.

6-phase hard-bug/perf diagnosis loop (build feedback loop, reproduce/minimise, hypothesize, instrument, fix + regression test, cleanup + post-mortem). Hands its post-mortem to `improve-architecture` when no good test seam exists, so it's sequenced right after that ticket. Decide:

- Keep the 6-phase structure and the "proceed without the user if AFK, ranking your own hypotheses" default as-is?
- Confirm the hand-off to `/improve-architecture` (renamed) is updated in the body.
- Keep `hitl-loop.template.sh` as the last-resort human-loop mechanism, or replace with something else for this fork?

Write `skills/engineering/diagnosing-bugs/SKILL.md` in this repo.

## Answer

Built `skills/engineering/diagnosing-bugs/SKILL.md` (+ `scripts/hitl-loop.template.sh`, verbatim port). Kept the 6-phase structure and the "proceed without the user if AFK, ranking your own hypotheses" default unchanged — fidelity rule, matching the precedent every prior ticket (03-18) has set of keeping mechanics unchanged absent a repo-specific reason to diverge. Confirmed the Phase 6 hand-off: rewrote `/improve-codebase-architecture` → `/improve-architecture`, matching the rename map and the now-built target at `skills/engineering/improve-architecture/SKILL.md`. Kept `hitl-loop.template.sh` as the last-resort HITL mechanism, byte-identical to source — no repo-specific reason to replace it, and it's already generic (edit-the-steps template) rather than tied to Matt's own environment. Skipped `agents/openai.yaml`, same call as tickets 03-18. `/code-review` came back clean on both axes — only finding was this ticket's own bookkeeping gap (still `Status: open`, no `## Answer`), now closed.
