Quickstart:

```bash
npx skills add mattpocock/skills --skill=improve-test-suite
```

```bash
npx skills update improve-test-suite
```

[Source](https://github.com/mattpocock/skills/tree/main/skills/engineering/improve-test-suite)

## What it does

`improve-test-suite` reviews a selected test suite as a portfolio of behavioural protection, showing which tests earn their cost, which should be strengthened, which overlap, and which important behaviours have no protection. After you choose findings, it can consolidate, rewrite, or remove tests while proving the surviving behaviour still has executable coverage.

It never treats a similarity score or a green suite as permission to delete. Every removal must name the stronger surviving test and the regression signal it preserves.

## When to reach for it

You invoke this by typing `/improve-test-suite` — the agent won't reach for it on its own.

Reach for it when a test area has accumulated duplicate examples, internal mocks, stale names, slow setup, or coverage-driven tests whose value is unclear. It is periodic maintenance, not the way to build a new feature: use [tdd](https://aihero.dev/skills-tdd) when the required behaviour is new or a bug still needs its first regression test.

## Unique signal

The skill's leading idea is **unique signal**. A test earns its place when it catches a meaningful regression that the rest of the portfolio would miss. It reads the production path before judging the test, distinguishes observable behaviour from private implementation, and weighs runtime, flakiness, and maintenance cost against that signal.

The review groups tests by protection rather than copying every function into a checklist. Findings are split into keep, strengthen, consolidate, missing protection, and needs investigation, with evidence and a validation command for each.

## Safe pruning

The first pass is read-only and stops for your selection. Approved changes begin from a green baseline, preserve a named behaviour contract, rerun targeted and standard suites, and — where practical — use a temporary mutation to prove the surviving assertion can still go red. Production changes are split into separate implementation work.

## It's working if

- every removal points to a stronger surviving protection;
- test intent is stated as observable behaviour;
- before/after commands and red-signal evidence are visible;
- no production file changes during test maintenance.

## Where it fits

`improve-test-suite` is periodic codebase health work. It complements [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture), which surveys module design, and [tdd](https://aihero.dev/skills-tdd), which creates new protection one red-green slice at a time. When you're unsure which skill or flow fits, [ask-matt](https://aihero.dev/skills-ask-matt) routes you.
