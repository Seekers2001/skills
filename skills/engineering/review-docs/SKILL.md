---
name: review-docs
description: Audit documentation against the repository and report evidence-backed drift without changing files.
disable-model-invocation: true
---

# Review Docs

Audit documentation as claims about a real repository. The repository's own conventions define what good documentation looks like; this skill checks alignment rather than imposing a new documentation system.

The review is read-only. Produce findings and patch-ready remediation, then let the user decide what to change.

## 1. Pin the scope

Use the path or document set the user named. If none was named, include the repository's entry-point docs, agent instructions, architecture records, and documentation tree.

State what is in scope and what is excluded before judging it. The scope is pinned when every document being reviewed belongs to an explicit role such as entry point, instruction, architecture decision, concept, reference, or generated output.

## 2. Find the repository's truth

Read the repository's own instructions and contribution rules first. Then locate the evidence each documentation role is expected to describe:

- source and configuration for behaviour and defaults;
- tests and CI for executable guarantees;
- package manifests and scripts for commands;
- accepted ADRs or equivalent records for architectural intent;
- git history only when the current tree cannot explain a claim.

Prefer a declared source of truth. When two documents own the same fact, treat that duplication as a finding rather than choosing one silently.

## 3. Run the cheap pass

Check deterministic claims before semantic ones:

- referenced paths, symbols, commands, links, and configuration keys exist;
- command examples match the repository's actual scripts and package manager;
- generated or versioned facts match their source;
- instruction files do not point to deleted or renamed material.

Use existing repository checks when available. Do not install tools or mutate the working tree for an audit.

An empty search is not evidence that a claim is false. Widen the search across aliases, generated files, and the actual definition before reporting absence.

## 4. Run the alignment pass

For every in-scope document, compare its claims with the evidence appropriate to its role. Look for:

- **Drift** — documented behaviour, structure, commands, or defaults no longer match the repository.
- **Contradiction** — two current sources give incompatible guidance.
- **Duplicate ownership** — a changing fact has more than one authoritative home.
- **Wrong layer** — volatile implementation detail sits in an entry point or permanent rule, while durable guidance is buried in a transient artifact.
- **Orphans** — a maintained document has no route from an entry point or instruction file.
- **Instruction sediment** — agent instructions contain stale, repeated, or non-actionable rules that dilute the rules that still matter.

Distinguish observed facts from inference. If the repository cannot prove which source is current, record an uncertainty for the user instead of inventing a verdict.

## 5. Report, then stop

Return:

```markdown
## Documentation alignment report

### Scope
- Reviewed: ...
- Excluded: ...

### Findings
- [P0/P1/P2] `path:line` — concise problem
  - Claim: what the document says
  - Evidence: what the repository shows
  - Impact: what this can mislead
  - Remediation: exact replacement, move, deletion, or patch sketch

### Confirmed aligned
- Claims checked and supported by evidence

### Needs a human decision
- Conflicts the repository cannot resolve from evidence
```

P0 means the docs can cause destructive, insecure, or unrecoverable action. P1 means a user or agent can follow the docs and get a wrong result. P2 means maintainability, navigation, or clarity debt.

The audit is complete when every in-scope document is accounted for, every finding cites both a claim and repository evidence, and every uncertainty is separated from confirmed drift. Do not apply the remediation during this skill.
