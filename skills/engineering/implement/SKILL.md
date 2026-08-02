---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

When acting on review findings before committing, classify each finding first:

- For a documented-standard or refactoring finding, apply the fix and rerun the relevant checks. Do not add a test for a change that cannot affect observable behaviour.
- For an observable behavioural or spec defect, return to /tdd before changing the implementation. Add or adapt a regression test at a pre-agreed seam, watch it fail against the reviewed implementation, then fix the defect and watch the test pass.
- If no correct pre-agreed seam can reproduce the defect, state that limitation instead of writing a shallow test, and hand the architectural concern to /improve-codebase-architecture.

After applying any fixes, rerun the relevant focused checks and the full test suite.

Commit your work to the current branch.
