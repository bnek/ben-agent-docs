---
summary: Parent SPA (Angular/Ionic) student-data pages — student details, attendance/absences, reports, timetables, upcoming events, downloads, behaviour.
read-when: Changing any parent-facing page that shows or edits per-student school data, or the absence reporting/explaining flow.
covers: ["src/clients/qparents-angular/src/app/features/students/**", "src/clients/qparents-angular/src/app/features/absences/**", "src/clients/qparents-angular/src/app/features/reports/**", "src/clients/qparents-angular/src/app/features/timetables/**", "src/clients/qparents-angular/src/app/features/upcoming/**", "src/clients/qparents-angular/src/app/features/downloads/**", "src/clients/qparents-angular/src/app/features/behaviour/**"]
verified-at: 058ffebe3
---

# Parent SPA — student information

Read-mostly pages that render the per-student, per-enrolment data the parent's `User` payload already carries, plus a few write actions (report/explain absence, edit address/DOB, student photo, email archived report). Routes, guards, shell and shared UI belong to [parent-spa-shell.md](parent-spa-shell.md); the API client, `DataContext`, `StudentsService`/`EnrolmentsService` and outages to [parent-spa-api-session.md](parent-spa-api-session.md). Server side: [web-student-data.md](web-student-data.md).

All paths below are relative to `src/clients/qparents-angular/src/app/`.

## Key files

| File | Responsibility |
|---|---|
| [features/students/students-page/students-page.component.ts](src/clients/qparents-angular/src/app/features/students/students-page/students-page.component.ts) | `/students` page; renders `StudentInformationComponent` per selected student |
| [features/students/students-page/student-information/student-information.component.ts](src/clients/qparents-angular/src/app/features/students/students-page/student-information/student-information.component.ts) | Details card: DOB/address edit modals, photo modal, medical conditions, delegate invite |
| [features/absences/services/attendance.service.ts](src/clients/qparents-angular/src/app/features/absences/services/attendance.service.ts) | Flattens enrolment `absenceRecords`; pending-absence streams; `explainAbsence` |
| [features/absences/services/attendance-todo-provider.service.ts](src/clients/qparents-angular/src/app/features/absences/services/attendance-todo-provider.service.ts) | Turns pending absences into home to-dos (`AbsenceTodoItemComponent`) |
| [features/absences/components/add-absence/add-absence/add-absence.component.ts](src/clients/qparents-angular/src/app/features/absences/components/add-absence/add-absence/add-absence.component.ts) | Report-future-absence form (enrolments → date/time → reason) |
| [features/absences/components/view-attendance/view-attendance.component.ts](src/clients/qparents-angular/src/app/features/absences/components/view-attendance/view-attendance.component.ts) | `/attendance` page; summary/chart/widget/historical subcomponents (`@swimlane/ngx-charts`) |
| [features/reports/academic-result.service.ts](src/clients/qparents-angular/src/app/features/reports/academic-result.service.ts) | Current results + archive (school → years) shapes for `/reports` |
| [features/timetables/timetables.service.ts](src/clients/qparents-angular/src/app/features/timetables/timetables.service.ts) | Groups enrolment timetable periods into Mon–Fri |
| [features/upcoming/upcoming.service.ts](src/clients/qparents-angular/src/app/features/upcoming/upcoming.service.ts) | Upcoming events: dedupe across siblings, filters, add-to-calendar |
| [features/downloads/enrolment-download-list/enrolment-download-list.component.ts](src/clients/qparents-angular/src/app/features/downloads/enrolment-download-list/enrolment-download-list.component.ts) | Exam timetable / assessment planner download → PDF preview |
| [features/behaviour/behaviour.service.ts](src/clients/qparents-angular/src/app/features/behaviour/behaviour.service.ts) | Flattens enrolment `behaviours`, newest first |

## Flow

**Data source.** Except downloads, photos and the archive email, no page fetches its own data. Each feature service maps over `EnrolmentsService.studentEnrolments$` / `selectedStudentEnrolments$` or `StudentsService.selectedStudents$` (driven by `DataContext.user$` and the shared `StudentSelectorComponent`). It reads enrolment fields `absenceRecords`, `timetable.days`, `behaviours`, `upcomingEvents`, `academicResults`, and student `academicYearArchives`.

**Report a future absence** (`AddAbsenceComponent`, opened via `<app-add-absence-modal>` from `/attendance` and home):
1. Students offered = those with an enrolment where `attendanceAvailable()`; if exactly one student is selected, their eligible enrolments are preselected.
2. `onSubmit` builds one `ReportMultipleAbsencesWriteModel` (`timeFrom`/`timeTo` = `""` when `allDay`) and calls `QParentsApiService.reportMultipleAbsences([model])`. The server forwards it to OneSchool over Service Bus ([messaging-contracts.md](messaging-contracts.md)).

