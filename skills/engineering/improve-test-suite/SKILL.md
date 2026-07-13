---
name: improve-test-suite
description: Review a test suite as a portfolio of behavioural protection, then safely prune or strengthen the findings the user chooses.
disable-model-invocation: true
---

# Improve Test Suite

Treat the test suite as a **portfolio of behavioural protection**. Every test pays maintenance and runtime cost; it earns its place by contributing unique confidence in observable behaviour.

This is conservative maintenance. A suspected duplicate is a review candidate, not permission to delete it.

## 1. Scope the portfolio

Take the module, test file, or workflow the user named. If no scope was named, inspect the test configuration and recent commits, then choose one actively changing suite rather than scanning the whole repository evenly.

Read the repository's test conventions, runner configuration, standard commands, and the production seams exercised by the selected tests. Record the exact targeted test command before making recommendations.

## 2. Inventory protection, not functions

Group the selected tests by the observable behaviour they protect. For each group, identify:

- the behaviour contract and user-visible failure it prevents;
- the layer exercised: unit, integration, contract, end-to-end, or smoke;
- which collaborators are real and which are mocked or faked;
- the standard command that proves the test is collected;
- whether the same protection exists elsewhere.

Do not mirror every test function into the inventory. Several examples may be one protection; one large test may protect several independent behaviours.

## 3. Judge unique signal

Read both the test and the production path before classifying it. Evaluate:

- **Falsifiability** — would a meaningful regression make the assertion fail, or is it tautological?
- **Behaviour focus** — does it assert an observable contract instead of call counts and private structure?
- **Unique signal** — does it cover a distinct rule, boundary, failure shape, or integration path?
- **Reality** — are mocks replacing cheap internal collaborators and hiding the path that matters?
- **Currency** — do its name, setup, comments, and assertions still agree with current behaviour?
- **Cost** — runtime, flakiness, setup complexity, and maintenance burden relative to the signal.

Keep security boundaries, compatibility behaviour, business invariants, and real bug regressions unless stronger evidence proves the same failure shape is protected elsewhere.

## 4. Present the portfolio review

Return findings in this order:

1. **Keep** — high-signal protection whose role should remain explicit.
2. **Strengthen or rewrite** — valuable intent weakened by implementation-detail assertions, stale semantics, or excessive mocking.
3. **Consolidate or remove** — overlapping protection with a named stronger test that preserves the same failure signal.
4. **Missing protection** — behaviour or a real bug shape with no executable evidence.
5. **Needs investigation** — uncertain cases where evidence is insufficient for a safe recommendation.

For every finding include the test paths/names, protected behaviour, evidence, confidence, suggested action, and the exact command that would validate the change. For consolidation or removal, name the surviving test and explain how it catches the same regression.

End with one recommended first change and ask the user which findings to apply. Do not modify tests before the user chooses.

## 5. Apply selected changes safely

For each user-approved finding:

1. Run the targeted command and capture the green baseline.
2. State the behavioural protection that must survive.
3. Change only the tests and their test-only fixtures or helpers.
4. Run the targeted command again, then the repository's standard suite.
5. Show how the surviving or replacement assertion still goes red for the regression it protects. Use a temporary local mutation when practical, and revert that mutation immediately after the proof.

A production change discovered during this work becomes a separate implementation task; do not smuggle it into test-suite maintenance.

The work is complete when every changed or removed test maps to surviving behavioural protection, the targeted and standard suites pass, the working tree contains no temporary mutation, and no production file changed.
