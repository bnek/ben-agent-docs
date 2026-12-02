---
summary: How parents download invoices and pay school invoices through BPoint (pre-auth tokens, iframe payment, server-side verification), plus duplicate-submission guarding, pending-payment tracking and reconciliation.
read-when: Changing `api/invoice`, `api/processpayment*`, BPoint integration/config, PaymentInProgress/PaymentHash, pending-payment display, or payment receipt emails.
covers: ["src/Web/Controllers/InvoiceController.cs", "src/Web/Controllers/ProcessPaymentController.cs", "src/Web/Controllers/ProcessPaymentHandlerController.cs", "src/Web/CommonControllerLogic/InvoiceCommonController.cs", "src/Web/CommonControllerLogic/ProcessPaymentCommonController.cs", "src/Web/CommonControllerLogic/ProcessPaymentHandlerCommonController.cs", "src/Web/Services/BPoint/**", "src/Web/Services/FinancialReconciler.cs", "src/Web/Services/IFinancialReconciler.cs", "src/Web/Extensions/PayableFinanceRecordViewModelExtensions.cs", "src/Web/Config/BPointOptions.cs", "src/Core/Repositories/*Payment*.cs", "src/Domain/Entities/Payments/**", "src/Web/wwwroot/content/**"]
verified-at: b5be8ea1b
---

# Web — Invoices & payments

