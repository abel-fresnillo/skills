Type: grilling
Status: resolved
Blocked by: 02, 03, 06

## Question

Fork `engineering/improve-codebase-architecture` as `improve-architecture`. Source: `.../skills/engineering/improve-codebase-architecture/SKILL.md`.

Scans the codebase for "deepening opportunities," presents an HTML report, then grills through the chosen candidate — using `codebase-design` vocabulary, `question`, and `domain-modeling`. Also the hand-off target from `diagnosing-bugs`, and it feeds a picked candidate back into `interview-me-with-docs`. Decide:

- Keep the HTML-report presentation format as-is?
- Keep the "design-it-twice" pattern from `codebase-design` as an option here?
- Confirm renamed cross-references (`/codebase-design`, `/question`, `/domain-modeling`, `/interview-me-with-docs`) are all updated in the body.

Write `skills/engineering/improve-architecture/SKILL.md` in this repo.

## Answer

- **HTML-report format**: kept as-is — `HTML-REPORT.md` ported byte-for-byte (Tailwind/Mermaid CDN scaffold, candidate-card shape, diagram patterns, glossary-term tone rules). Matches the map's fidelity rule; nothing repo-specific requires a different presentation format.
- **design-it-twice**: kept as an option, unchanged — step 3's last bullet still reads "Run the `/codebase-design` skill and use its design-it-twice parallel sub-agent pattern," matching ticket 06's already-settled decision to keep that pattern in `codebase-design` unchanged.
- **Renamed cross-references**: `/codebase-design` and `/domain-modeling` keep their names per the rename map (no rewrite needed); `/grilling` → `/question` throughout. Went one step further than a literal rename, though: since `/interview-me-with-docs` (ticket 17) is now built and its own body is exactly "run `/question` using `/domain-modeling`" — identical in substance to this skill's step 3 preamble — step 3 was rewritten to invoke `/interview-me-with-docs` directly instead of re-stating "run `/question`... also run `/domain-modeling` for side effects" inline. This is the literal design intent named in this ticket's own body ("it feeds a picked candidate back into `interview-me-with-docs`"), not a redesign: the architecture-specific triggers (naming a module after an undocumented concept, sharpening a fuzzy term, offering an ADR on rejection) are kept as additional rules layered on top of what the composed skill already does generically, so no behavior from the source is lost.
- **Code review**: `/code-review` (Standards + Spec axes) came back clean on both — no hard violations, no scope creep, no missing/wrong requirements in either file. Standards flagged one mild Duplication judgement call (the step-3 sentence restates in passing how `interview-me-with-docs` works rather than pointing at it as sole authority) — left as-is, since it explains why the architecture-specific triggers layer "on top of that" and doesn't rise to a fix-worthy duplication. Both axes flagged this same ticket-bookkeeping gap (no `## Answer`, still `Status: open`) as the only real finding — this section and the map.md entry close that out.

Written: `skills/engineering/improve-architecture/SKILL.md` (+ `HTML-REPORT.md`).
