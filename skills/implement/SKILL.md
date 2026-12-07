---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets. The behavior and test seams are already agreed; execute them rather than reopening product decisions.

If the user passes a ticket reference, fetch it from the configured tracker and state its title before starting. If the reference is ambiguous, ask. Read its linked spec before choosing seams: use an explicit spec reference, its parent when the parent is the spec, or the configured local tracker's feature spec. Use the spec for agreed decisions and seams; the ticket still defines this run's scope. If a referenced spec is unavailable, report the gap and stop rather than inventing its decisions. A ticket with no spec can stand on its own.

Before editing production code, call the Skill tool with `engineering-principles` unless its selection policy is already available in context. Apply that policy against the spec, ticket, repository, and intended change.

Keep small coupled edits inline. Delegate only independently executable, substantive slices whose useful parallelism repays coordination cost; multiple files alone do not establish such slices.

Call the Skill tool with `tdd` and work one red-green vertical slice at a time at the pre-agreed seams. Run typechecking, lint on the changed files, and the narrow test files as you edit, then the full test suite once after the implementation is coherent. A check that passed stands until a later edit could change its result.

Call the Skill tool with `code-review` when the implementation and automated checks are complete. Commit the ticket's outstanding work first to record the checked state, then pass the commit you branched from as the fixed point and the ticket and spec as review context. Leave unrelated local edits out. Address accepted Standards and Spec findings, rerun the affected checks, and commit those edits too. The review runs once per ticket.

After the final review edits, call the Skill tool with `verify`. Prove the changed behavior through its real user or consumer surface. `INCONCLUSIVE` is not completion: report the exact gap instead of substituting tests or compilation for the missing observation.

Always commit your work to the current branch as you work, using Conventional Commit-style commit messages. If the implementation closed a ticket, add `closes #ISSUENUM` to the footer if the user has GitHub setup as their issue tracker. The final report names the automated checks, the verification verdict, the observed result, and any principle that drove a non-obvious decision.
