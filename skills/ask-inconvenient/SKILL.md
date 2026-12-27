---
name: ask-inconvenient
description: Ask which skill or flow fits your situation. A router over the skills in this repo.
disable-model-invocation: true
---

# Ask Inconvenient

You don't remember every skill, so ask.

This is a recommendation, not an execution step. Read the destination's `SKILL.md` before recommending it or saying a step can be skipped. Mention setup only when it changes the next action. Give one next command, the reason it fits, and at most one ready-to-send prompt with the goal and relevant constraints or evidence. If no skill is needed, give the prompt alone. For a multi-step flow, name the next step first.

Route a named intent directly. If two routes would lead to materially different actions and the context does not settle which one the user wants, ask one question that separates them. Do not invoke the recommended skill or start the work, even if the request also describes the work.

## Start with intent

| The user wants to | Recommend |
| --- | --- |
| Run a scoped engineering task without picking the workflow | `/inconvenient-mode` with the goal and what should be true when done. This starts work; `/ask-inconvenient` only recommends. |
| Understand how code works today or where responsibility lives | `/how`. For why a decision was made, use `/why`. |
| Find the right words for an unclear idea | `/reframe`. For decisions that need an interview, use `/grill-with-docs` in a repo or `/grill-me` without one. |
| Improve an already scoped task prompt before sending it | `/sharpen`. Use `/reframe` instead if the problem itself is unclear. |
| Check whether you understood their ask | Offer the prompt: “Restate my goal, the problem, and what is still ambiguous. Do not start the work.” |
| See what a change might break elsewhere | `/blast-radius`. For Standards and Spec review use `/code-review`; for evidence that the changed path works use `/verify`. |
| Find what a change can leave out before committing or during review | `/unnecessary-code`. |
| Catch up on this chat and see what still needs their decision | `/ketchup`. For one confusing reply use `/wait-what`; for a fresh agent to take over use `/handoff`. |
| Reconstruct where recent work on a topic stands across chats and project records | `/recall`. Use `/ketchup` for this chat alone or `/handoff` to package context already in hand. |
| Record consequential decisions and their evidence during authorized work | `/show-me-your-work`. Use `/why` to reconstruct rationale after the fact. |
| Investigate a broken or slow behavior | `/diagnosing-bugs`, or the triage on-ramp for an unprocessed inbox. |
| Learn from a session, a recurring mistake, or a skill that did not help | `/retro`. Use `/retro time` only when the user wants measured time accounting. |
| Draft or organize engineering docs for people | `/technical-writing`. For instructions agents follow use `/writing-for-agents`; for a PR body use `/pr`. |
| Tighten the wording of an existing draft without changing its meaning | `/unslop`. |
| Turn an idea into shipped work | Follow the main flow below. Use `/wayfinder` if the decisions are too large and unclear for one session. |

A **flow** is a path through the skills. Most paths run along one **main flow**, and two **on-ramps** merge onto it. Everything else is standalone, or a vocabulary layer that runs underneath.

## The main flow: idea → ship

The route most work travels. You have an idea and want it built.

1. **`/grill-with-docs`**: sharpen the idea by interview. Start here whenever you are **working in a working directory**: it's stateful, retaining what it learns in `GLOSSARY.md` and ADRs. (No working directory? Use `/grill-me` instead, covered under Standalone. Both run the same `/grilling` primitive; `grill-with-docs` is the one that leaves a paper trail, which makes it the better of the two whenever a repo is there to leave it in.)
2. **Branch: can you settle every question in conversation?** If a question needs a runnable answer (state, business logic, a UI you have to see), detour through a prototype, bridged by **`/handoff`** in both directions (a prototype lives in its own directory, which is exactly what `/handoff` is for; see Phase boundaries):
   - **`/handoff`** out, then open a fresh session against that file,
   - **`/prototype`** to answer the question with throwaway code,
   - **`/handoff`** back what you learned, and reference it from the original idea thread.
