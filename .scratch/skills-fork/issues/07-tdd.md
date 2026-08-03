Type: grilling
Status: resolved

## Question

Fork `engineering/tdd` as `tdd` (name unchanged). Source: `.../skills/engineering/tdd/SKILL.md`.

Invoked by `implement`; explicitly defers refactoring to `code-review`. Decide:

- Keep the red-green-refactor discipline, seam-selection guidance, and anti-patterns as-is?
- Keep the explicit split where refactoring belongs to the `code-review` stage, not this skill (confirm the fork still cross-references `code-review` by its new name, unchanged)?
- Any personal testing conventions/framework opinions to bake in, or keep it framework-agnostic like the original?

Write `skills/engineering/tdd/SKILL.md` in this repo.

## Answer

- **Discipline/seams/anti-patterns**: kept as-is. Matches the map's fidelity rule and the precedent set by tickets 02-06 (verbatim port, no rebrand).
- **Refactor-to-`code-review` split**: kept unchanged. `code-review` is one of the rename-map entries that keeps its original name (`code-review → code-review`), so the source's cross-reference needed no rewrite — confirmed, not changed.
- **Framework opinions**: asked directly — kept framework-agnostic, matching the original's generic TypeScript/jest-ish examples with no named tool.
- Ported `SKILL.md`, `tests.md`, and `mocking.md` verbatim. Skipped the source's `agents/openai.yaml`, same call as tickets 03-06.

Written: `skills/engineering/tdd/SKILL.md`, `tests.md`, `mocking.md`.
