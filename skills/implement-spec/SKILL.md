---
name: implement-spec
description: Implement the result of /to-spec and /to-tickets in code.
disable-model-invocation: true
---

You have been provided a spec. This spec should have tickets associated with it, describing how to implement the spec.

The issue tracker should have been provided to you. If not, tell the user to run `/bootstrap-skills`.

The goal is the entire spec implemented on a single **integration branch**, with every ticket resolved the way the issue tracker closes work.

The tickets are not a list of steps. They are a **task graph** with blocking relationships between them. This means there is always a **frontier** of tickets which are ready to be grabbed.

Communication to and from subagents should be sparse. Communicate primarily through **context pointers**: to the spec, tickets, research notes, and previous commits. Don't duplicate information already available via pointers.

Delegate all hands-on work, including debugging, merging, verification, and tracker writes, to subagents. Start each subagent with a fresh context window. The orchestrator owns the task graph, assigns work, and decides which review findings to accept. Run ready implementers in the background where possible.

## Steps

1. Read the spec and tickets to understand the task graph.

2. Call the Skill tool with `engineering-principles` unless its selection policy is already available in context. Apply that policy against the spec, task graph, and repository. Save relevant constraints, their rationale, and reference pointers as markdown notes outside the repo, accessible by future subagents.

3. If the tickets need exploration, assign it to an **exploration subagent**. It saves its notes alongside the selected constraints for the implementers.

4. Have an **integration subagent** create the integration branch. If the tracker closes work through PRs, or the user asks for one, have it open a draft after the first ticket lands, with closing references to the spec and tickets.

5. Assign each ready ticket to a fresh **implementer subagent** in its own worktree and branch. Each implementer:
   - confirms its worktree is based on the integration branch before starting, and resets onto it if not;
   - before editing production code, reads the relevant principles notes, loads `engineering-principles` if its selection policy is not already in context, and applies that policy to its own ticket's decision surface, reusing supplied constraints and loading references only for missing detail or additional principles;
   - calls the Skill tool with `tdd` and builds the ticket one red-green vertical slice at a time, running typechecking and the narrow test files regularly;
   - commits as it works, using Conventional Commit-style messages, with `closes #ISSUENUM` in the footer of the commit that completes the ticket when the issue tracker is GitHub;
   - merges the integration branch tip into its own branch, runs the full test suite green, and commits before reporting done.

6. Have a **merger subagent** land completed work on the integration branch, one merge at a time. If integration needs a fix, the merger owns it and checks the resulting tip before reporting it landed.

7. Update the frontier from the landed tickets and dispatch newly unblocked tickets.

8. Once every ticket has landed, have an **integration subagent** run typechecking and the full test suite on the integration branch and commit any outstanding work. Call `code-review` once on that committed tip, using the branch's starting commit as the fixed point and the spec as review context. Preserve the full Standards and Spec reports before sorting findings. Assign all accepted findings to one fresh **implementer subagent**. Have it fix them, rerun affected checks, and commit; land its work as in step 6. Do not rerun the review.

9. Have a **verification subagent** call `verify` against the final integration branch. Prove the changed behavior through its real user or consumer surface. `INCONCLUSIVE` is not completion: report the exact gap rather than substituting tests or compilation.

10. Assign closeout to a subagent:
    - **No PR:** Resolve each ticket the way the tracker closes work. Do not publish review comments.
    - **Draft PR:** Leave it in draft unless verification passed. On success, call `pr` to write the final body with the landed changes, observed evidence, and closing references. Publish the verified tip and save the body. Post the original, unabridged Standards and Spec reports as separate PR comments, identified as the pre-fix review. Mark the PR ready only after the tip, body, and comments are on it. If a write fails, report what did not land and leave the PR in draft.

11. Have a subagent clean up the implementer worktrees.

12. Report the integration branch (and PR, if any), the automated checks, the verification verdict, the observed result, and any principle that drove a non-obvious decision.
