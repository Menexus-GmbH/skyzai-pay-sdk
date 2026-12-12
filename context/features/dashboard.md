# Local checkout example

The private React 19 and Vite 7 project in `examples/skyzai-pay-dash/` resolves `skyzai-pay` from the repository root via a local file dependency. Tailwind styles the UI and react-qr-code renders the payment link. Use the [dashboard commands](../setup-and-commands.md) for development and checks.

**The demo uses the default Skyzai service and mainnet USDC.** Keep it confined to a trusted session. The examples below describe source behavior only.

- `examples/skyzai-pay-dash/src/main.jsx` mounts App. `examples/skyzai-pay-dash/src/App.jsx` wraps the shop and checkout in settings and cart providers. Settings opens as a modal. The separate API-key, chain-selection and POS screen files are outside this route.
- `examples/skyzai-pay-dash/src/context/SettingsContext.jsx` holds credentials in React memory. `examples/skyzai-pay-dash/src/services/skyzaiService.js:3` constructs the client and static business display data. Saving settings does not prove the key works.
- `examples/skyzai-pay-dash/src/screens/CheckoutScreen.jsx:27` creates one order using the two-decimal cart total and generated order ID. The service ignores selected chains. Pending invoices show a QR and expiry. The confirmed callback opens success and the receipt is optional.
- Cancellation awaits cancel and refreshes the active object. Leaving checkout stops monitoring the current payment without cancelling it. A monitoring deadline shows the last server state. A new transaction clears the cart.

There is no dashboard test script. Lint and build check source and bundling. `test/payment.e2e.test.js:306` covers the SDK cancellation path. Browser interaction, device scanning and receipt display remain unverified by the Node suites.
