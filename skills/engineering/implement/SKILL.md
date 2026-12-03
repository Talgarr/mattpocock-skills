---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Read `docs/agents/verification.md` if it exists for this repo's static gates, seam suites, and local simulation.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run fast static gates and targeted seam tests regularly during the loop. At the end, run the full static gates (fixing findings at the source without adding suppressions), the full acceptance/invariant suite, and exercise the local simulation (driving inputs and checking outputs and probes) when one is configured.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.
