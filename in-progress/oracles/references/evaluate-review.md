# Evaluate review

Use review findings to repair the class of behavior the oracle missed. Evaluate the findings before applying a reviewer's proposed patch.

## 1. Make a lossless ledger

In task-local scratch, give every raw item an ID, including footnotes, nonblocking comments, and proposed tests. Preserve the original claim and suggested fix, referenced revision and location, and severity if supplied. Link overlapping items without merging their evidence. For each item keep truth, intended action, and reusable lesson separate.

Done when every raw item maps to a ledger entry.

## 2. Establish a disposition

Replay behavioral claims against the referenced code, then the current code if it differs. A passing case refutes a claim only if it reaches the claimed path and preconditions. Use source evidence for static findings, a controlled history for timing, and a wrong observation or mutant to show that a checker misses a fault. If the revision changes, rerun evidence that depends on it.

Assign one disposition: `fixed-now`, `confirmed-open`, `stale`, `refuted`, `accepted-design`, `design-decision`, or `duplicate`. Until repaired, a confirmed defect stays `confirmed-open`. Cite the evidence for a refutation, the adopted law for an accepted design, and the original ID for a duplicate. Give undecided promises a concrete rival and a distinguishing history. Fix in-scope enforcement gaps without re-asking about the adopted law; ask before changing the law.

## 3. Repair the family

Group supported findings by their missing history dimension, state, checkpoint, or comparison. For each bug, state the causal condition, run a second case that preserves it while varying incidental inputs, and keep a nearby legal case that must still pass. Retain the original replay. Use [Design](design.md) for the test changes, red on unchanged production before any defect fix, green on the repair, and mutation evidence. A single pinned input is not family coverage.

Done when each repair has the evidence appropriate to its claim and each remaining issue has an explicit status. If the task is evaluation only, report the evidence and recommended repairs without editing project files.

## 4. Reconcile and report

Return to the raw review, account for every item, and reconcile the ledger with the final code and evidence. Check the touched laws and their neighbors. Mark `fixed-now` only when both the repair and coverage are demonstrated. Lead with decisions needed, then report dispositions, exact verification, and unresolved risks. Keep baseline failure, repaired pass, and mutant rejection separate.
