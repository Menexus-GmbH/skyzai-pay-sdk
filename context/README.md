# Skyzai Pay contributor guide

This clone contains the merchant SDK and a checkout demo. The demo contacts the real service. Start with local tests that need no key.

1. Read the [overview](project-overview.md) for package names and ownership, then the [workflow](ai-workflow-rules.md) for scope and verification.
2. Run the [local SDK checks](setup-and-commands.md#first-run) from the Git checkout. Only handler tests need a separate server repository.
3. Follow one request through the [architecture](architecture-context.md). Use the [file map](folder-structure.md) to locate its implementation and tests.
4. Pick the relevant guide below. Before changing a contract, check the [API fields](data-model.md) and [coding patterns](code-standards.md).

| Task | Guide |
| --- | --- |
| Diagnose rejected keys, HTTP codes or transport failures | [Merchant access](features/merchant-access.md) |
| Check decimal input, missing metadata or cancellation | [Invoices](features/invoices.md) |
| Trace a scan, transfer evidence or delayed settlement | [Buyer handoff](features/settlement.md) |
| Debug duplicate callbacks, stale reads or polling deadlines | [Monitoring](features/monitoring.md) |
| Trace checkout state, cancellation or receipt rendering | [Dashboard](features/dashboard.md) |
| Reproduce a server regression or diagnose pin failures | [Handler tests](features/handler-tests.md) |
| Assess a release | [Progress and limits](progress-tracker.md) and [local gate](setup-and-commands.md#local-release-gate) |

Paths in prose start at the repository root unless stated otherwise. Use the [merchant README](../README.md) for integration examples. Check current code and tests before relying on the [December review](REVIEW-2026-12-12.md) or historical reports.
