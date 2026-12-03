---
name: to-spec
description: "Turn the current conversation into a spec and publish it to the project issue tracker: no interview, just synthesis of what you've already discussed."
disable-model-invocation: true
---

This skill takes the current conversation context and codebase understanding and produces a spec. Do NOT interview the user; just synthesize what you already know.

The issue tracker and triage label vocabulary should have been provided to you. If not, tell the user to run `/setup-matt-pocock-skills`.

## Process

1. Explore the repo to understand the current state of the codebase, if you haven't already. Read `docs/agents/verification.md` if it exists. Use the project's domain glossary vocabulary throughout the spec, and respect any ADRs in the area you're touching.

2. Sketch out the seams, input domains, and invariants that will verify the feature:

   - **Seams**: prefer existing seams to new ones, at the highest point possible. The fewer seams across the codebase, the better: the ideal number is one.
   - **Input domains and invariants**: for each seam, define the classes of valid and boundary/fault inputs and the invariants that must hold across them (verified via integration, property-based, or fuzz tests rather than isolated unit examples).
   - **Local simulation**: when a local simulation exists, note which fixtures, faked external boundaries, or probes will exercise the change end to end.

Check with the user that these seams and invariants match their expectations.

3. Write the spec using the template below, then publish it to the project issue tracker. Apply the `ready-for-agent` triage label - no need for additional triage.

<spec-template>

## Problem Statement

The problem that the user is facing, from the user's perspective.

## Solution

The solution to the problem, from the user's perspective.

## User Stories

A LONG, numbered list of user stories. Each user story should be in the format of:

1. As an <actor>, I want a <feature>, so that <benefit>

<user-story-example>
1. As a mobile bank customer, I want to see balance on my accounts, so that I can make better informed decisions about my spending
</user-story-example>

This list of user stories should be extremely extensive and cover all aspects of the feature.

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

Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it within the relevant decision and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.

## Testing Decisions

A list of testing decisions that were made. Include:

- What makes a good test here (verify invariants across input domains at external seams, never internal unit scaffolding)
- Pre-agreed seams, their input domains (valid and boundary/fault classes), and the invariants asserted across them (integration, property-based, or fuzz tests)
- Local simulation coverage, when configured: fixtures, faked external boundaries, and probes used to verify the running system
- Prior art for the tests in the codebase

## Out of Scope

A description of the things that are out of scope for this spec.

## Further Notes

Any further notes about the feature.

</spec-template>
