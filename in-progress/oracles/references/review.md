# Review

Review the whole oracle for the affected boundary, not just the diff. Ask whether it enforces its law and whether that law comes from an accepted contract. Review is read-only with respect to project files. Apply the project's review rules too.

## 1. Reconstruct one result

Read the authority and neighboring promises. Pick a legal history that makes the rule matter and predict its result without the production code or the oracle's model. Do this for each materially affected law. Trace the history through the generator, real entry point, recorded observations, and verdict. Verify that an important intermediate result has not been replaced by a final-state check.

Done when you can tie each affected law to its authority, a useful history, and a checkpoint the checker actually judges.

## 2. Challenge the evidence

- **Wrong expectation:** The model copies production, hardcodes a case name, rejects a permitted result, or encodes an undecided rule.
- **Missing history:** The grammar excludes a legal input, never reaches a critical state, or pins one example where a generator dimension is needed. Look for unchecked guard outcomes and unsupported reach claims.
- **Missing observation:** The driver reaches the path but ignores a visible result, error, or publication. Pick a plausible mutation the existing comparison would miss.
- **Weak evidence:** A bug fix lacks red evidence on unchanged production; a refactor changes the contract or the tested cases; calibration or mutation failures do not identify the intended law; a survivor is dismissed without a witness or a contract citation. Check that TypeScript files were included in the typecheck when applicable.

Choose a focused challenge for the consequential uncertainty: a rival reading, a nearby history, a corrupted observation, or a source mutation. For independent review, give a fresh reviewer the sources, scope, and evidence without the expected verdict. Label self-review as such.

Done when each challenge has a concrete result or a named evidence gap. Do not infer safety from a passing suite or a high mutation score.

## 3. Hand off findings

For each finding give the claim, authority, smallest witness or design consequence, evidence status (run, source, or proposed experiment), and recommended repair or next check. Keep enforcement defects separate from proposed law changes. Carry unresolved survivors and tool limits into the report. To act on findings, use [Evaluate review](evaluate-review.md).
