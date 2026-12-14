# Setup

Use **minimal setup** to run the first oracle. Use **adoption** when the user requests a durable repository workflow or an upgrade. Do not install a runner for a probe that the project can already run.

## 1. Find the owning package

Identify the module that owns the behavior, its test runner, toolchain versions, dependency policy, and the existing commands for tests, checks, and CI. Find the smallest scope that reaches the intended entry point. Select the adapter for the production language, not the language of the driver: [TypeScript](typescript.md), [Go](go.md), or [.NET](dotnet.md). In a mixed stack, make the test and mutation scopes explicit.

Done when there is a named module, intended test placement, and a plan for the baseline, replay, and mutation commands.

## 2. Minimal setup

Reuse compatible project-local tools. Add only missing dependencies and config needed for the intended oracle in the owning package. Keep the existing suite and runtime versions intact. If the required tool would force an upgrade of the project's runner or compiler, present the isolated option and the compatibility limit. Avoid global installs, CI changes, and repository instruction edits in this mode.

For TypeScript, check the selected TanStack release's peer requirements and ensure the Vitest config selects the intended file without replacing the project's other test paths. For Go, place the oracle in an appropriate `_test.go` file and keep the generator in the owning module. For .NET, add the compatible FsCheck xUnit integration to the owning test project and pin `dotnet-stryker` in a repository-local tool manifest. Pin tooling through the project's existing mechanism. Mutation tools need only be available where the mutation run executes.

Done when the intended test is discovered and runs against real code. Return to [Design](design.md) for baseline and sensitivity. Missing setup is not a product failure.

## 3. Adoption or upgrade

Keep the first oracle as the acceptance check. If none exists, return to the main workflow for exploration and design before calling adoption complete. Expose focused, repository-local commands for the baseline and mutation run, document how to replay a specific failure, and record what production those commands cover. Use the project's lint and typecheck route; add release-specific oracle lint only when the project is adopting it and the toolchain supports it. Check that any new lint rule detects a targeted violation.

Update existing repository instructions only as needed to make the commands and ownership findable. If the user asks to add CI, keep the default run focused and reproducible; schedule a broader run separately if its cost warrants it. For an upgrade, compare the existing oracle on the same histories and inspect changes in mutation coverage rather than comparing raw scores alone.

Done when a maintainer can rerun the oracle, replay a failure, and challenge it from documented project-local commands. Report versions and paths changed, baseline and mutation results, and what remains untested. A healthy install alone is not adoption.