3. **Branch: is this a multi-session build?**
   - **Yes** → **`/to-spec`** (turn the thread into a spec), then **`/to-tickets`** to split it into tracer-bullet tickets, each declaring its **blocking edges**. Then work the tickets one of two ways:
     - **`/implement`** per ticket, **`/clear`ing context between each one**. On a local tracker that's one file per ticket under `.scratch/<feature>/issues/`, worked blockers-first by hand; on a real tracker the edges become native blocking links, so any ticket whose blockers are done can be grabbed. Each session reads its ticket and linked spec, if any.
     - **`/implement-spec`** for the whole spec in one run. It reads the tickets as a **task graph**, assigns each ticket on the ready **frontier** to its own implementer, and delegates merges onto one **integration branch**. Reach for it when you want subagents to do the work and one session to coordinate it.
   - **No** → **`/implement`** right here, in the same context window.

   Either way, **`/implement`** builds each issue by selecting the relevant **`/engineering-principles`**, driving **`/tdd`** one red-green slice at a time, running **`/code-review`**, addressing accepted findings, then calling **`/verify`** against the final real user or consumer surface. `/implement-spec` runs the same disciplines across the graph: its implementers select principles and drive `/tdd` per ticket, then it runs one `/code-review` and one `/verify` over the integration branch. Reach for `/tdd`, `/code-review`, or `/verify` directly when you need only that discipline.

   Ready to publish? **`/ship`** rebases the working branch onto fetched `main` or `master`, resolves conflicts, verifies the result, commits and pushes its work, then opens or updates the PR. It calls **`/pr`** to shape the body: the smallest visual that shows the change, before/after evidence that it works, and a one-way or two-way door call. Reach for `/pr` alone when only the body needs work; it is model-invoked.

4. **`/retro`** closes the loop. After a build, and especially one that went sideways, it looks back over the current session and proposes changes to the agent's **environment**, not the code: navigation pointers, automated checks, the coding standards `/code-review` enforces, steering files, tooling. Use **`/retro <session>`** for another session. Mechanical mistakes become deterministic checks (or a whole `/guardrails` run when the repo has no baseline at all), and judgement calls become coding standards. Standard retro shares the time mode's diagnostic knowledge and can use scoped timing evidence without requiring a full audit. For a **measured time audit**, use **`/retro time`**: it defaults to this repo's trailing 90 days, including subagents; **`/retro time <session>`** or an explicit period narrows or overrides that scope. An explicit natural-language request for measured time analysis also selects time mode. Time mode focuses on performance rather than repeating the full general retrospective. Both modes are user-invoked and proposal-only.

### Context hygiene