Parents pay outstanding school invoices (OneSchool finance records) by card through **BPoint** (CBA's payment gateway) in an iframe. The server only issues pre-auth tokens and verifies results; card details never touch QParents. Invoice PDFs come from OneSchool. Finance records themselves (due/paid lists) are loaded with the user model (see [web-student-data.md](web-student-data.md) and [oneschool-integration.md](oneschool-integration.md)); this doc covers what happens around paying them.

## Key files

| File | Responsibility |
|---|---|
| [ProcessPaymentController.cs](src/Web/Controllers/ProcessPaymentController.cs) | `api/processpayment` — `tokens`, `auditpayment`, `verifyresponse`. Policy `QParentsPolicies.Parent`. |
| [ProcessPaymentCommonController.cs](src/Web/CommonControllerLogic/ProcessPaymentCommonController.cs) | All payment logic: duplicate check, pre-auth, verification batch, PaymentInProgress insert, receipt email command. |
| [ProcessPaymentHandlerController.cs](src/Web/Controllers/ProcessPaymentHandlerController.cs) | `GET api/processpaymenthandler/paymentresponse` — **anonymous** BPoint redirect target; serves [iFramedPaymentResponse.html](src/Web/wwwroot/content/iFramedPaymentResponse.html). |
| [BPointService.cs](src/Web/Services/BPoint/BPointService.cs) | Form-encoded POSTs to BPoint auth/verify URLs; parses `key=value` line responses; injects merchant credentials. |
| [FinancialReconciler.cs](src/Web/Services/FinancialReconciler.cs) | On user load, drops pending payments OneSchool now shows as paid, attaches the rest to due records, clears payment hashes. |
| [InvoiceController.cs](src/Web/Controllers/InvoiceController.cs) / [InvoiceCommonController.cs](src/Web/CommonControllerLogic/InvoiceCommonController.cs) | `GET api/invoice` — invoice PDF from `IOneSchoolService.GetInvoice`; parent or admin-view staff. |
| [IPaymentHashRepository.cs](src/Core/Repositories/IPaymentHashRepository.cs) | Repo interface **and** the `HashablePayment` record with the custom `GetHashCode` used for duplicate detection. |
| [PaymentInProgress.cs](src/Domain/Entities/Payments/PaymentInProgress.cs), [PaymentHash.cs](src/Domain/Entities/Payments/PaymentHash.cs) | Entities; repos in `src/Core/Repositories/{PaymentInProgress,PaymentHash}Repository.cs`. |
| [BPointOptions.cs](src/Web/Config/BPointOptions.cs) | `BPoint` config section: `AuthPaymentUrl`, `PaymentUrl`, `VerifyPaymentUrl`, `BillerCode`, `Merchant{Number,Username,Password}`. |

## Flow

1. **Tokens** — SPA posts the parent's `PayableFinanceRecordViewModel` list to `POST api/processpayment/tokens`. Only `IsSelectedForPayment` records are processed.
   - For each, a `HashablePayment` (QId, CRN, invoice, student name, client-supplied auth token, amount, pending payments) is hashed; if a `PaymentHash` with that code exists for the QId (modified < 1 day ago) → **409 Conflict**.
   - Otherwise a `PaymentHash` row is inserted, then `BPointService.PreAuthenticatePayment` is called (`AmountInCents`, CRN1 = customer reference, CRN2 = invoice number, CRN3 = student name). Merchant number, biller code and `BPointPaymentUrl` are written back onto the view model with `PaymentAuthToken`.
   - Zero amount, transport failure, non-`"0"` response code or null token → **503**.
2. **Pay** — the SPA posts a form per invoice to BPoint `PaymentUrl` inside an iframe (`AuditPayment` is called first to write a `BPointPaymentSending` audit record).
3. **Redirect** — BPoint redirects the iframe to `api/processpaymenthandler/paymentresponse?out_*…`. The static HTML calls `window.parent["paymentCompleteHandler" + in_paymentForm_index](urlParams)`, handing BPoint's `out_*` fields to the SPA.
4. **Verify** — SPA posts the collected results (`BPointClientPaymentResponse` list) to `verifyresponse`. Server audits `BPointPaymentVerifying`, then for each response with `UnknownResponseStatus == false` and `out_amount != null`, calls `BPointService.VerifyPayment` in parallel (verify failures become `VerifyPaymentResponse.CreateForFailedVerification`).
5. **Classify** into `BPointVerifyBatchResultViewModel`:
   - Successful: verify call succeeded **and** the payment's own response code is `"0"`.
   - Failed: verify succeeded but payment code ≠ `"0"`; `RequiresCorrection` for `PT_V4`/`PT_V5`/`PT_V6`.
   - Unknown outcome: client flagged `UnknownResponseStatus`, or server-side verify failed.
   - Responses with no `out_amount` are unverifiable failures (returned alone only if nothing was verifiable).
6. **Record** — if any succeeded: insert `PaymentInProgress` rows (one per receipt) and send `SendPaymentReceiptEmail` over the Service Bus ([messaging-contracts.md](messaging-contracts.md)).
7. **Reconcile** — next time the user model is built (`UserCommonController` → `IFinancialReconciler.ReconcileForUser`), pending payments whose receipt number appears in a `FinanceRecordsPaid` entry are deleted; the rest are shown as `PendingPayments` on matching `FinanceRecordsDue`; **all** `PaymentHash` rows for the parent are deleted.

## Invariants & gotchas

- `WebConstants.SuccessfullPaymentResponseCode` (`"0"`) is the success code for both BPoint API responses and payment results; don't confuse the verify call's `ResponseCode` with `Request.ResponseCode` (the payment outcome).
- Duplicate guard depends on `HashablePayment.GetHashCode()` being deterministic over its fields — `System.HashCode` is per-process randomised, so hashes only match within the same app instance/process lifetime. Changing fields in the record changes what counts as a duplicate. The auth token is included deliberately so a retry after a decline is not a duplicate.
- The hash row is inserted *before* pre-auth; a 503 from BPoint still leaves the hash, so an identical immediate retry gets 409 until the parent re-logs in (reconciler clears hashes) or the 1-day window passes.
- `PaymentInProgress` is created with `user.Id` but read by QId in `FinancialReconciler` — this relies on `User.Id` equalling the QId (see [data-domain.md](data-domain.md)).
- Receipt/invoice matching in reconciliation is case-insensitive (`EqualsIgnoringCase`).
- `BPoint:PaymentUrl` is also added to the CSP `form-action` in `src/Web/Startup.cs`; changing the gateway URL without config there breaks the iframe post. Frame options are same-origin.
- `iFramedPaymentResponse.html` is copied to output by `Web.csproj` and served via `File("~/content/…")`; the `paymentCompleteHandler{index}` name is a contract with the SPA.
- `BPointService` creates a `new HttpClient()` per call (no factory, no retry); merchant username/password come from config — keep them in user secrets/Key Vault ([build-config.md](../guides/build-config.md)).
- Delegated viewers get 400 on invoice download; admin-view staff go through `AccessHelper.AdminAccessToStudent` and an admin audit record ([web-auth.md](web-auth.md)).
- `src/Web/wwwroot/content/img/email/**` holds static email images (including `bpoint.png`, `cba.png`); the receipt email itself is rendered by the `SendPaymentReceiptEmail` consumer, not in this area.

## Recipes

### How to send an extra field to BPoint pre-auth
1. Add the property to `PaymentAuthRequest` in `src/Web/Services/BPoint/` (it is form-encoded by `HttpClientExtensions.PostAsFormUrlEncodedAsync`; property names must match BPoint's field names).
2. Populate it in `ProcessPaymentCommonController.SetTokenForPayment`.

### How to change how a payment result is classified
Edit the `BPointVerifyBatchResultViewModel` construction in `ProcessPaymentCommonController.VerifyResponse` (correctable codes list, success/failed/unknown predicates). Keep `GetUnknownOutcomePayments` consistent so a payment never lands in two lists.

### How to add data to the receipt email
1. Extend `EmailModel`/`ReceiptModel` in `src/Contracts/Commands/SendPaymentReceiptEmail.cs` (owned by [messaging-contracts.md](messaging-contracts.md)).
2. Populate it where `SendPaymentReceiptEmail` is built in `VerifyResponse`, and update the consuming handler.

## Testing notes

Locally, use the BPoint test card from [README.md §Payments](README.md#payments).

## Related

- [web-host.md](web-host.md) — CommonController pattern, `Qid`, DI modules.
- [web-auth.md](web-auth.md) — `Parent` / `ParentWithTokenAllowedOrStaff` policies, admin view.
- [web-student-data.md](web-student-data.md) — user model containing finance records.
- [oneschool-integration.md](oneschool-integration.md) — `GetInvoice`, finance data source.
- [data-domain.md](data-domain.md) — DbContext, entity configuration for payment tables.
