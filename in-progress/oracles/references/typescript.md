# TypeScript

Use `@tanstack/oracles` with Vitest and fast-check. Check the installed release's `src/oracle-property.ts` for API details and its setup guidance for release-specific configuration. If the runner is missing, use [Setup](setup.md). A separate Vitest config can select just the oracle tests without replacing an existing suite.

Register each law with `oracleProperty`. Use a literal `owns` list for the entry points that implement the law. The gap runner follows statically resolved calls, not all possible runtime dispatch. Scope `--source` to the files you want judged. Keep a fixed seed or fixed history so a mutation seen only in a random run can be replayed. Bind each `calibrations` entry to the clean history it corrupts.

Use the project-local `oracle-gaps` binary. Check the installed CLI's help for flags. A typical invocation is:

```sh
oracle-gaps --package . --source src/target.ts --seed 42
```

Replace `src/target.ts` with the owned file. Pass `--config` for a dedicated Vitest config. Read the baseline and gap report even when the command exits successfully. An ordinary Vitest failure is not a law-attributed kill. Run the repository's TypeScript check with a config that includes the oracle files; Vitest execution does not typecheck them.

If a change escapes detection, use the gap classification to start the investigation. For example, `not-infected` points toward a history that makes the mutated condition differ; `not-observed` points toward a missing observation or a change that does not propagate; `not-judged` means an observation changed without a rejecting law. A run limited to selected mutant IDs is partial. The runner does not mutate Go or SQL called by the driver.
