---
summary: Parent-facing student data endpoints in Web — student details/medical updates, academic reports, absences, timetable PDF, student photos, exam/assessment PDF downloads, QLearn link.
read-when: Changing or adding an endpoint under api/student, api/academic, api/attendance, api/timetable, api/studentphoto, api/file-download or api/qlearn.
covers: ["src/Web/Controllers/StudentController.cs", "src/Web/Controllers/AcademicController.cs", "src/Web/Controllers/AttendanceController.cs", "src/Web/Controllers/TimetableController.cs", "src/Web/Controllers/StudentPhotoController.cs", "src/Web/Controllers/FileDownloadController.cs", "src/Web/Controllers/QLearnController.cs", "src/Web/CommonControllerLogic/StudentCommonController.cs", "src/Web/CommonControllerLogic/AcademicCommonController.cs", "src/Web/CommonControllerLogic/AttendanceCommonController.cs", "src/Web/CommonControllerLogic/TimetableCommonController.cs", "src/Web/CommonControllerLogic/StudentPhotoCommonController.cs", "src/Web/CommonControllerLogic/FileDownloadCommonController.cs", "src/Web/CommonControllerLogic/QLearnCommonController.cs", "src/Web/Services/TimetableGenerator.cs", "src/Web/Services/ITimetableGenerator.cs", "src/Web/Services/StudentDataProtectionService.cs", "src/Web/Mapping/UpdatedStudent*.cs", "src/Web/Mapping/PeriodViewModelsToTimetableSummaryViewModel.cs", "src/Web/Mapping/OneSchoolToViewModel/**", "src/Web/Mapping/ToOneSchool/**"]
verified-at: b5be8ea1b
---

# Web — student data

Endpoints that let a parent (or a staff member in admin view, or a delegated viewer for reads) see and act on a child's school data. Data is read live from OneSchool through `IOneSchoolService` ([oneschool-integration](oneschool-integration.md)); writes are not applied directly but sent as Service Bus commands/events ([messaging-contracts](messaging-contracts.md)). Onboarding endpoints that happen to live on `StudentController` (`find`, `request-access*`) belong to [web-onboarding](web-onboarding.md).

## Key files

| File | Responsibility |
|---|---|
| [StudentController.cs](src/Web/Controllers/StudentController.cs) → [StudentCommonController.cs](src/Web/CommonControllerLogic/StudentCommonController.cs) | `api/student`: medical condition types, save student details, save medical conditions |
| [AttendanceController.cs](src/Web/Controllers/AttendanceController.cs) → [AttendanceCommonController.cs](src/Web/CommonControllerLogic/AttendanceCommonController.cs) | `api/attendance`: submit reason for a past absence, report one / multiple future absences |
| [AcademicController.cs](src/Web/Controllers/AcademicController.cs) → [AcademicCommonController.cs](src/Web/CommonControllerLogic/AcademicCommonController.cs) | `api/academic`: report card PDF (sync), report archive (async via bus) |
| [TimetableController.cs](src/Web/Controllers/TimetableController.cs) → [TimetableCommonController.cs](src/Web/CommonControllerLogic/TimetableCommonController.cs) | `api/timetable/{eqid}/{centreCode}`: class timetable PDF |
| [TimetableGenerator.cs](src/Web/Services/TimetableGenerator.cs) | PDFsharp renderer for the timetable; static `SetupPdfRendering()` called from `Startup` |
| [FileDownloadController.cs](src/Web/Controllers/FileDownloadController.cs) → [FileDownloadCommonController.cs](src/Web/CommonControllerLogic/FileDownloadCommonController.cs) | `api/file-download`: exam timetable and assessment planner PDFs from OneSchool |
| [StudentPhotoController.cs](src/Web/Controllers/StudentPhotoController.cs) → [StudentPhotoCommonController.cs](src/Web/CommonControllerLogic/StudentPhotoCommonController.cs) | `api/studentphoto`: fetch school photo, upload, promote temp→permanent, remove, serve |
| [QLearnCommonController.cs](src/Web/CommonControllerLogic/QLearnCommonController.cs) | `api/qlearn/link` (anonymous), returns values from `QLearnOptions` |
| [StudentDataProtectionService.cs](src/Web/Services/StudentDataProtectionService.cs) | Data Protection wrapper (purpose `"StudentInformation"`) used to make opaque student tokens |
| `src/Web/Mapping/UpdatedStudent*.cs` | `IMapper<,>` implementations: write models → `UpdateStudentDetails` / `UpdateStudentMedicalConditions` messages |

