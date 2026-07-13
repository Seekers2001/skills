---
"mattpocock-skills": patch
---

Bound `/implement`'s review/fix loop to two review runs. It now performs one initial review, at most one repair pass, and one confirmation review; anything still open returns to the user instead of silently starting a third cycle.
