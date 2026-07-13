Quickstart:

```bash
npx skills add mattpocock/skills --skill=review-docs
```

```bash
npx skills update review-docs
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/review-docs)

## What it does

`review-docs` audits documentation as claims about the repository, then reports drift, contradictions, duplicate ownership, misplaced detail, orphaned docs, and stale agent instructions with evidence and patch-ready remediation.

It is deliberately read-only. The skill separates review from repair so a human can inspect the evidence before any documentation changes land.

## When to reach for it

You invoke this by typing `/review-docs` — the agent won't reach for it on its own.

Reach for it when documentation has survived several implementation cycles, onboarding guidance feels unreliable, agent instructions keep growing, or before a release where stale commands and architecture claims would be costly. For deciding what a new feature should be, use [grill-with-docs](https://aihero.dev/skills-grill-with-docs) instead; that skill creates and sharpens decisions, while this one audits existing claims.

## Claim against evidence

The skill's unit is a **claim**: a path exists, a command works, a default has a value, a module owns a responsibility. Each finding must pair the documented claim with repository evidence that supports or contradicts it. A missing search result is widened before it becomes a finding, and uncertainty is reported separately from confirmed drift.

Deterministic checks come first — paths, commands, links, symbols, and configuration keys — before semantic questions such as whether two documents own the same fact or an instruction has become sediment. The repository's own conventions set the standard; the audit never installs a foreign docs framework.

## It's working if

- every finding cites the document and the repository evidence;
- confirmed drift and human judgement calls are visibly separate;
- remediation is concrete enough to review as a patch;
- the working tree is unchanged after the audit.

## Where it fits

`review-docs` is periodic codebase health work, alongside [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture): one audits the repository's written claims, the other looks for structural code improvements. It complements [grill-with-docs](https://aihero.dev/skills-grill-with-docs), which records new domain language and decisions. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
