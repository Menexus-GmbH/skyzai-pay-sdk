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

`src/Payment.js:17` assigns fields from each accepted response. It does not merge arbitrary response keys.

| Fields | Mapping |
| --- | --- |
| `id`, `paymentId` | Both take wire `paymentId` or fallback `id` |
| `status`, `amount`, `currency` | Passed through. Preserve decimal text in order records. |
| `userId`, `userEmail`, `userName` | Nullable merchant fields. ID falls back to `uId` on cancel. |
| `qrCode`, `deepLink` | QR falls back to deep link |
| `metadata`, `destinations` | Default to empty objects |
| `txHash` | Defaults to null |
| `createdAt`, `expiresAt`, `confirmedAt`, `updatedAt` | Missing or null becomes null, otherwise converted with `new Date` |

Creation omits merchant identity, metadata and creation/update timestamps. Get or refresh to see stored metadata. Keep network information with the order because merchant responses omit network, token ID and decimals.

`getStatus()`, `getQRCode()` and `getDeepLink()` read local fields. `isExpired()` also consults the local clock. `refresh()` resolves to the same object. See [monitoring](features/monitoring.md) for `startListening()`, `stopListening()` and events.
