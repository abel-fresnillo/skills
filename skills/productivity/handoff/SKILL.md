---
name: handoff
description: Save the current conversation as a handoff document for another agent to pick up in a fresh session.
argument-hint: "What will the next session be used for?"
disable-model-invocation: true
---

Write a handoff document summarising the current conversation so a fresh agent can continue the work. Save it to a stable location outside both the current workspace and any session-scoped temp or scratchpad directory — neither the repo (git noise from personal, redacted summaries) nor a per-session temp dir (a fresh session won't share it) works. Use a fixed, non-session-scoped directory such as `~/.claude/handoffs/<repo-slug>/`, creating it if needed.

After saving, print the full absolute path back to the user — the next session needs it to pick up the thread.

If this handoff is reporting back into a thread that already exists (e.g. closing out a `/prototype` detour) rather than branching into a brand-new one, lead with the finding or verdict, not full context — the original thread already has that. State what was learned and where the artifact lives (branch, file), so it can be pasted straight into that thread.

Include a "suggested skills" section in the document, which suggests skills that the agent should invoke — by this fork's own names (e.g. `question`, `investigate`, `pathfinder`, `code-review`), never the names of the upstream skills this repo was forked from.

Do not duplicate content already captured in other artifacts (specs, plans, ADRs, issues, commits, diffs). Reference them by path or URL instead.

Redact any sensitive information, such as API keys, passwords, or personally identifiable information.

If the user passed arguments, treat them as a description of what the next session will focus on and tailor the doc accordingly.
