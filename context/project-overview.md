# What this repository ships

A merchant creates a Hedera invoice, displays its QR code or deep link to the buyer, then reads the server's payment status. The merchant can cancel an eligible invoice. The buyer app handles signing and the server verifies settlement. This repository contains the JavaScript merchant client and a local point-of-sale example.

| Name | Meaning |
| --- | --- |
| `aureus-pay-sdk` | Checkout name. Package metadata already points to the Skyzai repository name. Remote rename status is unverified. |
| `skyzai-pay` | ES module package, version 3.0.0 in `package.json`. Registry status is unverified. |
| `SkyzaiPay` | Default and named client export. Deprecated `AureusPay` is the same constructor. Legacy login and backend routing are gone. Existing consumers must supply a merchant API key even when using the old name. |

Use a trusted merchant environment. Browser support requires Fetch, AbortController and resolution of the `events` dependency. Anyone who can inspect a browser session can see credentials used there. For a public checkout, keep the merchant key on a trusted backend. The local dashboard puts the key in browser memory and sends live requests.

The SDK has no wallet, key issuance endpoint of its own, buyer completion method, refund method or Connect credit flow. The example demonstrates USDC checkout. The wider SDK also accepts USD and configured USDT. See [release status](progress-tracker.md) before assuming server parity.
