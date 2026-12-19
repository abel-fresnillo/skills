Type: grilling
Status: resolved

## Question

Fork `productivity/teach` as `teach` (name unchanged). Source: `.../skills/productivity/teach/SKILL.md`.

Standalone multi-session teaching workspace (MISSION.md, lessons, reference docs, learning records). Decide:

- Keep the file layout and multi-session structure as-is?
- Where should teaching workspaces live for this fork (repo-local vs. a personal notes location)?

Write `skills/productivity/teach/SKILL.md` in this repo.

## Answer

Asked directly (personal-taste, not derivable): keep the file layout and multi-session structure as-is (verbatim port — MISSION.md, RESOURCES.md, learning-records/, lessons/, assets/, NOTES.md, and the four `*-FORMAT.md` disclosed-reference files). Keep "current directory" as the teaching workspace root, matching source behavior unchanged — no fixed personal-notes default. Built `skills/productivity/teach/SKILL.md` + `MISSION-FORMAT.md`, `RESOURCES-FORMAT.md`, `LEARNING-RECORD-FORMAT.md`, `GLOSSARY-FORMAT.md`. No in-body cross-skill references to rewrite (teach is standalone). Skipped `agents/openai.yaml`, same call as tickets 03-10. `/code-review` found zero hard findings on both Standards and Spec axes; two cosmetic notes (a Philosophy/detail restatement, a stray `[[wiki-link]]` in `LEARNING-RECORD-FORMAT.md`) both inherited unchanged from upstream.

> Note: the `teach` skill built here was later removed (commit 59c1b2d); see ticket 25.
