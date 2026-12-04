# In Progress

Skills that are still being developed. They're not ready to ship, so expect rough edges, breaking changes, and abandoned experiments. They're excluded from the plugin and the top-level README until they graduate to a stable bucket.

- **[loop-me](./loop-me/SKILL.md)**: Grill yourself into implementable workflow specs over multiple sessions, using the current directory as a stateful workspace. User-invoked.
- **[chief-of-staff](./chief-of-staff/SKILL.md)**: Coordinate a long-running goal by delegating work to fresh subagents and keeping a dated wiki for the next session. Offer environment changes after observed friction. User-invoked.
- **[claude-handoff](./claude-handoff/SKILL.md)**: Hand the current conversation off to a fresh background agent that picks up the work immediately, seeded with a handoff summary via `claude --bg`. User-invoked.
- **[setup-ts-deep-modules](./setup-ts-deep-modules/SKILL.md)**: Wire dependency-cruiser into a TypeScript repo so each package is a deep module: implementation hidden in subfolders, reachable only through its entry-point files, tests exercising it through those. User-invoked.
- **[software-factory](./software-factory/SKILL.md)**: Shared language for designing a software factory: the tasks it runs, the services it plugs into, the brakes that keep it safe, and dated surveys for choosing each service. User-invoked.
- **[clean-copy](./clean-copy/SKILL.md)**: Cut interface copy that should not exist, preserving necessary consequences, scope facts, empty-state guidance, and units. Model-invoked.
- **[perfect-docs](./perfect-docs/SKILL.md)**: The target state for a library's docs site: quick starts, Learn, Guides and Reference, one home per fact, concepts in learning-graph order, every code example checked against the source, every export covered, rigorous cross-links and redirects. Model-invoked.
- **[oracles](./oracles/SKILL.md)**: Check TypeScript and Go behavior against independent models, then use mutation testing to find faults the checks miss. User-invoked.