Keep steps 1–3 in **one unbroken context window** (don't compact or clear until after `/to-tickets`) so the grilling, spec, and tickets all build on the same thinking. Each `/implement` then starts fresh from those artifacts. Run `/retro` in the session it's looking back on, before you clear; after clearing, point it at that session's log instead.

The limit on this is the **[smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**: the window (~150k tokens on state-of-the-art models) within which the model still reasons sharply. If a session approaches it before `/to-tickets`, don't push on degraded; `/compact` at the nearest phase boundary and carry on (see Phase boundaries).

## On-ramps

A starting situation that generates work, then merges onto the main flow.

- **Bugs and requests piling up** → **`/triage`**. It moves issues through triage roles and produces agent-ready issues, which **`/implement`** later picks up.

  Triage is only for issues **you didn't create**: bug reports, incoming feature requests, anything that arrives raw. Tickets that `/to-tickets` produced are already agent-ready, so **don't triage them**.

- **Something's broken** → **`/diagnosing-bugs`**. For the hard ones: the bug that resists a first glance, the intermittent flake, the regression that crept in between two known-good states. It refuses to theorise until it has a **tight feedback loop**: one command that already goes red on *this* bug. Then it fixes with a regression test. Once the fix is in, run **`/retro`** in the same session to ask what would have prevented the bug; where the real finding is that there's no good seam to lock it down, that's a job for **`/improve-codebase-architecture`**. The skill calls neither itself; both are user-invoked.

- **A huge, foggy effort: a greenfield project or a huge feature build, too big for one session** → **`/wayfinder`**, the most cognitively demanding flow here. When the way from here to the destination isn't visible yet, it charts a **shared map** of **decision tickets** on the issue tracker and resolves them one at a time, producing **decisions, not deliverables**, until the fog is pushed back and the way is clear. Where **`/grill-with-docs`** sharpens an idea you can hold in one session, wayfinder is for the idea you can't, and it's slower and denser, so save it for exactly that, never a well-scoped feature.

  When the map clears, **it hands off, it doesn't build**: merge onto the main flow at **`/to-spec`**, which collapses the map's linked decisions into a buildable plan, then `/to-tickets` and `/implement` as usual. Looping the map straight into `/implement` skips that collapse and throws the linked detail away, so go straight to `/implement` only when the effort turned out genuinely small.

## Choose a testing approach

- **`/tdd`**: Start a fix or feature with a failing test at the agreed public boundary. Choose it when a few concrete examples cover the risk.
- **`/oracles`** (WIP, local development installs only): Choose it before changing behavior that can break across inputs or sequences. Compare real code with an independent model, then check which faults the test catches. The oracle can be the failing test in TDD. Use oracle review to challenge an existing check, not as a routine PR gate. Read `in-progress/oracles/SKILL.md` for the draft; it is not in the plugin.
- **`/formal-verify`**: Choose it when a named property must hold across every state, ordering, or input in a stated scope. Use it during design or to run an existing project check. A model result is not evidence from the shipped surface; use `/verify` for that.

## Codebase health

Not feature work, just upkeep.

- **`/improve-codebase-architecture`**: run whenever you have a spare moment to keep the codebase good for agents to operate in. It surfaces **deepening opportunities**; picking one _generates an idea_ you can take into the main flow at `/grill-with-docs`. It's the survey that finds the candidates; **`/codebase-design`** (below) is the bench you design the chosen one on.
- **`/verify`**: create, run, or maintain the project's real-surface verification route. In the main flow, `/implement` uses Run after review. Reach for it directly to bootstrap `docs/agents/verification/`, prove a standalone change, or audit the feature map after the application moves.
- **`/prune-tests`** (WIP, local development installs only): prune redundant or behavior-free tests while preserving independent contracts. Use it for existing test-suite upkeep, `/tdd` for authoring new proof. Read `in-progress/prune-tests/SKILL.md` for this user-invoked draft; it is not in the plugin.

## Vocabulary underneath

Three model-invoked references run *beneath* the other skills, each the single source of truth for its vocabulary. Reach for them directly when the **words**, not the process, are the problem; or let the skills above pull them in.

- **`/domain-modeling`**: sharpen the project's *domain* language: challenge a fuzzy term, resolve an overloaded word ("account" doing three jobs), record a hard-to-reverse decision as an ADR. It's the active discipline `/grill-with-docs` drives to keep `GLOSSARY.md` a clean glossary.
- **`/codebase-design`** is the deep-module vocabulary (module, interface, depth, seam, adapter, leverage, locality) for designing a module's *shape*: a lot of behaviour behind a small interface at a clean seam. `/tdd` and `/improve-codebase-architecture` both speak it.
- **`/engineering-principles`**: selective decision vocabulary for implementation, architecture, migration, verification, and parallel work. Workflows reuse relevant references already in context and revisit selection when a new material decision appears. Workers receive relevant constraints and select additions for their own slice; name a principle when you want to force extra emphasis.

## Phase boundaries

A **phase** is a chunk of work inside a session: the grilling, the implementation, the QA. At the **boundary** between two of them you have five options, and picking between them is the fuzziest decision in this whole map:

- **Continue**: stay put. Costs nothing, loses nothing.
- **`/clear`**: empty the window, when nothing here matters to what's next.
- **`/handoff`**: write a portable markdown file. Narrow: only for a **new harness**, a **new directory**, a **colleague**, or forking a side task **mid-phase**. What it buys is portability.
- **Subagent**: send a tightly-scoped task to its own window and get a report back.
- **`/compact`**: compress this context and seed a fresh session with it. The **default**, at the bottom of the tree rather than the first reach.

Read [PHASE-BOUNDARIES.md](PHASE-BOUNDARIES.md) for the ordered tree: the five questions, the reasoning behind each branch, and why the primary-source cost makes **Continue** the one to rule out first. Make the decision **at** a boundary; mid-phase, continue or split the rest into subagents.

## Standalone

Off the main flow entirely.

- **`/grill-me`**: the same relentless interview as `/grill-with-docs`, but **stateless**: it saves nothing locally and builds no `GLOSSARY.md`. Reach for it when you are **not working in a working directory** (sharpening a plan, a design, a piece of writing, anything with no repo under it). If you are in a working directory, use `/grill-with-docs` instead: it runs the same interview and leaves a paper trail, so it is strictly the better one.
- **`/grilling`** is the interview primitive: the agent settles relevant facts before presenting a round of decisions, and the decisions are yours. `/grill-me` and `/grill-with-docs` are the two named ways in, and `/triage`, `/wayfinder` and `/improve-codebase-architecture` all run it internally. Reach for it directly only when you want the interview with no wrapper around it.
- **`/prototype`** is a small, throwaway program that answers one design question: does this state model feel right, or what should this UI look like. Throwaway is a constraint on how the code is written, not a promise to destroy it: the answer folds into the real code, and the prototype itself is kept as a **primary source** on a `prototype/<name>` branch out of main, pointed at from the implementation issue. It's the detour in step 2 of the main flow, but reach for it any time a design question is hard to settle on paper.
- **`/parity`**: reproduce supplied designs using project components and existing application contracts. It reads and renders references, captures a baseline, compares the requested screens, then batches corrections and refreshes only affected evidence. New backend capabilities require explicit scope; unrelated bugs are reported separately. Use it directly for visual implementation, `/implement` for settled behavior from specs or tickets, and `/prototype` for design exploration. When explicitly combined with `/implement`, the enclosing workflow runs engineering gates once.
- **`/statechart`**: check a TLA+ transition model and generate a Mermaid chart from the explored graph or counterexample, or chart a Lean 4 proof as a lemma graph and proof tree that flags gaps, failing steps, native code, and custom axioms, with SVG on request. Use it before implementation to review a design or after a formal check to explain a trace or a proof.
- **`/research`**: delegate reading legwork to a **background agent**: it investigates a question against **primary sources**, then leaves a cited Markdown file in the repo. Keep working while it reads. The file it produces is something to take *into* the main flow at `/grill-with-docs`; research feeds the thinking, it doesn't replace it.
- **`/to-questionnaire`**: when the thing blocking you isn't in your head or the codebase but in **someone else's**, this writes them a questionnaire to fill in. It's the inverse of `/grill-me`: instead of interviewing you about the subject, it interviews you about the **send** (who it's going to, what you need back) and aims the questions at the gap. What comes back is material for `/grill-with-docs` or `/to-spec`.
- **`/wizard`** is for the steps only a **human** can take: provisioning infrastructure, setting up credentials or CI secrets, clicking through an unfamiliar third-party dashboard, running a one-off migration or cutover. It generates an interactive bash script that opens each URL, captures each value, and writes it into `.env` and GitHub secrets, so the procedure stops being something you re-explain to an agent every time. Model-invoked, so the agent reaches for it the moment it hits a wall only you can pass. If the agent could just do it itself, it should; this is for where a human is genuinely in the loop.
- **`/wait-what`** is the corrective for a message that didn't land. Use it mid-conversation, inside any other skill, and the agent re-pitches what it just said with the context you were missing, in plain English, using the `GLOSSARY.md` vocabulary. It works after the fact; `/grill-with-docs` is the upfront cure, because a shared language agreed early is what stops the jargon arriving at all.
- **`/teach`**: learn a concept over multiple sessions, using the current directory as a stateful workspace.
- **`/ea`** (WIP, local development installs only): an executive assistant you hand anything to; it delegates to fresh subagents and remembers what it learns in a dated wiki, so you never manage its context. Decisions stay with you; environment changes start as offers after observed friction. Read `in-progress/ea/SKILL.md` for this user-invoked draft; it is not in the plugin.
- **`/writing-for-agents`** is the reference for writing documents agents consume: skills, AGENTS.md, pointed-at docs.
- **`/clean-copy`** (WIP, local development installs only): cut user-facing interface copy that should not exist before polishing wording. Keeps necessary consequences, scope facts, empty-state guidance, and units. Model-invoked. Read `in-progress/clean-copy/SKILL.md` for this draft; it is not in the plugin.
- **`/perfect-docs`** (WIP, local development installs only): measure a library's docs site against a target state: a quick start per mode, Learn, Guides, and Reference with one home per fact, concepts in learning-graph order, and CI checks for examples, coverage, cross-links, links, and redirects. Model-invoked. Use `/technical-writing` for an individual tutorial, guide, or design doc. Read `in-progress/perfect-docs/SKILL.md` for this draft; it is not in the plugin.

## Preconditions

One run-once entry point chains repository configuration, development guardrails, and real-surface verification. Guardrails remains available separately when only the quality strategy changes.

- **`/bootstrap-skills`**: run before your first engineering flow. It configures the issue tracker, triage labels, and domain-doc layout; invokes `/guardrails` to establish the approved development baseline; then invokes `/verify` to create or maintain `docs/agents/verification/` and prove one mapped feature.
- **`/guardrails`**: run when starting a repo or overhauling its **guardrails**. It inspects the project, then proposes one reproducible lint, format, test, dependency-upkeep, optional task-runner, optional Semgrep and Gitleaks scanning, CI, and hook setup for your approval. It also handles generated-code drift and researches equivalent standards for undocumented ecosystems. For a new React application it asks whether to adopt Bulletproof React-inspired application standards. It installs and verifies only what you accept; re-run it when the stack or quality strategy changes.
