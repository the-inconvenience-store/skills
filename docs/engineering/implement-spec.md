Quickstart:

```bash
npx skills add the-inconvenience-store/skills --skill=implement-spec
```

```bash
npx skills update implement-spec
```

[Source](https://github.com/the-inconvenience-store/skills/tree/main/skills/implement-spec)

## What it does

`implement-spec` takes a spec and its tickets and lands the whole thing in one run. The orchestrating agent delegates substantive independent tickets to implementer subagents in their own git worktrees, handles small coupled tickets inline, and lands everything on a single **integration branch**. It runs [code-review](https://aihero.dev/skills-code-review) over the result, proves it with [verify](https://aihero.dev/skills-verify), and resolves the tickets.

It reads the tickets as a **task graph**, not a list. Blocking edges decide what can start, so at any moment there is a **frontier** of tickets whose blockers have all landed. Independent substantive work runs in parallel when that repays coordination cost; multiple files alone do not justify extra workers. The graph's shape, not its order on the tracker, sets the pace.

## When to reach for it

You invoke this by typing `/implement-spec`, and the agent won't reach for it on its own.

| Your situation | Reach for |
| --- | --- |
| A spec, split into tickets with blocking edges, that you want landed in one run | `/implement-spec` |
| One ticket at a time, in your own context window, clearing between tickets | [implement](https://aihero.dev/skills-implement) |
| A spec that isn't split into tickets yet | [to-tickets](https://aihero.dev/skills-to-tickets) first |
| A small piece of work with no real graph to it | [implement](https://aihero.dev/skills-implement) directly |

## Prerequisites

- **An issue tracker.** The skill reads the tickets from, and resolves them on, the tracker [bootstrap-skills](https://aihero.dev/skills-bootstrap-skills) configured. If none has been configured, it stops and tells you to run that first rather than guessing.
- **Tickets with blocking edges**, as [to-tickets](https://aihero.dev/skills-to-tickets) writes them. Without edges the graph is flat and every ticket appears ready, so the agent still checks whether work is independent and substantive enough to delegate.
- **A harness that runs subagents in the background and gives each one a git worktree.** The concurrency is the point; a harness that runs subagents one at a time gets a slower `implement`.
- **The runtime inputs the work needs.** A worktree does not bring across gitignored fixtures, local databases, or credentials. Identify those inputs before dispatching tickets; a skipped test is not evidence that its behavior passed.

## The integration branch

Everything lands on one branch. Each implementer:

1. confirms its worktree is based on the integration branch before it starts,
2. reuses relevant constraints and their rationale from the orchestrator's notes, then selects [engineering-principles](https://aihero.dev/skills-engineering-principles) for its own ticket, reading references only for missing detail or additional decisions,
3. builds its ticket with [tdd](https://aihero.dev/skills-tdd), red-green one slice at a time, committing as it goes,
4. merges the integration branch tip into its own branch and runs the full test suite before reporting done, so landing it is a fast-forward.

Small coupled tickets meet the same implementation, checking, commit, and ticket-resolution requirements inline on the integration branch. A merger subagent is used only when integration work itself justifies delegation.

If your tracker closes work through PRs, or you ask for one, a draft PR opens after the first ticket lands. After verification passes, [pr](https://aihero.dev/skills-pr) replaces the provisional body with the landed changes and evidence, preserving closing references. The PR is marked ready only after it has the verified branch tip and final body. Without a PR, the run resolves tickets according to your tracker, including local markdown.

Implementers talk to the orchestrator through **context pointers** (the spec, the ticket, shared exploration notes, earlier commits) rather than pasted summaries, which keeps each subagent's prompt small and the orchestrator's window free for the graph. Every subagent starts with a fresh context window, so it carries nothing in but those pointers.

The starting graph comes from the tracker, but the live frontier is about what has **merged into the integration branch**. A GitHub issue can remain open until the final PR merges, so its open state is not proof that its implementation still blocks the next ticket.

## Common questions

**How is this different from running `/implement` on each ticket myself?**

This is the question the skill exists to answer. With `implement` you are the dispatcher: one session per ticket, clearing in between, and keeping track yourself of which tickets are unblocked. `implement-spec` hands that job to one orchestrating session. The price is that you no longer read each ticket's work as it lands; you review the integration branch at the end. To start a run, clear the context and type `/implement-spec` with a pointer to the spec (an issue number or a file path). For a small change with no real graph, skip it and use `implement` directly.

**Does it need GitHub? I want it to stop at the branch.**

No. The goal is the integration branch. A PR opens only when the configured tracker closes work through PRs or you ask for one, so on a local markdown tracker the run ends with every ticket resolved and the work merged on the branch.

**Its review and fix loop ran for hours, or kept "fixing" tickets that hadn't been built yet.**

Both come from `code-review` running outside the one slot the skill gives it. It compares the code against the whole spec, so it only makes sense once every ticket has landed; run it mid-run and every unbuilt ticket reads as a failure, the agent sets about building it, and that triggers another review. At the end, the skill runs `code-review` once and gives accepted findings to one integration owner: small coupled fixes stay inline, while substantive independent work may use one fix subagent. Only affected checks rerun before verification. If you still see a second broad review start, tell it to stop. Expect that first review to find real problems: the run's output is a draft that the review finishes, not something to ship on its own.

**Does it run the same disciplines as `implement`?**

Yes. The orchestrator selects `engineering-principles` for the spec and task graph and saves relevant constraints, rationale, and reference pointers. Each implementer reuses those constraints for its own ticket, reads missing or additional guidance, builds with `tdd`, and commits with Conventional Commit messages. After the review and accepted fixes, the orchestrator runs `verify` against the integration branch and reports an `INCONCLUSIVE` verdict as a gap rather than as done. Pin seams in the spec or tickets before dispatch: fresh implementers need that agreement as an input, not a product discussion repeated independently in each worktree.

**Two implementers running in parallel collided on the same file, or picked different names for the same thing.**

Worktrees don't remove collisions; they postpone them to merge time. A blocking edge written from ticket text is a guess about which files each ticket will touch, and two tickets on "different parts of the codebase" still share a message catalogue, a config registry, or a type. Each implementer sees only its own ticket and the shared notes, never the other's work in progress, so two tickets can add the same string under two different names. When two frontier tickets touch one shared surface, either add a blocking edge between them so they run one after the other, or have the exploration notes fix the exact names each ticket adds.

**Blocked tickets never start, even after their blocker has merged.**

A known rough edge on GitHub. The tracker's blocked-by count only drops when a blocker *closes*, and tickets typically close when the PR merges, which is the end of the run. The tracker is the right source for the starting graph but a stale one mid-run. Tell the orchestrator to track which tickets have merged into the integration branch itself and compute the frontier from that.

**Does this replace an AFK script or a CI loop?**

No. `implement-spec` puts an agent in charge of orchestration inside one harness session, which needs no infrastructure and lets you watch and steer. For work that is truly AFK, a deterministic loop (a shell script, a CI job) is faster, cheaper, and more reliable, because no part of the orchestration can wander off.

**A ticket's key test was skipped inside its worktree, and it reported green.**

A worktree holds the tracked checkout, not the gitignored fixtures, local databases, or credentials from your main checkout. Tests that depend on those inputs can silently skip. Arrange the needed inputs safely, or run the relevant proof against the integration branch in an appropriately provisioned checkout. Do not treat a skipped check as green evidence.

## It's working if

- Substantive independent tickets run concurrently when the graph allows; small coupled edits stay inline.
- A ticket starts as soon as its last blocker lands on the integration branch, not when the whole run ends.
- Every ticket's trace shows `tdd` running, with a failing test before the code.
- Each implementer incorporates the integration tip and runs the full suite before handoff, rather than leaving integration surprises to the merger.
- The final report names a `verify` verdict and what it observed on the real surface.
- Accepted review findings are fixed once, affected checks rerun, and implementer worktrees cleaned up at close-out.
- When a draft PR is marked ready, its body already describes the verified work and retains the closing references.

## Where it fits

`implement-spec` is the build step of the main chain, as the parallel alternative to running [implement](https://aihero.dev/skills-implement) once per ticket:

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

Its neighbours are [to-tickets](https://aihero.dev/skills-to-tickets), which declares the blocking edges it reads as a task graph, and [code-review](https://aihero.dev/skills-code-review), which it runs over the integration branch before closing out. [ask-inconvenient](https://aihero.dev/skills-ask-inconvenient) is the router over the whole set when you are not sure which flow you are in.
