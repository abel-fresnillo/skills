Type: grilling
Status: resolved

## Question

Fork `productivity/handoff` as `handoff` (name unchanged). Source: `.../skills/productivity/handoff/SKILL.md`.

Compacts a conversation into a doc for a fresh session; bridges into/out of `prototype` detours. Decide:

- Keep writing to the OS temp dir, or point it at a repo-local scratch location instead (more consistent with this fork's local-markdown-everything approach)?
- Keep the "suggested next skills" section, updated to reference this fork's renamed skills?

Write `skills/productivity/handoff/SKILL.md` in this repo.

## Answer

- **Save location**: asked directly — kept the OS temp dir, unchanged from the original. Handoff docs are one-off, disposable conversation dumps, not persistent artifacts like tickets/research/ADRs, so the `.scratch/`-everything convention (`investigate`'s precedent) doesn't extend to them; keeping them out of the repo tree avoids git noise from redacted-but-still-personal summaries.
- **Suggested skills section**: kept, per the ticket's lean. The original had no hardcoded skill names to rewrite (it's a generic instruction, not a list), so the fork adaptation is a constraint instead: suggestions must draw only from this repo's own skill set, never name an upstream Matt Pocock skill the fresh agent won't have installed.
- Ported the rest of the mechanics verbatim (redaction, no-duplication-with-other-artifacts, argument-hint tailoring). Skipped the source's `agents/openai.yaml`, same call as tickets 03-09.

Written: `skills/productivity/handoff/SKILL.md`.
