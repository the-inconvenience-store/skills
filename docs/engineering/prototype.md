Quickstart:

```bash
npx skills add the-inconvenience-store/skills --skill=prototype
```

```bash
npx skills update prototype
```

[Source](https://github.com/the-inconvenience-store/skills/tree/main/skills/prototype)

## What it does

`prototype` builds a small, disposable program whose only job is to answer one design question: does this state model feel right, or what should this UI look like.

The code is **throwaway from day one**. [Engineering-principles](https://aihero.dev/skills-engineering-principles) selection follows the question, the user's experience, and the experiment's cost and reversibility, reusing guidance already available in context. A cheap experiment does not automatically require exploring competing designs.

## When to reach for it

Type `/prototype`, or the agent reaches for it automatically when a task fits.

Reach for it when you have a design question that's hard to settle on paper, such as a state machine with cases you can't hold in your head, or a screen you can't picture until you see a few versions side by side. If instead something already built is misbehaving and you need to find out why, use [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs); prototyping explores what to build, not why the built thing is broken.

A [wayfinder](https://aihero.dev/skills-wayfinder) map can also send you here through a `prototype` decision ticket. Work it with the human who can judge the result, then link the artifact from that ticket; the point is to resolve the design question, not to treat the ticket as production implementation.

## Two branches

The question decides the shape. Before designing or building, the agent reads the matching guide:

- **"Does this logic / state model feel right?"**: [LOGIC.md](https://github.com/the-inconvenience-store/skills/blob/main/skills/prototype/LOGIC.md) describes a self-contained HTML demo with a state panel, free play, and guided scenarios. A non-developer can open it and explore awkward cases in domain language.
- **"What should this look like?"**: [UI.md](https://github.com/the-inconvenience-store/skills/blob/main/skills/prototype/UI.md) describes comparing structurally different variants on one route, preferably on an existing page with real data. A floating bar lets you switch between them, and `?variant=` lets you share a specific variant.

Both branches surface the full relevant state and keep it in memory by default. If persistence itself is the question, the prototype uses a clearly marked scratch database or local file, not production state.

## Keep the prototype as a primary source

A finished prototype leaves two things. The **answer** (the verdict plus the question it settled) is what you capture durably (a commit message, an ADR, an issue). The **prototype itself is a primary source**: the runnable evidence the answer came from.

The prototype doesn't belong in the main branch: no tests, no error handling, nothing to maintain. But that's not a reason to destroy it. Once the answer is captured, fold any validated decision into the real code, then capture the prototype on a throwaway branch (out of main, never merged) and leave a context pointer to it on the implementation issue. The main branch stays clean; the raw exploration stays one click away for anyone who wants to re-run it. A prototype left rotting in the main branch has outlived its purpose; a prototype captured as a primary source on a side branch hasn't.

## Common questions

**Wait, isn't the prototype supposed to be deleted?**
Not any more. It used to be: build it, keep the answer, bin the code. The sharpest objection to that was never about speed: it was *who picks up the work next [session](https://www.aihero.dev/ai-coding-dictionary/session), and what do they have to work from?* A prose summary of a prototype loses the thing that made it convincing. So the prototype is now treated as a [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source): it lands on a `prototype/<name>` branch out of main and the implementation issue points at it. What changed is where the code lives, not the discipline; it still never merges into main.

**It used to build a terminal app. Where did that go?**
The logic branch now emits a single shareable HTML file instead. A terminal app can only be driven by someone with the repo cloned and a runtime installed, which rules out exactly the people whose opinion the prototype needs: the designer, the PM, the domain expert who knows what the state model is supposed to mean. One self-contained file that opens by double-click and survives being emailed can be driven by anyone. The pure logic module underneath is unchanged, and is still the part that lifts into the real code.

**An agent told me to `/prototype` when I should have been implementing.**
Known, and it is a naming problem. `prototype` is a generic, appealing word that reads to a flow-unaware agent as "the obvious next step" once tickets exist, so it gets recommended by name even where the design was fully settled in conversation. If you already know what to build, the next step is `/implement`, per ticket. Reach for a prototype only when a specific design question is genuinely unresolved and talking won't resolve it.

**Should I prototype the whole application before building any of its production features (say, to demo it to prospects)?**
That is a different artifact wearing this skill's name. A prototype here is scoped to one question, and "what is the whole app?" isn't one. A full-app prototype has no natural stopping point, so it becomes the production app by momentum: the cleanup pass never happens, and code written under prototype rules (no tests, no error handling) ends up in front of users. If you need a sales demo, build it deliberately as a demo and be explicit that none of it is production. If you need to settle a design question, cut it down to that question.

**How do I run it in its own session?**
A prototype generates a lot of [context](https://www.aihero.dev/ai-coding-dictionary/context) you don't want in the thread that asked the question, so use a separate session and bring back the answer and its evidence pointer. [handoff](https://aihero.dev/skills-handoff) is the bridge in both directions. The code itself belongs close to the module or page it is exploring, following the project's routing conventions, not in an invented top-level structure.

**Isn't this the fastest possible way to burn tokens?**
It can be, if you prototype questions you could have answered by talking, or let one prototype sprawl across a whole feature. The comparison that matters isn't tokens against zero; it's [tokens](https://www.aihero.dev/ai-coding-dictionary/token) against building the wrong state model and finding out after it has production callers. Keep the question narrow and the run short, and the spend stays proportionate.

## It's working if

- One explicit question explains why the prototype exists, and the demo or variant plan states it.
- A non-developer can open the logic file, follow a walkthrough, and see the full relevant state change.
- UI variants disagree structurally and can be compared on the same route, not only as separate mockups.
- The answer is recorded durably; main keeps the validated decision, while the implementation issue points to the throwaway branch holding the runnable evidence.

## Where it fits

`prototype` is a reach-for-it-anytime standalone: you drop into it to resolve a design question, then drop back out. Its answer often feeds [to-spec](https://aihero.dev/skills-to-spec), while [engineering-principles](https://aihero.dev/skills-engineering-principles) supplies the selective decision rules behind the experiment and [domain-modeling](https://aihero.dev/skills-domain-modeling) records durable domain decisions. When you're unsure which skill or flow fits, [ask-inconvenient](https://aihero.dev/skills-ask-inconvenient) routes you.
