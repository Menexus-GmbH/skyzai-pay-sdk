# Reproducing the server contract

The two handler suites depend on an external local Git repository selected by `SKYZAI_APP_ROOT`. See [commands](../setup-and-commands.md) and `test/README.md`.

1. `test/helpers/run-identity.js` prints SDK HEAD, dirty state and configured server SHA before tests. Untracked files count. Missing Git fails startup. A printed SHA alone does not prove handler loading succeeded.
2. `test/helpers/server-source.js:76` reads `test/server-pin.json`. The full SHA must identify a commit directly with a Functions source directory. The helper archives only the pinned Functions tree into an ignored cache. It never fetches or checks out the donor.
3. The donor's existing Functions install must resolve TypeScript and jsonwebtoken at the archived lockfile versions. The documented baseline uses 5.9.3 and 9.0.3 respectively. The source receipt confirms versions. Transitive integrity is outside this check.
4. `test/helpers/skyzai-server.js:13` transpiles handlers in memory, restricts imports, supplies a fake owner and FakeDb, and exposes three routes on an ephemeral loopback port. Fixture completion uses controlled Mirror evidence. Real Firestore concurrency, native signing and provider behavior remain unverified.
5. Archives are process-owned. Normal exit and handled termination clean them up. Startup prunes managed dead-owner directories conservatively. Reused PIDs may delay cleanup. `test/helpers/archive-worker.js` coordinates lifecycle tests.

## Diagnosing failures

| Failure | Inspect |
| --- | --- |
| Pin missing, malformed, absent locally or wrong object type | `test/server-source.test.js` and configured repository. Preserve the reviewed pin. |
| Version mismatch | Compare the donor install against the archived Functions lockfile. Use a prepared matching donor. |
| Late transfer accepted, JWT binding missing or expiry absent | `test/server-requirements.test.js:216` onward. Escalate the server contract failure before release. |
| Unexpected combined result | `test/runner-failures.test.js` exercises missing and wrong pins, broken E2E and JWT assertions and a restored control in disposable copies. Logs and receipts are intentionally retained under the ignored cache. |

A pin change needs review and a fresh full suite run. The active server checkout and deployed service can both differ from the baseline.
