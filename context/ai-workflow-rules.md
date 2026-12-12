# Agent workflow

## Before editing

- Read the [index](README.md), task scope and [current limitations](progress-tracker.md). Run `git status --short --branch` and `git log -1 --oneline` to identify the checkout and existing edits. Confirm the intended base. Preserve unrelated work.
- Separate product decisions from implementation approval. Research, historical reports and release recipes alone do not authorize changes to other repositories, live services or published packages.
- Trace the relevant export, request, snapshot and consumer. Compare tests with the actual pinned contract before changing expectations.

## During work

- Use synthetic fixtures. Keep credentials, identity data, full authorization headers and private payloads out of logs, screenshots, reports and commits.
- Use loopback for integration tests. Avoid live merchant calls, real transfers and cloud operations during local verification.
- Keep donor input read-only. Never silently substitute server HEAD, relax dependency checks or change the pin to make a test pass.
- Preserve the difference between local timeout, server refusal and verified settlement. Stop listeners and clean up any processes and temporary artifacts you started.

## Evidence before handoff

- For documentation, check paths, line references, commands, links and secret exposure. Run `git diff --check` and inspect `git status --short --untracked-files=all`. Open new files separately because a normal diff omits them.
- For client changes run `npm test` and the full handler gate for contract changes. For dashboard changes run its lint and build. For release readiness use the complete [gate](setup-and-commands.md).
- Report the exact checks, exit outcomes, SDK revision and dirty state, server pin when applicable and any skipped checks. Label missing evidence unverified. Follow `docs/changes/README.md` for change-report regeneration at integration.