## Flow

Every endpoint follows the Web controller pattern ([web-host](web-host.md)): a thin `QParentsApiController` passes `Qid`/`UserIdentity` and result callbacks (`onSuccess`, `onHttpStatusCode`) to a generic `*CommonController`, which holds all logic.

Typical write (save student details, `StudentCommonController.SaveStudent`):
1. Create audit record (`IAuditService`) — before any validation.
2. Load `User` by QId; reject unless `user.IsAccountOwner` and the student is in `user.Students` (EQId compared case-insensitively).
3. Resolve PPAO id from OneSchool (`user.GetMergedParent(oneSchoolService)`), set it on the write model.
4. Stamp session (`IQParentsSession.SetStudentDetailsUpdatedTimestamp`) and the `Student` entity, then `userRepository.InsertOrReplaceAsync(user)`.
5. Map with Core `IMapper` to a Contracts message and `IBusCommandSender.SendAsync` — a worker applies it to OneSchool.

Typical read (report card, timetable, file download):
1. Audit record.
2. If `identity.IsAdminUser()` → resolve the student via `IAdminViewService.GetAdminViewAsync(adminPPAOId, centreCode, adminSchoolUserId, …)` and write `CreateAdminAuditRecord(AuditAction.GetAdminView, …)`.
3. Otherwise → `IUserService.GetUserForStudentAsync(qid, eqId, Feature.X)` (feature-gated) and take `PPAOId` from the user's student.
4. Call `IOneSchoolService` (`GetReportCardPdf`, `GetExamTimetablePdf`, …) and return `File(bytes, "application/pdf", name)`; 404 when OneSchool says the file doesn't exist.

## Invariants & gotchas

