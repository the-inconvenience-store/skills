# Design

Build or change the oracle for one owned production boundary. Use the adopted laws, the replayable witnesses, and the language adapter selected in the main workflow.

## 1. Freeze the promise

Record the scope, law, authority, domain, checkpoints, allowed outcomes, and limits beside the test. A law already adopted can get stronger enforcement without another decision. A change to the promised result, domain, checkpoint, assumptions, or allowed outcomes needs a law delta: old promise, proposed promise, a differentiating witness, and approval. Use [Explore](explore.md) if the authority is missing or contradictory. Keep the decision and its test in sync.

Make the law easy to find. Use the runner's structured `law` field when it has one. Otherwise, put a `LAW:` comment directly above the oracle test, followed by `Authority:` and `Limits:`. Name the observation and when it is owed, not the model's implementation.

```go
// LAW: For each present key, LoadAndDelete returns its current value and the
// key is absent on the next Get.
// Authority: LoadAndDelete's public contract in ristretto.go.
// Limits: Sequential edits only; no expiry or eviction.
```

Done when a reader can predict an observation from the law without reading production.

## 2. Model and reach

Choose the simplest independent model that covers every promised observation: a constraint or pure calculation, a naive collection, a transition table, or a relation between runs when the law itself is relational. Model allowed sets when the contract leaves a choice. Derive expectations from the history and law, not from production helpers or an earlier production run. For interacting laws, list the actions, state, and observations they share. For each distinction the model retains, name a legal history or continuation that needs it.

Generate legal histories by construction. Enumerate a small domain when cheaper. Use constructed histories that preserve a critical condition while varying incidental inputs, and keep fixed replays for known regressions. For each critical state, construct a witness and verify that it actually enters the state. Control time and event order directly; give each history fresh state and release what it creates.

The driver calls real production; the checker judges its public observations at the promised checkpoints, including intermediate results that could later be overwritten. Report the law, checkpoint, history, expected, and actual on failure. When shrinking, replay the reduced history and confirm that the same law and checkpoint fail.

Done when known examples reconstruct, each required state has measured reach or a checked witness, and every promised observation reaches the check.

## 3. Establish the baseline and sensitivity

- **New or stronger oracle over correct code:** Show a clean baseline. No artificial red baseline is required.
- **Defect fix:** Extend the test first. Show the intended law fail against unchanged production, then fix within the requested scope. Rerun the same history and neighboring laws. Keep the replay and a history family, not only the reported input.
- **Behavior-preserving change:** Use identical laws and histories before and after. Compare mutation results where the same fault can be identified on both revisions.

For each law, calibrate on a clean passing history by supplying a plausible wrong observation and checking that the named law rejects it. Then mutate the owned production code in isolation and replay comparable inputs. Try a targeted fault when automated operators do not exercise the decisive behavior. A calibration checks the comparison; a production mutation checks the entire path. A build failure, harness crash, or timeout does not establish a behavioral kill.

## 4. Close gaps and report

For each relevant survivor, trace whether a history **reaches** the site, causes the mutation to **change** behavior, records the resulting **observation**, and **checks** it. Repair the first missing link and rerun. Ask for a decision if it requires a new promise. An allowed alternative needs a contract citation, not a stricter check. A claim that a branch is redundant needs evidence beyond a surviving mutation. A tool limitation or uncovered scope remains open evidence, not a kill.

Done when the baseline and calibrations have results, relevant faults have reproducible dispositions, and open gaps and tool limits are named. Report revision, scope, law and authority, exact commands, reach witnesses, before/after results as applicable, mutation evidence, and remaining limits. Separate a targeted control from a full mutation run. Neither is formal proof.
