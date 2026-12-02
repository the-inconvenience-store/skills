# Let the question choose the tool

Pick the tool that answers the question at the lowest cost: a model checker, a proof assistant, an SMT-backed verifier, or another tool. Reuse a repository checker when it answers the question.

- For bounded state and event-order questions, default to a small TLA+ model of the design, regardless of implementation language. Use the actual interleaving boundaries; do not model a real race as one atomic step.
  - Prefer [Everystate](https://github.com/mattzcarey/everystate) for fast local iteration when it supports the model and configuration. Run `everystate -config Model.cfg Model.tla` from the scratch directory.
  - Fall back to [TLC](https://github.com/tlaplus/tlaplus) if Everystate is unavailable, does not support a required feature, or cannot complete the check. A completed Everystate check can supply the verdict without a TLC rerun. For a new reusable check, record the command that completed the check.
  - An existing project record still owns the prescribed command. Everystate can supplement it, not replace it.
- Whether the code itself behaves for every input in a stated domain, as with overflow or a data-structure invariant, calls for a verifier that analyzes the actual implementation. A hand model of the function does not establish that claim. If no suitable verifier runs on the code, say so and test the real code with generated inputs. Report that as test evidence only.
  - For Go functions and methods, consider [Gobra](https://github.com/viperproject/gobra) when it supports the code and dependencies. Annotate the actual implementation with preconditions and postconditions, adding loop invariants as needed. Report trusted or bodyless callee contracts as assumptions, not verified behavior.
- If the property must hold at every size, or another dimension cannot be bounded, choose a proof method or analysis that covers that dimension and capture evidence that it completed. A finite-domain search alone does not prove a claim over all sizes.
  - For a Lean 4 proof, the completion evidence is a clean `lake build` plus `#print axioms` on the theorem showing at most `propext`, `Classical.choice`, and `Quot.sound`. A `sorry`, an open goal, `native_decide`, or a custom axiom is a gap in the proof, not a proof.

Prefer a tool that the repo's developers can install and run. Tell the user why it fits the question and what it cannot establish.
