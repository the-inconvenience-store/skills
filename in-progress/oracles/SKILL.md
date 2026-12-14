---
name: oracles
description: Test TypeScript, Go, and .NET behavior against independent models, then check which faults the tests catch.
disable-model-invocation: true
argument-hint: "[behavior, path, or workflow stage]"
---

# Oracles

An **oracle** runs the real implementation on generated or enumerated inputs and judges its observations against an independent account of the expected behavior. A **history** is one input or a sequence of calls. Mutation testing challenges the oracle by changing the implementation and replaying the tests. These are two separate results.

## When to use it

- **Before a fix or refactor:** Use oracles when behavior can break across combinations of inputs or operations, such as retries, ordering, or state transitions. Name the behavior to protect before editing production. For a bug, reproduce it with the oracle first. For a refactor or optimization, run the same model and histories before and after the change.
- **Before a PR:** Use Review to challenge an existing oracle's model, replay important histories, and see which faults the tests miss. This is targeted review, not a routine pre-PR gate.
- **For a straightforward change:** Prefer a focused regression test when a few examples cover the risk.

## Workflow

1. **Explore the boundary.** Read [Explore](references/explore.md) to choose a public behavior, probe unchanged production, and decide which promises to test. Skip discovery for an existing oracle or a task with settled laws and replayable witnesses. If the user only asked to explore, stop with the proposed laws and evidence. If a promise needs a decision, ask before implementing it.
2. **Set up just enough to run.** If the owning module cannot run the oracle, use the minimal path in [Setup](references/setup.md). Use the [TypeScript](references/typescript.md), [Go](references/go.md), or [.NET](references/dotnet.md) adapter for the production code under test. If a driver crosses languages, name the implementation each mutation tool can change.
3. **Design and challenge the oracle.** Read [Design](references/design.md) for new or changed tests and changes to code they own. Turn the agreed laws into independent expectations and replayable histories. For defect work, capture red on unchanged production before fixing it. Then establish the clean baseline, calibrate each law, and run the scoped gap check. Investigate survivors before reporting coverage.
   Use generated histories by default; enumerate small domains. Add a bounded fuzzing run when you need to search beyond the generator's cases, and keep any confirmed counterexample as a replayable regression.
4. **Review and resolve.** Use [Review](references/review.md) to challenge the law, its witnesses, and its enforcement. If findings arrive, use [Evaluate review](references/evaluate-review.md) before editing. Route a missing or disputed promise back to Explore and an enforcement repair back to Design. Recheck affected evidence after each repair.
5. **Adopt when requested.** Use the adoption path in [Setup](references/setup.md) to make a working oracle repeatable for the repository. Keep an exploratory run local unless the user asks to keep or integrate it.

## Pick up existing work

Start at the requested stage. A review request starts at Review and returns findings without edits. Supplied review findings start at Evaluate review. A setup or upgrade request starts at Setup; if there is no runnable oracle, establish one before calling adoption complete. Resume interrupted work from the first missing artifact: replayable witness, adopted law, oracle result, review disposition, or durable run command.

Within the requested scope, continue through the handoffs without asking for approval of an already adopted law. Report the evidence and limits for the last stage completed; a passing sample or mutation run is not a formal proof.
