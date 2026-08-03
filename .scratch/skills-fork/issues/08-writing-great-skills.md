Type: grilling
Status: resolved

## Question

Fork `productivity/writing-great-skills` as `writing-great-skills` (name unchanged). Source: `.../skills/productivity/writing-great-skills/SKILL.md`.

Meta reference doc (leading words, information hierarchy, granularity, failure modes) — this map's own Notes point every other ticket at it, so it's worth getting solid early, though it has no hard blockers itself. Decide:

- Keep the guidance as-is (it's authorship advice, largely tool-agnostic), or adjust anything to reflect lessons learned once a few of this fork's own skills are written (may be worth revisiting after ticket 01 lands rather than finalizing first)?

Write `skills/productivity/writing-great-skills/SKILL.md` in this repo.

## Answer

- **Keep as-is.** Deferred past ticket 01 as suggested, and now checked against seven landed tickets (01-07): their own Decisions notes actively apply this doc's vocabulary without friction — description sharpening against the Negation failure mode (tickets 02, 04), disclosed reference via context pointers (03, 05, 06, 07), skipping `agents/openai.yaml` as plugin-packaging metadata rather than skill content (03-07). No adjustment earned its keep; the guidance is genuinely tool-agnostic authorship advice, not Matt-specific branding.
- Verbatim port of `SKILL.md` and its disclosed `GLOSSARY.md` — grepped both for old skill names from the rename map (only hits were `tdd`, which keeps its name unchanged, so no rewrite needed). No cross-skill renames to make in this one.
- Skipped the source's `agents/openai.yaml`, same call as tickets 03-07 (plugin-packaging metadata, no precedent for it in this repo's deliverables).

Written: `skills/productivity/writing-great-skills/SKILL.md`, `GLOSSARY.md`.
