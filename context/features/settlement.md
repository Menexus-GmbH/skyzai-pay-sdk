# From QR scan to merchant confirmation

The [merchant contract](../../README.md) describes the buyer app. The [handler tests](handler-tests.md) simulate its calls and transfer evidence. This checkout contains no native signing code.

1. The merchant displays the returned QR value or deep link. The pinned fixture uses `skyzai://pay?id=<paymentId>`. It identifies an invoice. Keep the order amount, currency, network and payment ID separately.
2. The buyer app reads the invoice, submits the transfer with memo `Payment: <paymentId>` and reports it through `completeSkyzaiPayment` with buyer authentication. The merchant SDK only creates, reads and cancels.
3. The server checks transfer success, destination, token, amount, memo, consensus time and prior use. In `test/payment.e2e.test.js`, the successful completion case checks the transfer claim, merchant summary and SDK receipt fields. The invalid evidence cases cover underpayment, wrong token or memo, failed and missing transfers.
4. A merchant read can now return `completed` with `txHash` and `confirmedAt`. Reconcile fulfillment by order and payment ID across callbacks, restarts and fresh objects. See [event compatibility](monitoring.md).

## Which clock matters?

The 15-minute window includes creation and excludes exact expiry. Consensus time determines eligibility. The local polling deadline only governs how long the SDK keeps checking.

| Observation | Merchant action |
| --- | --- |
| Monitoring stopped with a pending snapshot | Read again by ID. Preserve the last status until the server responds. |
| An expired snapshot and later evidence of a timely transfer | Call `refresh()` explicitly. A verified transfer can still change expired to completed. Restarting the expired listener alone makes no request. |
| Consensus exactly at expiry or a cancelled elapsed invoice | The fixtures retain private review evidence without reporting merchant success. Escalate discrepancies through the approved support process. The SDK issues no automatic refund. |

Trace the delayed proof and exact-cutoff cases at the end of [payment.e2e.test.js](../../test/payment.e2e.test.js). The [server requirements](../../test/server-requirements.test.js) also cover a transfer after expiry.
