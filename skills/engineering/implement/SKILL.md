---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets, one ticket at a time.

## Process

### 1. Load context

Read the ticket (or spec section) being implemented in full, including its acceptance criteria. Pull in relevant existing code and conventions — `CLAUDE.md`, ADRs, style guides — so the implementation doesn't improvise against the spec.

### 2. Branch

Create a new branch for this ticket before writing any code. This isolates the work and gives a clean rollback point.

### 3. Red

Use /tdd at pre-agreed seams. Turn each of the ticket's Given/When/Then acceptance criteria into a test, run it, and confirm it fails for the expected reason before writing any implementation.

### 4. Commit the failing test(s)

A checkpoint before implementation begins.

### 5. Green

Write the minimum code needed to pass the tests, iterating until the suite is green. Don't edit the tests written in step 3 to force a pass — if a test is wrong, fix it deliberately and say so, not by weakening the assertion.

### 6. Automated checks

Run typechecking, linting, formatting, and the full test suite. Fix anything these catch before moving on — this is cheap, mechanical feedback that shouldn't be left for code review.

### 7. Refactor

With the suite green and checks passing, clean up the implementation behind that safety net. This happens here, before code review — not during it.

### 8. Code review

Once green, checked, and refactored, use /code-review to review the diff.

### 9. Commit the implementation

Commit the ticket's work to the branch.

### 10. Update docs (if needed)

If the change affects documented behavior, decisions, or workflows, update the relevant docs as part of this ticket, not as a follow-up.

Move to the next ticket once this one is done.
