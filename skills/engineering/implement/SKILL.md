---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

Before changing code, load the ticket's parent spec and each linked **Source
decision**, when present. The ticket is the unit of work, but those upstream
references are its constraints. If a source is missing, stale, or conflicts
with the ticket, stop and surface the mismatch instead of guessing which is
authoritative.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, use /code-review to review the work. Pass it the originating ticket,
parent spec, and source decisions so the Spec axis can check the complete chain.

Commit your work to the current branch.
