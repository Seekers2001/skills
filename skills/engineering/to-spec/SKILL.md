---
name: to-spec
description: Turn the current conversation into a structured spec and publish it to the project issue tracker — no interview, just synthesis of what you've already discussed.
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a structured spec. Do NOT interview the user — just synthesize what you already know.

The issue tracker and triage label vocabulary should have been provided to you — run `/setup-matt-pocock-skills` if not.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams at which you're going to test the feature. Existing seams should be preferred to new ones. Use the highest seam possible. If new seams are needed, propose them at the highest point you can. The fewer seams across the codebase, the better - the ideal number is one.

Check with the user that these seams match their expectations.

3. Build the capability map before writing the detailed sections:

- For user-facing work, map navigation or entry point → module or page → action, view, filter, or state.
- For service or architectural work, map capability → public interface → observable behaviour or invariant.
- Keep the levels explicit. A container, page, action, status, permission, and cross-cutting rule are different kinds of thing and must not appear as peer modules.
- Include only capabilities already established in the conversation or codebase. A gap stays a named gap; the map is not permission to design new scope.

The map is complete when every established functional requirement has one obvious home, and no later section introduces a capability that the map does not show.

4. Write the spec using the template below, then publish it to the project issue tracker. Use only the sections the work earns; never invent content to fill the template. Apply the `ready-for-agent` triage label - no need for additional triage.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## Capability Map

An at-a-glance hierarchy of what will exist when the work is done. Choose the representation that matches the work:

- User-facing product: entry point or navigation → module or page → actions, views, filters, and states.
- Service or architectural change: capability → public interface → observable behaviours and invariants.

Label the levels where their kind is not obvious. Keep permissions, audit, retention, security, and other cross-cutting rules out of the feature hierarchy; capture them under Functional Requirements instead.

## Functional Requirements

Group requirements under the top-level capabilities from the map. Describe externally observable behaviour, not implementation tasks. Keep requirements at a consistent level of granularity, and put cross-cutting rules in their own subsection rather than presenting them as features.

When the work has a workflow or lifecycle, include the sequence, states, transition owner, preconditions, and result. When multiple roles are involved, include their read, write, approval, and visibility boundaries.

## User Stories

A numbered list of distinct actor goals and important boundary behaviours. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

Coverage matters; length does not. Do not create a separate story merely to restate every field, state, metric, technical decision, or functional requirement. If the work has no meaningful user actor, omit this section and let the capability map, functional requirements, and implementation decisions carry the spec.

## Implementation Decisions

A list of implementation decisions that were made. This can include:

- The modules that will be built/modified
- The interfaces of those modules that will be modified
- Technical clarifications from the developer
- Architectural decisions
- Schema changes
- API contracts
- Specific interactions

Do NOT include specific file paths or code snippets. They may end up being outdated very quickly.

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts — not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- A description of what makes a good test (only test external behavior, not implementation details)
- Which modules will be tested
- Prior art for the tests (i.e. similar types of tests in the codebase)

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
