# Inconvenient Skills

[![skills.sh](https://skills.sh/b/the-inconvenience-store/skills)](https://skills.sh/the-inconvenience-store/skills)

Agent skills for doing real engineering, not vibe coding.

Developing real applications is hard. Approaches like GSD, BMAD, and Spec-Kit try to help by owning the process. But while doing so, they take away your control and make bugs in the process hard to resolve.

These skills are designed to be small, easy to adapt, and composable. They work with any model. They're based on decades of engineering experience. Hack around with them. Make them your own. Enjoy.

## Installation (30-second setup)

Two installation modes, two philosophies. **Managed plugins for [Claude Code](https://code.claude.com/docs/en/plugins) and [OMP](https://omp.sh/docs/plugins)** install the whole set as a read-only bundle that updates when releases ship, so you subscribe rather than fork. **[skills.sh](https://skills.sh/the-inconvenience-store/skills)** copies editable skill files into your project, so you can hack on them and make them your own. Pick one mode: installing both leaves you with every skill twice.

### 1. Get the skills

<details>
<summary><strong>Claude Code</strong></summary>

```bash
claude plugins install inconvenient-skills
```

Or, from inside a session:

```
/plugin install inconvenient-skills
```

It's in Claude Code's official marketplace, so there's nothing to add first, and updates arrive automatically.

</details>

<details>
<summary><strong>OMP</strong></summary>

```bash
omp plugin marketplace add the-inconvenience-store/skills
omp plugin install inconvenient-skills@inconvenient
```

The first command adds this repository's OMP marketplace; the second installs the plugin at user scope. Run `/reload-plugins` in an active OMP session, or restart OMP.

</details>

<details>
<summary><strong>Codex, and other agents</strong></summary>

```bash
npx skills@latest add the-inconvenience-store/skills
```

Pick the skills you want, and which coding agents to install them on. **Select `bootstrap-skills`, `guardrails`, and `verify` together: the setup skill calls the other two.**

The repo also ships native Codex plugin metadata in [`.codex-plugin/plugin.json`](./.codex-plugin/plugin.json), an [OMP marketplace](./.omp-plugin/marketplace.json), and a portable [`plugin.json`](./plugin.json). Every plugin format loads the same promoted skills directly from `skills/`.

</details>

<details>
<summary><strong>For tinkerers</strong></summary>

Use the same installer, on any agent, including Claude Code:

```bash
npx skills@latest add the-inconvenience-store/skills
```

It writes the skills into your repo as ordinary files you own and can edit. Nothing updates behind your back; pull the latest changes when you want them with `npx skills update`.

</details>

### 2. Run `/bootstrap-skills`

In your agent, run it once per repo. It will:

- Configure the issue tracker, applicable triage labels, and domain-doc layout
- Invoke `guardrails` to propose, install, and prove the development quality baseline you approve
- Invoke `verify` to create or maintain the real-surface driving instructions and prove one mapped feature

### 3. Bam - you're ready to go.

## Why These Skills Exist

These skills address common failure modes in Claude Code, Codex, and other coding agents.

### #1: The Agent Didn't Do What I Want

> "No-one knows exactly what they want"
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**. The most common failure mode in software development is misalignment. You think the dev knows what you want. Then you see what they've built - and you realize it didn't understand you at all.

This is just the same in the AI age. There is a communication gap between you and the agent. The fix for this is a **grilling session** - getting the agent to ask you detailed questions about what you're building.

**The Fix** is to use:

- [`/grill-me`](./skills/grill-me/SKILL.md) - for non-code uses
- [`/grill-with-docs`](./skills/grill-with-docs/SKILL.md) - same as [`/grill-me`](./skills/grill-me/SKILL.md), but adds more goodies (see below)

These are my most popular skills. They help you align with the agent before you get started, and think deeply about the change you're making. Use them _every_ time you want to make a change.

### #2: The Agent Is Way Too Verbose

> With a ubiquitous language, conversations among developers and expressions of the code are all derived from the same domain model.
>
> Eric Evans, [Domain-Driven-Design](https://www.amazon.co.uk/Domain-Driven-Design-Tackling-Complexity-Software/dp/0321125215)

**The Problem**: At the start of a project, devs and the people they're building the software for (the domain experts) are usually speaking different languages.

Agents are usually dropped into a project and asked to figure out the jargon as they go. So they use 20 words where 1 will do.

**The Fix** for this is a shared language. It's a document that helps agents decode the jargon used in the project.

<details>
<summary>
Example
</summary>

Here's an example `GLOSSARY.md` excerpt. Which one is easier to read?

- **BEFORE**: "There's a problem when a lesson inside a section of a course is made 'real' (i.e. given a spot in the file system)"
- **AFTER**: "There's a problem with the materialization cascade"

This concision pays off session after session.

</details>

This is built into [`/grill-with-docs`](./skills/grill-with-docs/SKILL.md). It's a grilling session, but that helps you build a shared language with the AI, and document hard-to-explain decisions in ADR's.

It's hard to explain how powerful this is. It might be the single coolest technique in this repo. Try it, and see.

> [!TIP]
> A shared language has many other benefits than reducing verbosity:
>
> - **Variables, functions and files are named consistently**, using the shared language
> - As a result, the **codebase is easier to navigate** for the agent
> - The agent also **spends fewer tokens on thinking**, because it has access to a more concise language

### #3: The Code Doesn't Work

> "Always take small, deliberate steps. The rate of feedback is your speed limit. Never take on a task that’s too big."
>
> David Thomas & Andrew Hunt, [The Pragmatic Programmer](https://www.amazon.co.uk/Pragmatic-Programmer-Anniversary-Journey-Mastery/dp/B0833F1T3V)

**The Problem**: Let's say that you and the agent are aligned on what to build. What happens when the agent _still_ produces crap?

It's time to look at your feedback loops. Without feedback on how the code it produces actually runs, the agent will be flying blind.

**The Fix**: You need the usual tranche of feedback loops: static types, automated tests, and a repeatable way to drive the real application.

For automated tests, a red-green-refactor loop is critical. This is where the agent writes a failing test first, then fixes the test. This helps give the agent a consistent level of feedback that results in far better code.

The **[`/tdd`](./skills/tdd/SKILL.md) skill** slots into any project. It encourages red-green-refactor and gives the agent plenty of guidance on what makes good and bad tests.

The **[`/verify`](./skills/verify/SKILL.md) skill** creates, runs, and maintains that real-surface route. Passing tests support the proof; they do not replace observing the behavior a user or consumer was promised.

For debugging, I've also built a **[`/diagnosing-bugs`](./skills/diagnosing-bugs/SKILL.md)** skill that wraps best debugging practices into a simple loop.

### #4: We Built A Ball Of Mud

> "Invest in the design of the system _every day_."
>
> Kent Beck, [Extreme Programming Explained](https://www.amazon.co.uk/Extreme-Programming-Explained-Embrace-Change/dp/0321278658)

> "The best modules are deep. They allow a lot of functionality to be accessed through a simple interface."
>
> John Ousterhout, [A Philosophy Of Software Design](https://www.amazon.co.uk/Philosophy-Software-Design-2nd/dp/173210221X)

**The Problem**: Most apps built with agents are complex and hard to change. Because agents can radically speed up coding, they also accelerate software entropy. Codebases get more complex at an unprecedented rate.

**The Fix** for this is a radical new approach to AI-powered development: caring about the design of the code.

This is built in to every layer of these skills:

- [`/to-spec`](./skills/to-spec/SKILL.md) quizzes you about which modules you're touching before creating a spec

And crucially, [`/improve-codebase-architecture`](./skills/improve-codebase-architecture/SKILL.md) helps you rescue a codebase that has become a ball of mud. Run it on your codebase once every few days.

### Summary

Software engineering fundamentals matter more than ever. These skills condense those fundamentals into repeatable practices, to help you ship the best apps of your career. Enjoy.

## Reference

These split on one axis: who can invoke them. **User-invoked** skills are reachable only when you type them (e.g. `/grill-me`); their job is to orchestrate. **Model-invoked** skills can be invoked by you _or_ reached for automatically by the agent when the task fits; they hold the reusable discipline. A user-invoked skill may invoke model-invoked skills, but never another user-invoked one.

### Engineering

Skills for daily code work.

**User-invoked**

- **[ask-inconvenient](./skills/ask-inconvenient/SKILL.md)**: Recommend the next skill or flow from your situation, with a prompt you can send. Does not start the work.
- **[inconvenient-mode](./skills/inconvenient-mode/SKILL.md)**: Run a scoped engineering task through the skills that fit and report what the work established.
- **[grill-with-docs](./skills/grill-with-docs/SKILL.md)**: Grilling session that also builds your project's domain model, sharpening terminology and updating `GLOSSARY.md` and ADRs inline.
- **[triage](./skills/triage/SKILL.md)**: Move issues through a state machine of triage roles.
- **[improve-codebase-architecture](./skills/improve-codebase-architecture/SKILL.md)**: Scan a codebase for deepening opportunities, present them as a visual HTML report, then grill through whichever one you pick.
- **[bootstrap-skills](./skills/bootstrap-skills/SKILL.md)**: Configure the issue tracker, triage labels, and domain docs; establish approved development guardrails; then create and prove the repository's real-surface verification route. Run once per repo.
- **[to-spec](./skills/to-spec/SKILL.md)**: Turn the current conversation into a spec and publish it to the issue tracker. No interview; it just synthesizes what you've already discussed.
- **[to-tickets](./skills/to-tickets/SKILL.md)**: Break any plan, spec, or conversation into a set of tracer-bullet tickets, each declaring its blocking edges, written as text in a local file, or as native blocking links on a real tracker.
- **[implement](./skills/implement/SKILL.md)**: Build work from a spec or tickets: select the relevant engineering principles, drive TDD at pre-agreed seams, run Standards and Spec review, address findings, then prove the final behavior through real-surface verification.
- **[parity](./skills/parity/SKILL.md)**: Implement supplied designs using project components, capture a reference baseline, and compare and correct the running UI until visual parity is demonstrated.
- **[implement-spec](./skills/implement-spec/SKILL.md)**: Build a whole spec in one run: read its tickets as a task graph, run implementer subagents across the ready frontier in parallel, and land everything on one integration branch.
- **[ship](./skills/ship/SKILL.md)**: Rebase onto main or master, resolve conflicts, verify, commit and push your work, then open a PR using the pr skill.
- **[wayfinder](./skills/wayfinder/SKILL.md)**: Plan a huge chunk of work, more than one agent session can hold, as a shared map of investigation tickets on the issue tracker, then resolve them one at a time until the way to the destination is clear.
- **[retro](./skills/retro/SKILL.md)**: Propose improvements to the agent's environment from a session; use `/retro time` for a measured time audit of this repo's last 90 days, or a session or period you specify. Both modes share diagnostic knowledge and leave implementation to your approval.

**Model-invoked**

- **[guardrails](./skills/guardrails/SKILL.md)**: Inspect a project, then propose and verify its lint, format, test, reproducible setup, dependency upkeep, optional task runner, optional Semgrep and Gitleaks scanning, CI, hooks, and applicable React standards with the user in control.
- **[prototype](./skills/prototype/SKILL.md)**: Build a throwaway prototype to answer a design question: a shareable HTML demo for state/logic questions, or several radically different UI variations toggleable from one route.
- **[diagnosing-bugs](./skills/diagnosing-bugs/SKILL.md)**: Disciplined diagnosis loop for hard bugs and performance regressions: reproduce → minimise → hypothesise → instrument → fix → regression-test.
- **[research](./skills/research/SKILL.md)**: Investigate a question against high-trust primary sources and capture the findings as a cited Markdown file in the repo, run as a background agent.
- **[tdd](./skills/tdd/SKILL.md)**: Test-driven development with a red-green-refactor loop. Builds features or fixes bugs one vertical slice at a time.
- **[domain-modeling](./skills/domain-modeling/SKILL.md)**: Actively build and sharpen a project's domain model: challenge terms against the glossary, stress-test with edge-case scenarios, and update `GLOSSARY.md` and ADRs inline.
- **[codebase-design](./skills/codebase-design/SKILL.md)**: Shared discipline and vocabulary for designing deep modules: a lot of behaviour behind a small interface, placed at a clean seam, testable through that interface.
- **[engineering-principles](./skills/engineering-principles/SKILL.md)**: Selective vocabulary for 25 recurring engineering decisions. Workflows proactively scan its trigger index and load only the matched leaves; user-named principles receive extra emphasis rather than enabling selection.
- **[verify](./skills/verify/SKILL.md)**: Create, run, or maintain portable project instructions for proving behavior through the real UI, CLI, service, mobile app, or public library interface.
- **[formal-verify](./skills/formal-verify/SKILL.md)**: Create, run, or maintain a project-local check of a named property, using a state model, an implementation verifier, or a proof as the claim requires.
- **[statechart](./skills/statechart/SKILL.md)**: Check a TLA+ model with TLC and generate a readable Mermaid statechart with counterexample paths, or chart a Lean 4 proof as a lemma graph and proof tree that flags gaps and axioms, with Pele SVG rendering on request.
- **[code-review](./skills/code-review/SKILL.md)**: Two-axis review of the diff since a fixed point: **Standards** (does it follow the repo's coding standards, plus a Fowler smell baseline?) and **Spec** (does it faithfully implement the originating issue/spec?), run as parallel sub-agents so neither pollutes the other.
- **[how](./skills/how/SKILL.md)**: Trace how a subsystem works today and where its responsibilities live.
- **[why](./skills/why/SKILL.md)**: Explain a decision from the historical record, separating documented rationale from inference.
- **[blast-radius](./skills/blast-radius/SKILL.md)**: Find what a change might break beyond the diff and check the assumption that makes it safe.
- **[unnecessary-code](./skills/unnecessary-code/SKILL.md)**: Find what a change can leave out. Search the repository for existing solutions and try to prove each candidate necessary first.
- **[pr](./skills/pr/SKILL.md)**: Shape a PR body that's fast to review: the smallest visual that makes the change clear, before/after evidence that it works, and a one-way or two-way door call with its blast radius.
- **[technical-writing](./skills/technical-writing/SKILL.md)**: Structure human-facing engineering docs around what the reader needs to learn, do, look up, or understand.
- **[wizard](./skills/wizard/SKILL.md)**: Generate an interactive bash wizard for setup steps only a human can perform, such as credentials, dashboards, migrations, and cutovers.

### Productivity

General workflow tools, not code-specific.

**User-invoked**

- **[grill-me](./skills/grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the decision tree is resolved.
- **[handoff](./skills/handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[teach](./skills/teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./skills/to-questionnaire/SKILL.md)**: Turn a decision blocked on someone else's knowledge into a Markdown questionnaire they can answer asynchronously.
- **[wait-what](./skills/wait-what/SKILL.md)**: Re-pitch the agent's last message with missing context, simpler English, and the project's vocabulary.
- **[reframe](./skills/reframe/SKILL.md)**: Find the expert vocabulary and checked precedents that sharpen an unclear brief.
- **[ketchup](./skills/ketchup/SKILL.md)**: Catch up on what changed in this chat and get the evidence needed for decisions still waiting on you.
- **[recall](./skills/recall/SKILL.md)**: Rebuild where a topic stands from recent chats and current project records.
- **[sharpen](./skills/sharpen/SKILL.md)**: Rewrite a task prompt around better sources, methods, and proof without expanding scope.
- **[show-me-your-work](./skills/show-me-your-work/SKILL.md)**: Keep an append-only decision trail with evidence during long or unattended work.

**Model-invoked**

- **[grilling](./skills/grilling/SKILL.md)**: Interview the user in frontier-based rounds until every branch of the design tree is resolved. The reusable loop behind `grill-me` and `grill-with-docs`.
- **[writing-for-agents](./skills/writing-for-agents/SKILL.md)**: Reference for writing documents agents consume, including skills, `AGENTS.md`, and `CLAUDE.md`.
- **[unslop](./skills/unslop/SKILL.md)**: Cut filler, vague claims, and canned phrasing from a draft without changing its meaning or format.

## Check skill frontmatter

Run `npm ci` and `npm run check-frontmatter` to check both promoted skills and drafts with the skills installer's YAML parser. CI runs the same check on pull requests and pushes to `main`.
