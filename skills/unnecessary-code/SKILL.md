---
name: unnecessary-code
description: Find unnecessary code introduced by a change. Use for pre-commit cleanup or to review a diff for redundant tests, duplicated logic and needless complexity.
---

Inspect only what the change introduces. Search the rest of the repository for evidence, not more work.

- **Tests:** What plausible regression would make each new test fail? Look for assertions that always pass, echo a fake's configured answer, repeat coverage or pin incidental wording.
- **Repetition:** Search beyond the diff by behavior as well as name. Compare logic, types, constants and test setup with existing alternatives.
- **Structure:** Look for pass-through wrappers, options nobody supplies and code nothing calls.
- **Impossible cases:** Name the type, schema or earlier check that rules out the branch on every path.
- **Compatibility:** Check release history before dropping support for a format or caller that appears never to have shipped.
- **Comments:** Flag narration of the code or the edit history, not reasons for a decision.

Try to prove each candidate is needed. Check configuration, entry points, build scripts, dynamic loading and what others install, not just imports. Keep trust-boundary checks, permission rechecks after an await, crash recovery, readers for shipped data and anything lint requires. If in doubt, leave it alone.

When implementing, remove only proven waste and verify the result. When reviewing, leave files untouched. Give the file, line, evidence and remedy, naming the existing alternative where one fits. No findings is a valid result.
