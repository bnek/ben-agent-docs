---
summary: Parent SPA announcements inbox, Form.io consent requests and invoice payments (BPoint) — services, flows and gotchas.
read-when: Changing the announcements page/modal, consent request list or form rendering/submission, or the payments page, invoice selection or card payment flow in the Angular parent app.
covers: ["src/clients/qparents-angular/src/app/features/announcements/**", "src/clients/qparents-angular/src/app/features/consent/**", "src/clients/qparents-angular/src/app/features/payments/**"]
verified-at: 058ffebe3
---

# Parent SPA — announcements, consent, payments

Three parent-facing feature folders under `src/clients/qparents-angular/src/app/features/`: **announcements** (current/archived inbox with read state), **consent** (school consent requests rendered with Form.io) and **payments** (due/paid invoices, card payment via BPoint). Each has one root-provided service holding state in `BehaviorSubject`s, standalone Ionic page components, and a `TodoProvider` that feeds the home to-do list. Routes, guards and the shell are in [parent-spa-shell.md](parent-spa-shell.md); the Kiota client (`QParentsApiService`), admin view and outages are in [parent-spa-api-session.md](parent-spa-api-session.md).

## Key files
| File | Responsibility |
|---|---|
| `announcements/announcements-page.component.ts` | Page; `#current`/`#archived` fragment segments; `?announcementId=` query param selects an announcement and switches to the segment that contains it |
| `announcements/services/announcements.service.ts` | Loads current + archived pages (`PAGE_SIZE` 10) for selected students; `readAnnouncement`, `archiveAnnouncement` (optimistic list updates); `unreadAnnouncementsForAllStudents$` nav badge |
| `announcements/announcement/announcement.modal.component.ts` | Detail modal; marks read on open or on close (`isMarkOnClose`), archive button, reply email |
| `consent/services/consent.service.ts` | Consent summary + pending count subjects; `loadConsents`, `getConsentRequest`, `submitRequest`; `consentRequestsForSelectedStudents$` |
| `consent/components/consent/consent.component.ts` | `consent-requests` page; `#pending`/`#history` segments; calls `loadConsents` on every `DataContext.user$` emission |
| `consent/components/view-request/view-request.component.ts` | `consent-requests/:eqId/:schoolId/:requestId`; renders and submits the Form.io form |
| `consent/services/{consentRequestResolver,studentResolver,userResolver}.ts` | Route resolvers feeding the `consentRequest`/`student`/`user` signal inputs of `ViewRequestComponent` |
| `consent/formio-overrides.less`, `consent/formio-styles-wrapper/` | Form.io/USWDS style overrides wrapper |
| `payments/payments-page.component.ts` | `payments` page; `#open` (Due) / `#history` (Paid) segments, date filter, invoice selection, opens payment modal |
| `payments/finance.service.ts` | Derives `FinanceRecordForStudent[]` from enrolments with the `Finance` feature; holds the mutable `toPay` map; invoice download link |
| `payments/process-payments.service.ts` | BPoint calls: auth tokens, web (hidden iframe) vs mobile (cordova HTTP plugin) card POST, verify, audit |
| `payments/process-payments-modal/process-payments/process-payments.component.ts` | Card form + orchestration; defines `PaymentResult`/`PaymentStatus` |
| `payments/invoice-filter.utils.ts`, `invoice-filter-modal/` | Date-range filter applied to due (`dueDate`) or paid (`transactionDate`) records |
| `*/…TodoProvider*.ts` | `AnnouncementsTodoProvider`, `ConsentTodoProvider`, `PaymentsTodoProvider` — registered as multi `TodoProviders` in `src/app/app.component.ts` |

## Flow

**Consent request (view/answer)**
1. Nav (`shell/navigation/nav-links/nav-links.component.ts`) and the list page call `ConsentService.loadConsents(user)`; it sends `"{oneSchoolId}.{schoolCode}"` keys for students whose `features` include `FEATURES.CONSENT_REQUESTS`.
2. Opening a request: `consentRequestResolver` calls `getConsentRequest` (throws `"Can't find request"` if empty).
3. `ViewRequestComponent` deserialises `formTemplate`/`formData` (Kiota `UntypedNode` → `deserializeUntypedNode`). Editable forms render via `<formio>` (Angular); read-only forms (not `Pending`, or admin view) render via `Formio.createForm` into `#formioContainer`.
4. Submit → `ConsentService.submitRequest` → `sendConsentResponse`, then locally decrements the pending count and patches the summary item's `state`/`responseDate` (no reload).

