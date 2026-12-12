# Architecture and request flow

1. `src/index.js:5` exposes a small ESM facade. Each client binds three methods under `payments`. Its private key belongs to that client.
2. `src/SkyzaiPay.js:110` validates inputs and constructs the wire payload. All three methods pass through `_request` at line 80. Fetch sends authenticated JSON to Skyzai Cloud Functions. An AbortController bounds each request through response parsing.
3. The server rechecks merchant access, selects the token and owns the transaction record. The SDK has no database connection. QR display hands the invoice to a separate buyer app. Only server verification can establish settlement.
4. Each successful method constructs a fresh `Payment`. `src/Payment.js:8` attaches the owning client as a non-enumerable property. A refresh reads raw data through that client's `_getPaymentData` and updates the existing object.
5. `Payment` extends EventEmitter from `events`, the sole runtime dependency. A self-scheduling timeout drives reads. Consumers own listener registration, error handling and teardown. There is no shared payment cache or push subscription.

## Three execution environments

| Environment | Boundary |
| --- | --- |
| SDK consumer | Supplies merchant credentials and retains order context. No automatic create retry or durable order store. |
| Dashboard | Imports the checkout as a local package. Uses the real default backend even on a local development server. |
| Handler tests | Supply a loopback origin and run pinned TypeScript handlers with simulated storage and transfer evidence. See [harness](features/handler-tests.md). |

The constructor validates the endpoint once. Treat the client as trusted mutable state. Never assign a caller-controlled URL to a constructed client.
