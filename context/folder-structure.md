# Where to edit

| Root-relative path | Responsibility |
| --- | --- |
| `package.json`, `package-lock.json` | Entry point, engine, scripts, package allowlist and locked dependency graph |
| `src/index.js`, `src/SkyzaiPay.js`, `src/Payment.js` | Exports, merchant HTTP client, payment snapshot and listeners respectively |
| `test/sdk.test.js` | Local client tests with controlled Fetch and polling behavior |
| `test/payment.e2e.test.js`, `test/server-requirements.test.js` | Loopback contract and server release requirements |
| `test/README.md`, `test/server-pin.json` | Fixture prerequisites and exact server revision |
| `test/helpers/run-identity.js`, `test/helpers/server-source.js` | Startup receipt, Git archive and dependency checks |
| `test/helpers/skyzai-server.js`, `test/helpers/archive-worker.js` | Loopback handler adapter and lifecycle worker |
| `test/.cache/` | Ignored transient archives and retained failure proofs. Other runs may be active. |
| `test/server-source.test.js`, `test/run-identity.test.js`, `test/runner-failures.test.js` | Harness regressions and deliberate failure proofs |
| `examples/skyzai-pay-dash/` | Private React application with its own manifest, lockfile, lint and build configuration |
| `context/` | Contributor guide. The example's `examples/skyzai-pay-dash/src/context/` contains React state providers. |
| `README.md`, `RELEASE.md` | Merchant guide and historical release handoff with local gates |
| `docs/changes/` | Dated change reports. Read `docs/changes/README.md` for report provenance. |
| `.gitignore`, `.npmignore` | Local output exclusions and packaging rules. Verify actual package contents with the dry run. |

Server Functions and native buyer sources live outside this clone. The SDK has no generated distribution to edit. For the demo, start at [App.jsx](../examples/skyzai-pay-dash/src/App.jsx) and follow its imports to identify mounted screens.
