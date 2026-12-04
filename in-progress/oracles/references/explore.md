# Explore

Find one caller-visible behavior worth owning. Work against unchanged production and keep probes and findings out of permanent project files.

## 1. Choose a boundary

Start where the user pointed. Otherwise use the public API, docs, tests, and relevant fix history to rank two or three candidates. Favor a consequential promise whose expected behavior is simpler than the implementation: retries, round trips, ordering, or state transitions. Recommend one. Ask the user to choose only if the choice changes what they want to protect.

Done when you can name the public entry point, the candidate promise, and why a caller would notice if it broke.

## 2. Probe real behavior

For each open question, write a small replayable call or history using the project's normal production entry point. Keep the exact command, relevant inputs, and observations. Probe an ordinary case and a nearby boundary where two plausible rules differ. Look at results along the way, not just the end of a sequence. Use the existing test harness or a scratch probe. A request to explore is not permission to install tools or change production.

For each finding, name the class of behavior, show a small expected-versus-observed example, cite the authority if one exists, and explain the caller impact. If you sampled a grid, report the count over that sample, not a population estimate. Separate a reproduced contract violation, conflicting sources, untested behavior, and an undecided promise. Label any unrun case as a hypothesis.

Done when each behavioral finding has a replay and each claim about intended behavior has an authority or is marked undecided.

## 3. Propose laws

For each candidate law, state “For every [legal input or history], [promise] at [checkpoint].” Cite the spec, a test that records intent, or a maintainer decision. Rebuild the known examples from that sentence and predict a new case. Name the assumptions, allowed outcomes, and legal edge cases. Keep a witness that separates rival readings. Production output can expose a difference but cannot resolve which reading to adopt.

Show the proposed boundary, a few calls and expected results, and the candidate laws. Ask for decisions on promises the task or repository has not already adopted. Keep unresolved questions as limits; do not turn them into assertions. If a bug is found, carry its history forward before changing production.

Done when the handoff names the agreed entry point, laws with authorities and checkpoints, replayable witnesses, and unresolved limits. If exploration was the request, report those results and stop. If the user asked to build, resume the main workflow with the agreed laws.