- **Writes are account-owner only.** Every mutating path checks `user.IsAccountOwner` (photos use `user.IsAccountOwnerForStudent(eqId)`); failures return 400, not 403. Delegated viewers can only read ([web-delegated-viewers](web-delegated-viewers.md)).
- **Authorization policies differ per endpoint** (`QParentsPolicies`, owned by [web-auth](web-auth.md)): reads that open in a new tab (`academic/report`, `timetable`, `file-download`) use `ParentWithTokenAllowedOrStaff` so the DownloadToken scheme works; `academic/reportArchive` is `TokenNotAllowed`; student writes and all of `attendance`/`studentphoto` are `Parent`.
- `file-download` actions are `[AllowAnonymous]` and check `User.Identity.IsAuthenticated` manually; real access is enforced in `VerifyAccess` (user's `PPAOIds`, a delegated student, or admin access via `AccessHelper.AdminAccessToStudent`). `PPAO == 0` in the query means "caller is a delegate" — the PPAO is looked up from the inviting parent.
- **Feature gating**: non-admin reads pass a `Feature` (from OneSchool `Enabled_Features`) to `GetUserForStudentAsync`. The admin-view path has no feature check, so `TimetableCommonController` and `AcademicCommonController` re-check `studentModel.HasFeature(...)` explicitly — keep this when adding admin-capable reads.
- **Absences**: `AttendanceCommonController` publishes **events** (`IBusEventPublisher`: `AbsenceReasonSubmiting`, `FutureAbsenceSubmiting`, `MultipleFutureAbsencesSubmiting`) whereas student/academic writes send **commands** (`IBusCommandSender`). EQIds are upper-cased before publishing. UTC `DateTime`s (sent by Android) are converted with `ToEasternAustraliaStandardTimeDateTime()`; start date must be ≥ today and ≤ end date. Absence reasons > 100 chars are truncated, and a reason can only be submitted once per `StudentAbsenceId` (tracked in `IStudentAbsenceReasonsRepository`).
- **Medical conditions**: `SaveMedicalConditions` validates the PPAO/EQId pair with `oneSchoolService.GetStudent` before sending — otherwise the downstream message handler fails. Condition types come from `OneSchoolConstants.MedicalConditionTypes`, not the database.
- **Photos**: two-stage storage via `IStudentPhotoService` (temp → promote). Every change publishes `StudentPhotoUpdated`; a worker updates `HasPhoto` later, so `GetPermanentPhoto` skips the `HasPhoto` check when a `cacheBuster` route segment is present. `promote/{eqid}` is `[Obsolete]` — use `promote-school/{eqid}`. Upload accepts either a base64 `image` form field or exactly one multipart file.
- **Legacy responses kept on purpose** (comments in code): `reportArchive` returns `200 "StudentNotFound"` instead of 404; `GetPermanentPhoto` returns `"false"` when the user isn't found. Don't "fix" without checking the SPA/mobile clients.
- **PDFsharp font resolver** can be assigned only once, before first use — `TimetableGenerator.SetupPdfRendering()` guards this and is called from [Startup.cs](src/Web/Startup.cs). Don't set `GlobalFontSettings.FontResolver` elsewhere.
- `IStudentDataProtectionService` tokens are opaque to clients; anything put in them must round-trip through JSON (`StudentController` serialises suggested-student details with Newtonsoft).

## Recipes

### How to add a student data endpoint
1. Add a method to the relevant `*CommonController` in `src/Web/CommonControllerLogic/` taking `Guid qid` / `UserIdentity` and `Func<...,TResult>` callbacks. New `*CommonController` classes are auto-registered by name suffix in [CommonControllerModule.cs](src/Web/AutofacModules/CommonControllerModule.cs).
2. Start with `auditService.CreateAuditRecord(AuditAction.X, eqId)` (add the `AuditAction` value in Domain — see [data-domain](data-domain.md)).
3. Authorise: account-owner check for writes; `GetUserForStudentAsync(qid, eqId, Feature.X)` plus admin-view branch for reads.
4. Add the thin action on the controller with the right `QParentsPolicies` policy and `ProducesResponseType` attributes (NSwag generates the client from them).

### How to send a new student update to OneSchool
1. Add the message to `src/Contracts/Messages/` ([messaging-contracts](messaging-contracts.md)).
2. Add an `IMapper<TWriteModel, TMessage>` in `src/Web/Mapping/` (pattern: [UpdatedStudentDetailsViewModelToUpdateStudentDetailsMessage.cs](src/Web/Mapping/UpdatedStudentDetailsViewModelToUpdateStudentDetailsMessage.cs)); it is picked up by `AsClosedTypesOf(IMapper<,>)` in [Mappers.cs](src/Web/AutofacModules/Mappers.cs).
3. In the common controller: map, set the parent QId, `bus.SendAsync(message)`.

### How to change the timetable PDF layout
Edit [TimetableGenerator.cs](src/Web/Services/TimetableGenerator.cs); layout is driven by the private constants at the top and page breaks are computed per day. Input is `StudentViewModel` + `TimetableSummaryViewModel` (OneSchool data mapped in `TimetableCommonController`).

## Related
- [web-host.md](web-host.md) — controller/common-controller pattern, DI, errors
- [web-auth.md](web-auth.md) — policies, DownloadToken scheme, admin view
- [web-onboarding.md](web-onboarding.md) — `api/student/find` and `request-access*`
- [web-delegated-viewers.md](web-delegated-viewers.md) — delegate access to students
- [oneschool-integration.md](oneschool-integration.md) — `IOneSchoolService`, photo service
- [messaging-contracts.md](messaging-contracts.md) — absence/student/photo messages and handlers
- [README.md](README.md) — §Local Development notes on `Enabled_Features`