**Explain an absence** (`ExplainAbsenceComponent`, used by `historic-absence` and `absence-todo-item`):
1. `AttendanceService.explainAbsence` → `submitAbsenceReason({ eQId, studentAbsenceId, absenceDate, reason })`.
2. On success it **mutates the cached user** (`reasonAwaitingApproval = true`, `reason`) and calls `DataContext.updateUser(user)`. There is no refetch, so the to-do disappears straight away.

## Invariants & gotchas

- **"Pending" absence = `requiresReason && !reasonAwaitingApproval`.** The mapper blanks `reason` for these and sorts them first. If you change this rule, update both `filterPendingAbsences` and the mapper.
- **Feature gating uses string feature names** from the enrolment's `features` list, at three levels:
  - Routes: `getUserHasRequiredFeatureGuard(Feature.X)` only on `upcoming` and `timetables` ([config.routes.ts](src/clients/qparents-angular/src/app/config.routes.ts)).
  - Templates: `<app-selected-student-has-feature [features]="['Attendance']">`. Names in use: `'Student Details'`, `'Attendance'`, `'Academic Reports'`, `'Timetable'`, `'Upcoming Events'`, `'Behaviour'`, `'Exam Timetable'`, `'Assessment Planner'`.
  - Services: hard-coded filters such as `features.includes("Attendance")` and `"Upcoming Events"`.
  A typo hides the feature without any error.
- **Outage guard modules differ per route.** `behaviour` uses `moduleHasOutageGuard("Student", "Behaviour")`, with no `"System"`. `downloads` uses only `"System"`. Keep these deliberate when you add routes.
- `AttendanceTodoProvider` is registered as a `TodoProviders` multi-provider in [app.component.ts](src/clients/qparents-angular/src/app/app.component.ts), not in this feature. It skips **delegated** students (delegates can't explain absences). Student-info edit actions (DOB, address, photo) also no-op for `student.isDelegated`.
- `isAdminView` (`AdminViewService`) is read in add-absence, student-information and downloads to suppress write actions when staff impersonate a parent. Check it on any new write action.
- Upcoming events shared by siblings are merged by `getEventId` (`school||name||type||start||end`). Events missing any of those fields get a `null` id, so they are never deduped and can't be added to a calendar. Mobile uses the native calendar; web downloads an `.ics` file (`calendar.service.ts`). The service imports `parseBoundaryDate` from `features/payments/invoice-filter.utils`, which is a cross-feature dependency.
- Reports: the `current`/`history` tabs are synced to the URL fragment (`/reports#history`). Archive reports are **emailed**, not downloaded (`DataContext.emailAcademicReportArchive`).
- Student DOB/address save (`saveStudent`) sends DOB normalised to UTC midnight (`getUtcDate`). Keep that, or dates shift by timezone.
- Downloads: the PDF preview URI must be released via `FilePreviewService.cleanupDownload` on close.

## Recipes

### How to show a new per-enrolment data set on a student page
1. Confirm the field exists on the generated model under `shared/services/client/models` (regenerate per [parent-spa-api-session.md](parent-spa-api-session.md); don't hand-edit).
2. Add a `providedIn: "root"` service in the feature that maps `EnrolmentsService.selectedStudentEnrolments$`, attaching `eqId`/`schoolId` like `BehaviourService`.
3. Wrap the page content in `<app-selected-student-has-feature [features]="['<Feature name>']">`. Add the route in `config.routes.ts` with `moduleHasOutageGuard(...)`, plus `getUserHasRequiredFeatureGuard` if the whole page depends on the feature.

### How to add a new absence-flow field
1. Add the input to the relevant step component under `features/absences/components/add-absence/`. Step components are `ControlValueAccessor` + validator providers (`NG_VALUE_ACCESSOR`/`NG_VALIDATORS`), bound with `ngModel` inside the parent `NgForm`, so validation flows into `form().valid`.
2. Map it onto `ReportMultipleAbsencesWriteModel` in `AddAbsenceComponent.onSubmit`. Server and contract changes: [web-student-data.md](web-student-data.md) and [messaging-contracts.md](messaging-contracts.md).

## Testing notes

None of these features has a `*.spec.ts`. For general SPA test setup, see [spa-build.md](../guides/spa-build.md).

## Related

- [parent-spa-shell.md](parent-spa-shell.md) — routes, guards, home to-do list host
- [parent-spa-api-session.md](parent-spa-api-session.md) — `QParentsApiService`, `DataContext`, outages, admin view
- [parent-spa-profile-delegates.md](parent-spa-profile-delegates.md) — delegate invite used on the student card
- [web-student-data.md](web-student-data.md), [messaging-contracts.md](messaging-contracts.md)
