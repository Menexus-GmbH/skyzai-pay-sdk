# Skyzai Pay contributor guide

Read in order before editing. Paths in prose start at the repository root. This guide describes SDK revision `eeb41ab` as inspected on 2026-12-12.

1. [Project overview](project-overview.md) and [progress tracker](progress-tracker.md) explain scope, release dependencies and unverified work.
2. [Agent workflow](ai-workflow-rules.md) and [setup and commands](setup-and-commands.md) cover safe checks and prerequisites.
3. [Architecture](architecture-context.md) and [folder guide](folder-structure.md) trace the code and its external dependencies.
4. [API and data model](data-model.md) and [coding patterns](code-standards.md) describe compatibility and the golden path for changes.

| If you need to… | Start with |
| --- | --- |
| Diagnose a refused merchant request | [Authentication and errors](features/merchant-access.md) |
| Change an amount, response field or cancellation rule | [Invoices](features/invoices.md) |
| Handle status events, races or late settlement | [Monitoring](features/monitoring.md) |
| Trace the example shop and receipt | [Dashboard](features/dashboard.md) |
| Investigate a server contract regression | [Handler harness](features/handler-tests.md) |

Use the [merchant README](../README.md) for integration examples. Resolve discrepancies against source and tests. A historical report records what ran at that revision.
