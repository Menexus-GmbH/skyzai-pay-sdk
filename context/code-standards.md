# Coding patterns and contract changes

The root uses JavaScript ESM, explicit local file extensions, two-space indentation, single quotes and semicolons. Follow nearby source. The dashboard has separate ESLint rules in `examples/skyzai-pay-dash/eslint.config.js`. No root formatter is configured.

## Example change path for a new server field

1. Confirm the approved contract and which of create, get and cancel actually supply the field. Check the pin and expected behavior for older responses.
2. Add a regression in `test/sdk.test.js` for present and absent values, then cover the real response shape in `test/payment.e2e.test.js:125`. Use `node:test` with strict assertions. Restore replaced globals in `t.after` and stop polling objects there even if an assertion fails.
3. Normalize the field once in `Payment._update`. Define its missing-value behavior explicitly. Exercise a refresh that omits a previously present value to catch accidental retention. Keep terminal protection before field assignment and event emission after assignment.
4. For request changes, validate in `src/SkyzaiPay.js` and use the shared `_request` path. Send only approved fields. Keep raw refresh reads separate from methods that construct new objects.
5. Touch `src/index.js` only for intentional public exports. Preserve existing aliases, error types and event compatibility. Check dashboard consumers and document the change in the merchant guide and relevant context page.
6. Run the [applicable gates](setup-and-commands.md). Include evidence for the affected contract and note any unavailable server checks.

Keep configured token policy on the server. Avoid copying server logic into the demo or mocking away a failing contract. For asynchronous regressions, assert event count, object identity, final fields and timer cleanup as well as the returned status.
