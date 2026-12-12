# Local setup and checks

Run from the clone root. The SDK requires Node ≥18.18.0. Use Node 22.12+ for the full release gate including Vite. Have npm, Git on PATH and tar available. Every test script preloads `test/helpers/run-identity.js` using Node's `--import` flag. Even unit runs need a Git checkout.

## Environment

| Name | Purpose |
| --- | --- |
| `SKYZAI_API_KEY` | Merchant README example input to the constructor. The library reads no environment variables itself. Local tests need no merchant credentials. |
| `SKYZAI_APP_ROOT` | Path to a local server Git repository for handler tests and failure proofs. Set it in the invoking shell before those runs. |
| `GIT_NO_REPLACE_OBJECTS` | Set internally for pinned Git reads to ignore replacement refs. |
| `GCLOUD_PROJECT` | Simulated project identity injected into test handlers for network policy checks. |

## Local release gate

Follow the local gate in `RELEASE.md`. Before running the full sequence, check [server prerequisites](features/handler-tests.md). The first two commands alone install the SDK dependencies and run the three SDK suites.

```sh
npm ci
npm run test:all
npm ci --prefix examples/skyzai-pay-dash
npm run lint --prefix examples/skyzai-pay-dash
npm run build --prefix examples/skyzai-pay-dash
npm pack --dry-run
```

Check for exactly the manifest, merchant README and three source modules in the package. The onboarding guide is clone-only. There is no root build, lint, start or deploy script and no checked-in CI workflow. The package runs directly from ES modules.

| Root command | Scope |
| --- | --- |
| `npm test` | SDK, pin admission and identity regressions. Works without a server donor. |
| `npm run test:e2e` | Merchant requests against pinned handlers over loopback |
| `npm run test:server-requirements` | Source isolation, dependency checks, archive lifecycle, expiry and JWT binding |
| `npm run test:all` | Above three in order, stops at first failure |
| `npm run test:prove-failures` | Separate negative controls and restored pass. Requires the same donor. |

After both installs, `npm run dev --prefix examples/skyzai-pay-dash` starts Vite. After building, `npm run preview --prefix examples/skyzai-pay-dash` serves the build. Stop either with Ctrl+C. Opening the demo does not provide a test backend. Keep routine checks offline from merchant services.

Publication is a separate authorized release operation. Confirm the approved version, reviewed server deployment and registry ownership before using any publication instructions. No cloud deployment lives in this package.
