---
name: grill-with-docs
description: A relentless interview to sharpen a plan or design, which also creates docs (ADR's and glossary) as we go.
disable-model-invocation: true
---

Run a `/grilling` session, using the `/domain-modeling` skill.

As implementation-relevant answers resolve, preserve them in one lightweight
**decision ledger** for the effort. This is separate from the domain glossary
and ADRs: `CONTEXT.md` remains vocabulary-only, and a decision still becomes an
ADR only when it meets the `/domain-modeling` threshold.

Use the configured issue tracker as the ledger's home. For a local-markdown
tracker, write `.scratch/<feature-slug>/decisions.md`; for a real tracker,
create one issue for the effort's decision ledger. If no tracker is configured,
fall back to the local-markdown path.

Give each materially resolved answer a stable local identity (`D-001`,
`D-002`, ...), and record:

- a short name;
- the original question and resolved answer;
- the normalized, testable requirement;
- any explicit constraints or negative requirements;
- its status: `current`, `revised`, `deferred`, or `superseded`;
- a pointer to the answer or artifact that resolved it, when one exists.

Update records as answers change; never silently replace or delete an older
record. Revised and superseded records point to their successor. Do not record
exploratory discussion that never became a decision.
