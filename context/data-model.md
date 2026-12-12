# Merchant API and payment data

`src/index.js` exports default `SkyzaiPay` and named `SkyzaiPay`, `AureusPay`, `Payment` and `SkyzaiPayError`.

## Client options

`new SkyzaiPay(config)` requires `apiKey`. Optional `baseURL` selects the allowed origin and path prefix. `debug` enables success logging only when strictly true. Timers are integer milliseconds up to 2147483647 (`src/SkyzaiPay.js:61`).

| Option | Default | Minimum | Scope |
| --- | ---: | ---: | --- |
| `pollInterval` | 3000 | 1 | Delay between polls |
| `timeout` | 30000 | 1 | One HTTP request |
| `expiryGrace` | 120000 | 0 | Monitoring after invoice expiry |

## Methods

Each row resolves to a separate `Payment`. All paths are relative to the configured base. IDs must contain 1–200 ASCII letters, digits, underscores or hyphens.

| Bound method | Client method | Request |
| --- | --- | --- |
| `payments.create(data)` | `createPayment` | POST `createPayment` with amount, currency, network and metadata |
| `payments.get(id)` | `getPayment` | GET `getPayment?id=…` with encoded ID |
| `payments.cancel(id)` | `cancelPayment` | POST `cancelPayment` with `paymentId` |

See [invoice validation](features/invoices.md) and [error handling](features/merchant-access.md).

## Snapshot fields

`src/Payment.js:17` assigns fields from each accepted response. It replaces mapped fields even when a later response omits them. Arbitrary keys such as `fullData` are never copied.

| Fields | Mapping |
| --- | --- |
| `id`, `paymentId` | Both take wire `paymentId` or fallback `id` |
| `status`, `amount`, `currency` | Passed through. Preserve decimal text in order records. |
| `userId`, `userEmail`, `userName` | Nullable merchant fields. ID falls back to `uId` on cancel. |
| `qrCode`, `deepLink` | QR falls back to deep link |
| `metadata`, `destinations` | Default to empty objects |
| `txHash` | Defaults to null |
| `createdAt`, `expiresAt`, `confirmedAt`, `updatedAt` | Missing or null becomes null, otherwise converted with `new Date` |

## What to expect by operation

| Operation | Pinned fixture behavior |
| --- | --- |
| Create | Includes ID, amount, currency, checkout links, destinations and expiry. Identity and creation/update timestamps are null on the object. Supplied metadata is stored but initially reads as `{}`. |
| Get or refresh | Returns stored metadata, merchant fields and timestamps. A verified completion supplies `txHash` and `confirmedAt`. |
| Cancel | Preserves checkout fields, maps `uId` to `userId` and returns a new cancelled object. Existing references keep their state until updated. |

Keep network information with the order because merchant responses omit network, token ID and decimals. Treat identity fields and metadata as private when collecting diagnostics.

`getStatus()`, `getQRCode()` and `getDeepLink()` read local fields. `isExpired()` also consults the local clock. `refresh()` resolves to the same object. See [monitoring](features/monitoring.md) for `startListening()`, `stopListening()` and events.
