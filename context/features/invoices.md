# Creating, reading and cancelling invoices

`src/SkyzaiPay.js:110` builds the four-field create request. Save the returned ID with the merchant order, display the QR or deep link and use get or [monitoring](monitoring.md) for the outcome.

| Input | Client check | Pinned server behavior |
| --- | --- | --- |
| `amount` | String or number converted to text, at most 100 characters. Positive finite decimal with an integer part. No sign, whitespace, exponent, redundant leading zero or empty fraction in the resulting text. | Verifies exact smallest units before writing. Trailing zeroes can be representable. Unsafe values and unsupported configured precision outside 0–18 are refused. |
| `currency` | USDC, USD or USDT | USD settles in USDC. USDT needs explicit token configuration. |
| `network` | mainnet by default or testnet | Production and unidentified projects refuse testnet. |
| `metadata` | Defaults to an empty object. Rejects null and arrays. | Stored with the invoice and visible on subsequent get. |

For a six-decimal token, `1.250000` represents 1,250,000 units. The client also accepts the syntax of `1.0000001`, but the pinned handler refuses that value with `AMOUNT_NOT_REPRESENTABLE` before writing. USD can remain the displayed currency even when the server resolves the USDC token.

Prefer decimal strings to avoid numeric rounding. A timeout leaves creation outcome uncertain. Do not silently resubmit or switch networks. See [snapshot mapping](../data-model.md) for partial create data.

## Cancellation

The server accepts cancellation only for stored pending invoices. A get can derive expired from elapsed time while storage still says pending. Cancellation may then succeed. Persisted expired, unknown, cancelled and success states are refused. Cancel returns another object. Refresh the original to update its listeners. Cancellation does not reverse transfers.

For a buyer report after expiry or cancellation, follow [settlement and reconciliation](settlement.md).

See `test/payment.e2e.test.js:105` for raw amount rejection, line 125 for round trips, line 167 for stored states, line 348 for missing USDT and line 464 for delayed completion.
