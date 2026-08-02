---
"mattpocock-skills": patch
---

Preserve source decisions across the engineering flow.

`grill-with-docs` now records implementation-relevant answers in a lightweight
decision ledger, while resolved Wayfinder tickets keep their tracker identity.
`to-spec` and `to-tickets` carry those canonical references downstream, and
`implement` plus `code-review` surface missing, stale, weakened, or conflicting
sources instead of reconstructing them from session memory.
