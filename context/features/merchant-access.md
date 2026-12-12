# Merchant authentication and errors

The merchant supplies a key issued through the business-owner flow. `src/SkyzaiPay.js:33` rejects blank or non-printable-ASCII input and trims surrounding spaces. Construction does no network validation. The server checks current key and business eligibility on every request.

The constructor accepts the built-in HTTPS origin or HTTP loopback literals `127.0.0.1` and `[::1]`. The hostname `localhost` is excluded. A falsy `baseURL` selects the real default. Supply an explicit loopback URL in tests. Credentials in URLs and nonempty query strings or fragments are rejected. Redirects fail. `_request` sends Bearer authorization, clears the timeout in a finally block and logs only method, path without query and status on debug success.

## Diagnosis

Non-OK JSON responses produce `SkyzaiPayError` with numeric `status` and string `code`. The message comes from string `error`, then string `message`, then HTTP status text. Exact status/message pairs drive `REFUSAL_CODES` at `src/SkyzaiPay.js:7`. The client replaces exact occurrences of the trimmed key in the message. Treat other response text as potentially sensitive.

| HTTP | Codes | What to check |
| --- | --- | --- |
| 401 | `API_KEY_INVALID`, `API_KEY_EXPIRED`, `API_KEY_REISSUE_REQUIRED` | Merchant configuration and owner reissue |
| 403 | `API_KEY_REVOKED`, `BUSINESS_NOT_APPROVED`, `ACCOUNT_BLOCKED` | Rotation or revocation and current business eligibility |
| 404 | `BUSINESS_NOT_FOUND` | Merchant record |
| 403 | `TESTNET_NOT_ALLOWED` | Server environment |
| 400 | `AMOUNT_NOT_REPRESENTABLE` | Quote and token precision |
| 503 | `TOKEN_NOT_CONFIGURED` | USDT configuration for that network |
| Other or unmatched message | `HTTP_ERROR` | Inspect status and sanitized context. Includes missing invoices and cancellation refusals. |

The client parses JSON before checking HTTP status. Even a 401 with a non-JSON body produces a plain request failure without status, so [polling](monitoring.md) can retry it. A parsed 401 stops polling even if its code is `HTTP_ERROR`.

Validation, body serialization, fetch, timeout and JSON parsing failures use ordinary errors. Transport exceptions are discarded because attached fields can contain credentials. A changed server message can break a mapping. Add an exact fixture before extending the table.

Tests cover redaction and fallback at `test/sdk.test.js:49` and business or key changes across request paths at `test/payment.e2e.test.js:389`.
