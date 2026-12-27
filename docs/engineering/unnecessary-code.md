Quickstart:

```bash
npx skills add the-inconvenience-store/skills --skill=unnecessary-code
```

```bash
npx skills update unnecessary-code
```

[Source](https://github.com/the-inconvenience-store/skills/tree/main/skills/unnecessary-code)

## What it does

Finds code a change can safely leave out. The agent searches the whole repository for evidence but only acts on what the change introduced.

## When to reach for it

Type `/unnecessary-code`, or the agent can reach for it automatically during cleanup or review. For a full check against requirements and standards, use [code-review](https://aihero.dev/skills-code-review).

## Try to prove it's needed

A helper with no imports might be a build entry point. A second permission check might protect against access revoked while a request was in flight. The agent looks for those reasons before suggesting a deletion.

## Common questions

**Will it edit the PR during review?** No. Review produces evidence and a proposed fix. During implementation the agent can simplify its own change before final checks.

**Does a passing test count as useful?** The question is which regression it could catch. A test that only checks a fake's own answer stays green even when the product breaks.

## Where it fits

Use this focused check before committing or alongside an independent review. See [ask-inconvenient](https://aihero.dev/skills-ask-inconvenient) for related workflows.
