# Payment monitoring

Register an `error` handler before calling `startListening()`. EventEmitter treats unhandled error events specially. Use a single success callback to avoid double fulfillment.

1. Construction populates fields silently. Starting on a terminal snapshot notifies immediately. Starting twice while active does nothing.
2. `src/Payment.js:50` polls immediately, then waits for each refresh to finish before scheduling another. Manual refresh shares the same request counter. Only the newest request in the current generation can apply data or surface a failure.
3. `stopListening()` clears the timer and invalidates outstanding results. It does not abort the HTTP request or remove registered callbacks. Clean up callbacks separately if reusing the object.
4. `src/Payment.js:17` ignores terminal-to-nonterminal updates. Terminal-to-terminal changes remain possible, including expired to completed after explicit refresh.

| Event | Payload and timing |
| --- | --- |
| `status_change` | New status string after field assignment, before terminal callbacks |
| `completed`, `confirmed` | Updated payment. Completed also emits confirmed for compatibility. A confirmed snapshot emits confirmed alone. |
| `expired`, `cancelled`, `failed` | Payment. Each stops polling. Failed is legacy SDK support. The pinned server projects unrecognized stored states including failed as nonterminal unknown. |
| `error` | Error. HTTP 400, 401, 403 and 404 stop polling. Other errors can retry while time remains. |
| `monitoring_stopped` | Last payment when the final poll leaves monitoring active, including a transient failure. No synthetic status change. |

A current manual `refresh()` rejects directly on failure. The polling loop catches its own refresh failures and emits `error`. A superseded refresh resolves to the same object even if its request failed. Awaiting it alone cannot prove new data arrived.

Terminal notifications suppress repeats of the same last notified status. Local `isExpired()` returns true for expired or a pending snapshot at or past its expiry. It never writes status. The deadline is expiry plus grace. The timer shortens its delay to reach the deadline. A poll starting at or after that deadline is final. An earlier request can finish past the deadline and still be followed by a final poll. Missing or invalid expiry leaves no finite deadline. Stop explicitly on teardown. See [late settlement](settlement.md) for reconciliation.

See `test/sdk.test.js:160` for event ordering and races, line 264 for final attempts and `test/server-requirements.test.js:238` for server-derived expiry.
