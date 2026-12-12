# Progress and open checks

Reviewed the guide at `5e5c40f` on 2026-12-12. Its changes from `eeb41ab` cover documentation only. See the [file review](REVIEW-2026-12-12.md) for checks and gaps.

| Date | Recorded work | Evidence |
| --- | --- | --- |
| 2026-10-26 | Typed merchant refusals and contract alignment | `docs/changes/sdk-server-align-1026.md` |
| 2026-10-27 | Precision fix for invoices that older servers could accept despite unsafe or unpayable token units | `docs/changes/paysdk-fix-align-1027.md` |
| 2026-10-29 | Server source pin, dependency checks, identity receipts and failure proofs | `docs/changes/TEST-BATCH0-PAY-1029.md` and `test/server-pin.json` |
| 2026-12-12 | Clone onboarding guide added after source review | `context/README.md` |

## Release and maintenance questions

- The older scratch-patch handoff in `RELEASE.md` predates the reviewed precision-v3 pin. The harness selects the reviewed baseline from [server-pin.json](../test/server-pin.json). Integration at the release target and actual deployment are **unverified**. Older server behavior remains a release risk.
- The manifest still says 3.0.0. The proposed 3.1.0 and historical publication commands are not evidence of approval, registry availability or publication. The publication example in `RELEASE.md` still targets 3.0.0. Confirm the intended version with the owner before packaging a release.
- Error mapping depends on exact server text. Unknown wording becomes `HTTP_ERROR`. Check mappings after any server change.
- Without a finite expiry, monitoring can continue indefinitely. Ensure consumers stop listeners on teardown. Browser and device handoff, real provider transfers and native recovery remain **unverified**.
- No current production bug inventory is established by this clone. Historical suite totals refer to their original revisions. Record fresh gate results for any release candidate.
