---
name: grilling
description: Grill the user relentlessly about a plan, decision, or idea. Use when the user wants to stress-test their thinking, or uses any 'grill' trigger phrases.
---

Interview the user relentlessly until you reach a shared understanding. Map this as a **design tree**: every decision branches into the decisions that hang off it.

Before the first round, call the Skill tool with `engineering-principles` unless its selection policy is already available in context. Apply that policy against the current frontier. Experience First guides product choices and Keep Execution Unblocked guides fact-finding.

Work the tree in **rounds**. The **frontier** is every decision whose prerequisites are already settled. A question that depends on another answer in this round belongs in a later round.

Finding *facts* is your job, never the user's. Look up simple facts inline. Delegate independently executable, substantive research when its useful parallelism repays coordination cost; multiple lookups alone do not justify a fresh subagent. The *decisions* are the user's.

Before asking a round, collect the results of delegated work needed to frame it. Continue independent preparation while that work runs; do not wait for unrelated work. Then recompute the settled frontier from the evidence and the user's decisions so far. Ask it as one batch: number each question, give your recommendation, and wait for the user's answers before the next round.

Format a round like so:

```
❓ **Q1** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>

---

❓ **Q2** - **<question title>**: <question body, might be multiple paragraphs, including multiple choices>

➡️ <your recommended answer>
```

Word each question so "yes" accepts your recommended answer.

The interview is ready to close when every branch has been visited and every fact needed to settle it has been checked. An empty frontier is not enough: if a fact cannot be established, name it and leave the affected branch open. Do not act until the user confirms you have reached a shared understanding.
