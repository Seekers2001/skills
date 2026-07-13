---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work.

The review loop is bounded to two review runs:

1. Run `/code-review` once. If both axes have no findings, the review is complete.
2. Otherwise, fix every actionable finding and run the relevant tests again.
3. Run `/code-review` once more as confirmation.
4. If the confirmation review finds anything new or unresolved, stop and ask the user what to do next. Report each remaining finding, what changed between reviews, and the latest test evidence. Continue only with explicit user direction.

The confirmation review is the final automatic review. A third review/fix cycle is a new decision, not part of `/implement`.

Commit your work to the current branch.
