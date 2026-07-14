---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, run /code-review once as the review gate. Resolve clear spec or documented-standard violations and rerun the relevant checks. The gate is complete when the review finds no clear violations or those checks pass; surface remaining judgement calls to the user.

Commit your work to the current branch.
