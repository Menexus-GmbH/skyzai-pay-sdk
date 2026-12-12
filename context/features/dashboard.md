# Local checkout example

The private React 19 and Vite 7 project in `examples/skyzai-pay-dash/` resolves `skyzai-pay` from the repository root via a local file dependency. Tailwind styles the UI and react-qr-code renders the payment link. Use the [dashboard commands](../setup-and-commands.md) for development and checks.

**The demo uses the default Skyzai service and mainnet USDC.** Keep it confined to a trusted session. The examples below describe source behavior only.

- `examples/skyzai-pay-dash/src/main.jsx` mounts App. `examples/skyzai-pay-dash/src/App.jsx` wraps the shop and checkout in settings and cart providers. Settings opens as a modal. The separate API-key, chain-selection and POS screen files are outside this route.
- `examples/skyzai-pay-dash/src/context/SettingsContext.jsx` holds credentials in React memory. `examples/skyzai-pay-dash/src/services/skyzaiService.js:3` constructs the client and static business display data. Saving settings does not prove the key works.
- `examples/skyzai-pay-dash/src/screens/CheckoutScreen.jsx:27` creates an invoice per submission using the two-decimal cart total and generated order ID. The service ignores selected chains. Pending invoices show a QR and expiry. The confirmed callback opens success and the receipt is optional.
- Cancellation awaits cancel and refreshes the active object. Leaving checkout stops monitoring the current payment without cancelling it. A monitoring deadline shows the last server state. A new transaction clears the cart.

## Receipt and teardown checks

- `components/Receipt.jsx` under the demo source uses the product total and falls back to top-level payment timestamps and transaction hash. Print and Download PDF both call `window.print()`.
- The wallet row is conditional. It reads `payment.fullData?.destinations?.walletAddress` or the first selected chain’s address. The SDK exposes `destinations` directly and the static chain has no address. Expect the row to be absent with the current inputs.
- The effect cleans up a payment already in state. Leaving during an outstanding create is a separate case. The async continuation can start listeners after unmount. Check that path with a delayed fixture before relying on cleanup.

There is no dashboard test script. Lint and build check source and bundling. `test/payment.e2e.test.js:306` covers the SDK cancellation path. Browser interaction, device scanning and receipt display remain unverified by the Node suites.