**Card payment**
1. `PaymentsPageComponent` selection writes `financeService.toPay[invoiceNumber] = amountOwing`; `submit`/`onPaySelectedForEnrolment` opens `ProcessPaymentsModalComponent`.
2. `ProcessPaymentsComponent.submit` builds `PayableFinanceRecordViewModel[]` from `toPay > 0` → `paymentAuthenticationToken` (failure ⇒ `PaymentCompletelyFailed`).
3. Each invoice is sent **sequentially** with its index: web posts a form in a hidden iframe to `bPointPaymentUrl`, BPoint redirects to `/api/processpaymenthandler/paymentresponse` which calls `window.parent.paymentCompleteHandler{index}`; a 60 s timer resolves `unknownResponseStatus`. Mobile uses `window.cordova.plugin.http` with redirects disabled and parses the 302 `Location` query string.
4. `verifyPaymentResponse` → status `Unknown` > `Success` > `Partial Success` > `Failure`; on Success/Partial/Unknown it calls `DataContext.refreshData(false)` and the page zeroes `toPay` for returned invoice numbers.
Server side of steps 2–4: [web-payments.md](web-payments.md).

## Invariants & gotchas
- **Admin view is read-only everywhere**: every API call passes `adminPpaoId` from `AdminViewService`; consent forms render read-only, announcement read/archive is skipped/disabled, invoice selection is ignored. Keep this when adding actions.
- **Delegated students can't pay or answer consent**: payment helpers filter `!isDelegatedStudent`; `consentRequestsForSelectedStudents$` drops `isDelegated` students.
- **"Pay All" and "Pay Selected" summary are hard-disabled** (`payAllVisible`/`summaryVisible` return `false`) because batching multiple invoices through BPoint triggers fraud errors — payment is per enrolment via `student-enrolment-invoices`. Don't re-enable without that issue being resolved.
- `FinanceService.toPay` is a plain mutable object, not a signal — changes don't trigger change detection; `resetToPay` re-clamps it on every `financeRecords$` emission.
- Amounts go to BPoint in cents via `convertDollarsToCents` (float-rounding fix) — don't replace with `* 100`.
- The BPoint response is snake_case and is mapped by hand to `BPointClientPaymentResponse`; Kiota deserialisers don't work on it.
- Finance data is not fetched by this area: it comes from enrolment `financeRecordsDue`/`financeRecordsPaid` loaded by `DataContext`. Records with `amountOwing === 0` in `financeRecordsDue` show under **Paid** (fully paid, pending).
- `ViewRequestComponent` sets `Formio.use(uswds)`, `Formio.license = true` and `window.FormioUtils` at module/constructor level; `FormioModule` is also provided globally in `src/main.ts`.
- The `backToSchoolBoost` form has a special read-only render hack (blank `backToSchoolBoostResponse`, then `setSubmission` again after 500 ms) for formio.js issue #2435.
- Editable submissions inject `parentName`, `studentName`, `parentPhoneNumber`, `parentEmailAddress` and `context: "preview"` into form data — Form.io templates may depend on these keys.
- `submission.data.consentState` must be a `ConsentResponseState` key; the service maps it with `ConsentResponseState[...]`.
- Announcements reload only on `selectedStudents$`, `pageNumber$` and `userIsDefined$`; both current and archived lists are loaded with the **current** page number — `setArchivedPageNumber` updates `archivedPageNumber$` but does not trigger a fetch.
- With exactly one selected student, announcement queries filter by that student's `oneSchoolId`; with several, no student filter is sent.
- `ConsentService.clear()` runs on `UserSessionEvents.userSignedOut$`; other services here keep state until reload.

## Recipes
### Add a field to the consent submission
1. Add it to the non-read-only branch of `formSubmission` in `view-request.component.ts`.
2. The Form.io template (authored server-side/Consent API — see [consent-notifications.md](consent-notifications.md)) must reference the same key.

### Add a new announcement action (e.g. unarchive)
1. Add the endpoint call to `QParentsApiService` (see [parent-spa-api-session.md](parent-spa-api-session.md) for codegen).
2. Add a method to `announcements.service.ts` that updates `announcementsSubject`/`archivedAnnouncementsSubject` and counts optimistically, as `archiveAnnouncement` does.
3. Wire a button in `announcement.modal.component.html`, disabled via `actionDisabled` (busy or admin view).

### Change payment status handling
Edit `getPaymentResult` in `process-payments.component.ts`, `onPaymentsCompleted` in `payments-page.component.ts`, and the result view `process-payments-modal/payment-result/`.

## Testing notes
No spec files exist in these three folders. General SPA test setup: [spa-build.md](../guides/spa-build.md). New to-do sources: recipe in [parent-spa-shell.md](parent-spa-shell.md).

## Related
- Server: [web-payments.md](web-payments.md), [consent-notifications.md](consent-notifications.md)
- Staff authoring of announcements: [webadmin-school-staff.md](webadmin-school-staff.md)
- Models (`consentRequest.ts`, `financeRecord.ts`, `paymentsFilter.ts`): [parent-spa-shell.md](parent-spa-shell.md)
