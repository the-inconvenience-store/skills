# Go

Use `testing` in the owning module. Reuse the project's generator if it can replay failures. Otherwise use `pgregory.net/rapid` for structured histories under `go test`. Keep the checker callable from a fixed regression, a generated run, and a calibration. For a small finite domain, ordinary subtests can enumerate the cases without a dependency.

Start fresh state inside each `rapid.Check` callback. Generate actions from the contract's legal choices, not by asking production what to do next. Use fixed subtests for histories that must reach a particular state. Keep Rapid's printed replay command or fail file, and retain the smallest useful history as a regression. Use a nonzero fixed seed for comparisons. For example, from the module root with the package and test names replaced:

```sh
go test ./internal/target -run '^TestTargetOracle$' -count=1 -rapid.seed=42
```

If the project uses native Go fuzzing, add deterministic seed or corpus cases for replay. Ordinary `go test` runs those cases, not a new fuzz campaign. Use a separate bounded `go test -fuzz` run for exploration.

Use the project's Go mutation tool, or [Gremlins](https://gremlins.dev/latest/usage/commands/unleash/) if none is configured. Run in the smallest practical module with a passing baseline. Check the installed version's options before choosing scope. `--diff` limits the mutation set, not necessarily the baseline test run. Default mode runs tests in the mutated package; if the only oracle lives in another package, use the supported cross-package test route or a targeted scratch mutation. Integration mode can run all tests for each mutant, so avoid it unless that cost is justified. Use a fixed seed recognized by the installed generator during both baseline and mutation runs.

Gremlins reports whether tests detect a Go mutation, not which law did. For a fault that matters to the law, make the same change in a scratch copy and replay the named oracle test on clean and mutated code with identical inputs. Use this for a targeted negative control when automation cannot reach the relevant package or mutation. Report that evidence as targeted, not as a full mutation run. A Go mutation run does not cover SQL behind the package.
