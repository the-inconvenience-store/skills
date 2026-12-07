---
name: code-review
description: "Review the changes since a fixed point (commit, branch, tag, or merge-base) along two axes: Standards (does the code follow this repo's documented coding standards?) and Spec (does the code match what the originating issue/spec asked for?). Runs both reviews in parallel sub-agents and reports them side by side. Use when the user wants to review a branch, a PR, work-in-progress changes, or asks to \"review since X\"."
---

Two-axis review of the net changes from the selected merge base to the working tree, including non-ignored new files:

- **Standards**: does the code conform to this repo's documented coding standards?
- **Spec**: does the code faithfully implement the originating issue / spec?

Both axes run as **parallel sub-agents** so they don't pollute each other's context, then this skill aggregates their findings. Start every sub-agent with a fresh context window.

The issue tracker should have been provided to you. If not, tell the user to run `/bootstrap-skills`.

## Process

### 1. Pin the fixed point

Whatever the user said is the fixed point (a commit SHA, branch name, tag, `main`, `HEAD~5`, etc.). If they didn't specify one, ask for it.

Resolve `<fixed-point>` and `HEAD` to commit IDs, then record their merge base. Stop before dispatch if the fixed point or merge base does not resolve.

From the repository root, capture one patch outside the checkout: `git diff --no-ext-diff --no-textconv --binary <merge-base> --` for tracked changes, then append patches for the paths from `git ls-files --others --exclude-standard -z`. For each path, run `git diff --no-index --no-ext-diff --no-textconv --binary -- /dev/null "$path"`; status 1 means differences, not failure. Keep the path list NUL-delimited when reading it. Record commits with `git log <fixed-point-commit>..<head-commit> --oneline`.

Stop if capture fails or the combined patch is empty; new-file-only work is reviewable. Confirm any requested path exclusions and apply them to both tracked and untracked inputs. If edits outside the review scope cannot be separated by path, capture from an isolated checkout containing only the requested work. Never stash or edit the user's checkout to narrow a review. If the source changes during capture, recapture before dispatch. Both axes review the same captured patch, not newer edits.

### 2. Identify the spec source

Look for the originating spec, in this order:

1. A ticket or spec supplied for the review; read both if the ticket links to a spec. Use the ticket to limit the review to this slice.
2. Issue references in the commit messages (`#123`, `Closes #45`, `!67`, etc.); fetch via the workflow in the tracker doc.
3. A matching spec under `docs/`, `specs/`, or `.scratch/`.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

### 3. Identify the standards sources

Search the repo for every file that documents how code should be written. When `CODING_STANDARDS.md` or `CONTRIBUTING.md` exists, it must be on the list.

Call the Skill tool with `engineering-principles` unless its selection policy is already available in context. Apply that policy to the decisions exposed by this diff. Treat selected principles as judgment baselines below documented repository standards, alongside the smell baseline.

On top of whatever the repo documents, the Standards axis always carries the **smell baseline** below: a fixed set of Fowler code smells (_Refactoring_, ch.3) that applies even when a repo documents nothing. Two rules bind it:

- **The repo overrides.** A documented repo standard always wins; where it endorses something the baseline would flag, suppress the smell.
- **Always a judgement call.** Each smell is a labelled heuristic ("possible Feature Envy"), never a hard violation. Like any standard here, skip anything tooling already enforces.

Each smell reads *what it is* → *how to fix*; match it against the diff:

