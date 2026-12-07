---
name: to-tickets
description: Break a plan, spec, or the current conversation into a set of tracer-bullet tickets, each declaring its blocking edges, published to the configured tracker (edges as text in one file per ticket locally, or native blocking links on a real tracker).
disable-model-invocation: true
---

# To Tickets

Break a plan, spec, or conversation into a set of **tickets**: tracer-bullet vertical slices, each declaring the tickets that **block** it.

The issue tracker and triage label vocabulary should have been provided to you, read them at `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md`. If not, tell the user to run `/bootstrap-skills`.

## Process

### 1. Gather context

Work from whatever is already in the conversation context. If the user passes a reference (a spec path, an issue number or URL) as an argument, fetch it and read its full body and comments.

### 2. Explore the codebase (optional)

If you have not already explored the codebase, do so to understand the current state of the code. Ticket titles and descriptions should use the project's domain glossary vocabulary, and respect ADRs in the area you're touching.

Look for opportunities to prefactor the code to make the implementation easier. "Make the change easy, then make the easy change."

Call the Skill tool with `engineering-principles` unless its selection policy is already available in context. Apply that policy against the change and ticket graph: verifiable sequencing, useful intermediate states, migration boundaries, and shared writes.

### 3. Draft vertical slices

Break the work into **tracer bullet** tickets.

<vertical-slice-rules>

- Each slice cuts a narrow but COMPLETE path through every layer (schema, API, UI, tests): vertical, NOT a horizontal slice of one layer
- A completed slice is demoable or verifiable on its own
- Each slice states the real user or consumer path that will prove it works
- Each slice is sized to fit in a single fresh context window: at most three acceptance criteria, each one observable claim. A criterion that joins several claims with "and" or semicolons is several criteria
- Each slice has one proof journey. A slice that needs several unrelated journeys to prove it is several slices
- A criterion that can only be observed through another ticket's behavior belongs to that ticket, or makes that ticket a blocker
- Any prefactoring should be done first

</vertical-slice-rules>

Give each ticket its **blocking edges**: the other tickets that must complete before it can start. A ticket with no blockers can start immediately.

**Wide refactors are the exception to vertical slicing.** A **wide refactor** is one mechanical change (rename a column, retype a shared symbol) whose **blast radius** fans across the whole codebase, so a single edit breaks thousands of call sites at once and no vertical slice can land green. Don't force it into a tracer bullet; sequence it as **expand–contract**. First expand: add the new form beside the old so nothing breaks. Then migrate the call sites over in batches sized by blast radius (per package, per directory), each batch its own ticket blocked by the expand, keeping CI green batch to batch because the old form still exists. Finally contract: delete the old form once no caller remains, in a ticket blocked by every migrate batch. When even the batches can't stay green alone, keep the sequence but let them share an integration branch that all block a final integrate-and-verify ticket; green is promised only there.

### 4. Quiz the user

Present the proposed breakdown as a numbered list. For each ticket, show:

- **Title**: short descriptive name
- **Blocked by**: which other tickets (if any) must complete first
- **What it delivers**: the end-to-end behaviour this ticket makes work
- **Proof**: which public path and observable result demonstrate the ticket works
- **Size**: the number of acceptance criteria

Ask the user:

- Does the granularity feel right? (too coarse / too fine)
- Are the blocking edges correct: does each ticket only depend on tickets that genuinely gate it?
- Should any tickets be merged or split further?

Iterate until the user approves the breakdown.

### 5. Publish the tickets to the configured tracker

Publish the approved tickets. Keep their content consistent across trackers.

Preserve a retrievable pointer to the source spec. Use the parent issue when it is the spec, or the tracker's established spec location when it identifies the source unambiguously. Otherwise, add an explicit `Spec:` reference to the ticket if the spec lives in a durable location accessible to implementers. Omit this when the source was only a conversation.

- **Local files** → write one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01` in dependency order (blockers first). Each file's "Blocked by" lists the numbers/titles it depends on. Use the per-ticket file template below: one ticket per file, never a single combined file.
- **A real issue tracker (GitHub, Linear, …)** → publish one issue per ticket in dependency order (blockers first) so each ticket's blocking edges can reference real identifiers. Apply the `ready-for-agent` triage label unless instructed otherwise, since the tickets are agent-grabbable by construction.

  Before the first create, confirm the triage label exists (on GitHub, `gh label list`); if it's missing, offer to create it rather than firing the write, since GitHub rejects `--label <missing>` and loses the whole issue with it.

  Use the platform's **native** blocking and sub-issue relationships. The body "Blocked by" line is the fallback for trackers that have none, not the default. GitHub has both, whatever an agent's prior assumption: `gh issue create --blocked-by <n>,<n>` (blockers are published first, so their numbers are known), `gh issue edit <child> --add-blocked-by <n>` after the fact, and `--parent <n>` / `gh issue edit <parent> --add-sub-issue <n>` for the parent link. Check the tracker doc for this repo's exact commands and fallbacks.

  If the source was an existing issue, make each ticket its sub-issue (the tracker doc's sub-issue operation).

Work the **frontier**: any ticket whose blockers are all done. For a purely linear chain that means top to bottom.

Do NOT close or modify any parent issue.

<local-ticket-template>

# <NN>: <Ticket title>

**What to build:** the end-to-end behaviour this ticket makes work, from the user's perspective, not a layer-by-layer implementation list.

**Blocked by:** the numbers/titles of the tickets that gate this one, or "None (can start immediately)".

**Status:** ready-for-agent

- [ ] Acceptance criterion 1
- [ ] Acceptance criterion 2

**Proof:** the public path, observable result, durable side effect, and behavior that must remain unchanged.

</local-ticket-template>

<issue-template>

## Parent (optional)

The parent issue's title followed by its reference on the tracker. Omit this section when the source was not an existing issue.

## What to build

The end-to-end behaviour this ticket makes work, from the user's perspective, not layer-by-layer implementation.

## Acceptance criteria

- [ ] Criterion 1
- [ ] Criterion 2

## Proof

The public path, observable result, durable side effect, and behavior that must remain unchanged.

## Blocked by

- A reference to each blocking ticket, or "None (can start immediately)". Omit this section when blockers were set as native edges.

</issue-template>

In either form, avoid specific file paths or code snippets: they go stale fast. Exception: if a prototype produced a snippet that encodes a decision more precisely than prose can (state machine, reducer, schema, type shape), inline it and note briefly that it came from a prototype. Trim to the decision-rich parts, not a working demo, just the important bits.
