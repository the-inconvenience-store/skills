# .NET

Use FsCheck with xUnit in the owning test project. Match the integration package to the existing xUnit major version: `FsCheck.Xunit` for v2 or `FsCheck.Xunit.v3` for v3. Check the installed release's [runner documentation](https://fscheck.github.io/FsCheck/RunningTests.html) for supported APIs and replay syntax. If the runner is missing, use [Setup](setup.md); keep the project's SDK, target frameworks, and runner intact.

Register each law as a named FsCheck property. Keep the checker callable from generated histories, fixed xUnit regressions, and calibrations. Create fresh model and production state for each generated history, including shrink attempts. Generate legal actions from the contract rather than asking production which action to take. Shrink histories while preserving the preconditions needed to reach the behavior. Enumerate small finite domains with ordinary xUnit tests when generation adds nothing.

Retain FsCheck's reported replay value and the smallest useful failing history. Use the installed integration's `Replay` setting to run identical cases for clean, calibration, and mutation comparisons; a new random run is not a replay. Keep important witnesses as fixed regressions so they survive generator or dependency changes. Run the named oracle through the project's existing test command. For a VSTest-based project, replace the project path and test name in:

```sh
dotnet test tests/Target.Tests/Target.Tests.csproj --filter 'FullyQualifiedName~TargetOracle'
```

Check the runner's filtering syntax before using this example with Microsoft.Testing.Platform. Confirm the intended property was discovered and executed; a successful command with no matching tests is not a baseline.

Use project-local Stryker.NET for C# mutation testing. Reuse the repository's .NET tool manifest, or create one if absent, and install a compatible, explicitly pinned `dotnet-stryker` version with `dotnet tool install --local`. Restore existing tools with `dotnet tool restore`. Check `dotnet stryker --help` and the installed version's [configuration options](https://stryker-mutator.io/docs/stryker-net/configuration/) before choosing scope.

Run from the owning test project with a passing baseline. Select the production project with `project` (the referenced project file name, not a path), restrict `mutate` to owned source files, and use `test-case-filter` to select the oracle tests. Pin the target framework when the project targets more than one. Save repeatable adoption settings in the test project's `stryker-config.json`; the scoped invocation is then:

```sh
dotnet stryker
```

Read the mutation report, not just the exit code or aggregate score. Distinguish survivors and uncovered code from timeouts, build errors, and runner failures. Stryker.NET reports test detection, not attribution to an individual law. For a fault that matters to a law, replay the named oracle on clean and scratch-mutated code with identical histories to establish attribution or cover a mutation the tool cannot express. Report this as a targeted negative control, not a full mutation run.

FsCheck can exercise F# production, but Stryker.NET's C# mutation scope does not cover F# source, SQL, or native code behind the .NET entry point. Use a compatible mutation tool or targeted scratch mutation for those boundaries and report the uncovered scope explicitly.