- **Mysterious Name**: a function, variable, or type whose name doesn't reveal what it does or holds. → rename it; if no honest name comes, the design's murky.
- **Duplicated Code**: the same logic shape appears in more than one hunk or file in the change. → extract the shared shape, call it from both.
- **Feature Envy**: a method that reaches into another object's data more than its own. → move the method onto the data it envies.
- **Data Clumps**: the same few fields or params keep travelling together (a type wanting to be born). → bundle them into one type, pass that.
- **Primitive Obsession**: a primitive or string standing in for a domain concept that deserves its own type. → give the concept its own small type.
- **Repeated Switches**: the same `switch`/`if`-cascade on the same type recurs across the change. → replace with polymorphism, or one map both sites share.
- **Shotgun Surgery**: one logical change forces scattered edits across many files in the diff. → gather what changes together into one module.
- **Divergent Change**: one file or module is edited for several unrelated reasons. → split so each module changes for one reason.
- **Speculative Generality**: abstraction, parameters, or hooks added for needs the spec doesn't have. → delete it; inline back until a real need shows.
- **Message Chains**: long `a.b().c().d()` navigation the caller shouldn't depend on. → hide the walk behind one method on the first object.
- **Middle Man**: a class or function that mostly just delegates onward. → cut it, call the real target direct.
- **Refused Bequest**: a subclass or implementer that ignores or overrides most of what it inherits. → drop the inheritance, use composition.

### 4. Spawn both sub-agents in parallel

Issue both sub-agent calls together, in the foreground, and aggregate the reports they return.

Exactly two sub-agents run, and neither delegates further. Both briefs below end with the same guard, because a sub-agent that can rediscover this skill will spawn its own pair and fan out without bound.

**Standards sub-agent prompt** should include:

- The captured patch path, pinned merge base and HEAD, and commit list.
- The list of standards-source files you found in step 3, **plus the smell baseline from step 3** pasted in full (the sub-agent has no other access to it).
- The selected engineering-principle constraints, their rationale, reference pointers, and the concrete trigger each one matched. Omit every untriggered principle.
- The brief: "Report, per file/hunk where relevant, (a) every place the diff violates a documented standard: cite the standard (file + the rule); (b) any baseline smell you spot: name it and quote the hunk; and (c) any selected engineering principle the diff violates: name the triggered principle and the concrete decision at issue. Distinguish hard violations from judgement calls: documented-standard breaches can be hard, but smells and principles are judgement calls, and a documented repo standard overrides both. Skip anything tooling enforces. Under 400 words. Perform this review yourself: do not call the Skill tool with `code-review` and do not spawn further agents."

**Spec sub-agent prompt** should include:

- The same captured patch path, pinned merge base and HEAD, and commit list.
- The ticket and its linked spec when both exist, or the sole scope source. Mark the ticket's acceptance criteria as the boundary for a ticket review and the linked spec as constraints, not a list of other work to review.
- The brief: "Report, within the stated scope, (a) missing or partial requirements, (b) behaviour that was not asked for, and (c) incorrect implementation of a requirement. Cite the ticket criterion or spec line for each finding. Under 400 words. Perform this review yourself: do not call the Skill tool with `code-review` and do not spawn further agents."

If the spec is missing, skip the Spec sub-agent and note this in the final report.

### 5. Check the safety assumption when the change has material blast radius

For a change that could break a downstream consumer, shared state, or durable data, call the Skill tool with `blast-radius`. Supply the exact captured patch, pinned merge base and HEAD, including any uncommitted changes represented by the patch. Run this in the review lead, without spawning another review axis. Textual findings do not need a runtime reproduction.

### 6. Aggregate

Present the two reports under `## Standards` and `## Spec` headings, verbatim or lightly cleaned. Do **not** merge or rerank findings, because the two axes are deliberately separate (see _Why two axes_).

If the blast-radius step applied, report the assumption after the two axes. Give the command, observed result, and whether it supports or contradicts the assumption. If it could not be established, report **Unproven** and why. Keep this evidence out of the axis finding counts.

End with a one-line summary: total findings per axis, and the worst issue _within each axis_ (if any). Don't pick a single winner across axes: that's the reranking the separation exists to prevent.

## Why two axes

A change can pass one axis and fail the other:

- Code that follows every standard but implements the wrong thing → **Standards pass, Spec fail.**
- Code that does exactly what the issue asked but breaks the project's conventions → **Spec pass, Standards fail.**

Reporting them separately stops one axis from masking the other.
