---
summary: How parents (account owners) invite, approve, update, block and remove delegated viewers, and how invitees accept invitation codes.
read-when: Changing anything under `api/viewer`, the delegated viewer/student status lifecycle, invitation tokens, or delegated-viewer emails.
covers: ["src/Web/Controllers/DelegateViewerController.cs", "src/Web/CommonControllerLogic/DelegateViewerCommonController.cs", "src/Web/Services/DelegatedViewerService.cs", "src/Web/Services/DelegatedViewerInvitationService.cs", "src/Web/Services/IDelegatedViewerService.cs", "src/Core/Services/DelegatedViewerService.cs", "src/Core/Services/IDelegatedViewerService.cs", "src/Core/Repositories/*DelegatedViewerInvitation*.cs", "src/Domain/Entities/DelegatedViewerInvitations/**", "src/Domain/Entities/Users/DelegatedViewer.cs", "src/Domain/Entities/Users/DelegatedStudent.cs", "src/Domain/Entities/Users/DelegateViewerStatus.cs", "src/Domain/Entities/Users/AttemptedDelegatedViewerInvitationCode.cs", "src/Web/Mapping/*Delegate*.cs"]
verified-at: b5be8ea1b
---

# Web — Delegated viewers

An account owner (AO, a parent with full access to a student) can grant another person read-only access to selected features of one student. The AO invites the viewer by email; the invitee accepts using an invitation token (code) and becomes a delegated viewer (DV) once the AO approves. This doc covers the `api/viewer` endpoints and the delegation data model. Registration of a *new* account with an invitation code, and the onboarding MediatR handlers, belong to [web-onboarding.md](web-onboarding.md).

## Key files
| File | Responsibility |
|---|---|
| [src/Web/Controllers/DelegateViewerController.cs](src/Web/Controllers/DelegateViewerController.cs) | `api/viewer` routes. `invite`, `update`, `resendinvite`, `changeStatus` delegate to the common controller; `invitation` (anonymous), `request-access` (Parent policy) and `find-invited-students` go through MediatR. |
| [src/Web/CommonControllerLogic/DelegateViewerCommonController.cs](src/Web/CommonControllerLogic/DelegateViewerCommonController.cs) | AO-side logic: create invitation, edit viewer, resend, status changes (approve/block/remove), audit records, Service Bus commands. |
| [src/Web/Services/DelegatedViewerInvitationService.cs](src/Web/Services/DelegatedViewerInvitationService.cs) | Invitee-side logic: validate a token for a user, accept it (`RequestAccessToDelegateStudent`), send the two "accepted" emails. Used by `RequestDelegateAccessCommand` and `CreateUserAccountCommand`. |
| [src/Core/Repositories/DelegatedViewerInvitationRepository.cs](src/Core/Repositories/DelegatedViewerInvitationRepository.cs) | EF Core access to `DelegatedViewerInvitation`, looked up by `Token`. |
| [src/Domain/Entities/DelegatedViewerInvitations/DelegatedViewerInvitation.cs](src/Domain/Entities/DelegatedViewerInvitations/DelegatedViewerInvitation.cs) | Pending invitation aggregate (email, name, EQId, ParentQId, Features, Token). |
| [src/Domain/Entities/Users/DelegatedViewer.cs](src/Domain/Entities/Users/DelegatedViewer.cs) | AO side: entry in the AO's `Student.DelegatedViewers`. `QId` is null until someone accepts. |
| [src/Domain/Entities/Users/DelegatedStudent.cs](src/Domain/Entities/Users/DelegatedStudent.cs) | Viewer side: entry in the viewer's `User.DelegatedStudents`, plus `DelegatedStudentStatus`. |
| [src/Domain/Entities/Users/DelegateViewerStatus.cs](src/Domain/Entities/Users/DelegateViewerStatus.cs) | `Invited`, `AwaitingApproval`, `Active`, `Blocked`, `Remove`. |
| [src/Core/Services/DelegatedViewerService.cs](src/Core/Services/DelegatedViewerService.cs) | `RemoveDelegatedStudent` from both sides. Used only by the Workers.Cli user-deleted handler. |

## Flow
State is stored in **three places**: the invitation row, the AO's `DelegatedViewer`, and the viewer's `DelegatedStudent`.

1. **Invite** — `POST api/viewer/invite`: validates email, writes an audit record, maps the write model to a `DelegatedViewerInvitation` with a new `Token` and `ParentQId`, adds a matching `DelegatedViewer` (status `Invited`) to the AO's student, saves both, then sends `InviteDelegateViewer` on the bus. A worker handles that command and sends the email.
2. **Look up code** — `GET api/viewer/invitation` (anonymous) → `GetDelegateViewerInvitationQuery`.
3. **Accept** — `POST api/viewer/request-access` → `RequestDelegateAccessCommand` → `DelegatedViewerInvitationService`:
   - `GetDelegatedViewerInvitation` throws `AcceptingOwnInvitationException` if the user is the AO, and `AlreadyAddedDelegateViewerException` if the user already has the student (delegated or full). The controller returns 400 for both, and 404 for `NotFoundException`.
   - `RequestAccessToDelegateStudent` checks that the student exists in OneSchool (`GetAccountSummary`), then calls `User.AcceptDelegateViewInvitation`. This sets the viewer's `QId`, sets the status to `AwaitingApproval`, and adds a `DelegatedStudent` with `Pending_AO_Approval`. It then **deletes the invitation row** and sends `SendParentDelegatedViewerAcceptsInvitationNotificationEmail` and `SendDelegatedViewerInvitationAcceptanceNotificationEmail` with a shared CorrelationId.
4. **Approve / unblock** — `POST api/viewer/changeStatus` with `Active`:
   - From `AwaitingApproval`, the DelegatedStudent status changes to `Approved_By_AO`.
   - From `Blocked`, a new `DelegatedStudent` is re-added.
   - The AO's merged OneSchool parent must contain the student; otherwise the call throws `ApplicationException`.
   - Both users are saved, and `SendDelegatedViewerApprovalNotificationEmail` is sent.
5. **Block / remove** — `changeStatus` with `Blocked` or `Remove`: removes the viewer's `DelegatedStudent`, deletes the invitation by token, and sends `RevokeDelegatedViewer` (`DelegateAwaitingApproval` flag set). `Remove` drops the `DelegatedViewer` from the student.
6. **Update** — `POST api/viewer/update` edits name/email/features on the `DelegatedViewer`. It also updates the viewer's `DelegatedStudent.Features` when `QId` is set, and the invitation row while the status is `Invited`. Blocked viewers return 400.
7. **Resend** — `POST api/viewer/resendinvite` sends `InviteDelegateViewer` again for an existing token. It returns 400 if the invitation row is gone (accepted or revoked).

## Invariants & gotchas
- **Keep both sides in sync.** Any change to a delegation must update the AO user and the viewer user. Persist each with `IUserRepository.InsertOrReplaceAsync`. `DelegatedViewer`/`DelegatedStudent` are part of the `User` aggregate, not separate tables. See [data-domain.md](data-domain.md).
- `Token` is the identity of a delegation across all three records. Lookups use `Token`, not email or QId.
- `DelegatedViewerInvitationRepository.InsertOrReplaceAsync` deletes any row with that token, then inserts a new one. `GetByTokenAsync` throws `NotFoundException`; `GetByTokenOrDefaultAsync` returns null.
- The `changeStatus` `Status` value is parsed with `GetValueFromDescription<DelegateViewerStatus>()`, so clients send `"Awaiting Approval"` (the `[Description]`), not the enum name.
- In `RevokeDelegateViewerAsync`, the AO-side status changes to `Blocked` only when the viewer is currently `Active`. An `Invited` or `AwaitingApproval` viewer that is blocked keeps its old status.
- The `DelegatedStudent.Features` setter always removes "Student Details" (CR022), and `DelegatedStudent.HasAccessiblePhoto` requires `Approved_By_AO`. `CopyFeature` duplicates `Contracts` feature names on purpose. See the comment in the file.
- `InviteViewer` uses `user.Students.First(...)`, so an unknown `StudentId` throws instead of returning 400. Only "no students at all" is handled.
- **Two `DelegatedViewerService` classes:** `Web.Services` and `Core.Services` contain nearly identical code. The Web copy has no consumers; it is only registered through assembly scanning. Change the Core one, which Workers.Cli uses when a user is deleted.
- `AttemptedDelegatedViewerInvitation` (in `AttemptedDelegatedViewerInvitationCode.cs`) is not referenced anywhere else in the code.
- Every AO action writes an audit record first (`AuditAction.InviteDelegateViewer`, `UpdateDelegateViewer`, `ResendDelegateViewerInvite`, `UpdateDelegateViewerStatus`). See [messaging-contracts.md](messaging-contracts.md) for auditing.

## Recipes
### How to add a field to a delegated viewer
1. Add the property to `DelegatedViewerInvitation` and/or `DelegatedViewer` (and `DelegatedStudent` if the viewer needs it). `DelegatedViewer`/`DelegatedStudent` live in `User` JSON columns (no schema change); a new `DelegatedViewerInvitation` column needs a DbUp script — there are no EF migrations. See [data-domain.md](data-domain.md).
2. Add it to `NewDelegateViewerWriteModel` / `DelegateViewerViewModel` in `src/Web/ViewModels`, and update the `IMapper<,>` classes in `src/Web/Mapping/` (`NewDelegateViewerWriteModelToDelegateViewerInvitationMapper`, `DelegatedViewerInvitationToDelgatedViewerMapper`, `DelegatedViewerToDelgateViewerViewModelMapper`).
3. Copy the field in `UpdateViewer` and `UpdateDelegatedViewerInvite` in `DelegateViewerCommonController`, and in `User.AcceptDelegateViewInvitation` if the viewer side needs it.

### How to add a status transition
1. Add the enum value to `DelegateViewerStatus` (add a `[Description]` if the wire name differs).
2. Handle it in `DelegateViewerCommonController.UpdateStatus`. Update the AO's `DelegatedViewer`, the viewer's `DelegatedStudent`, and the invitation row together.
3. If an email is needed, send a `Contracts.Commands` email command via `IBusCommandSender`. See [messaging-contracts.md](messaging-contracts.md).

## Testing notes
Scenarios are in `src/Tests.Web/Controllers/DelegateViewerScenarios/` (one folder per endpoint). Each scenario extends `IntegrationTestBase`, builds the AO with `AccountOwnerBuilder().WithStudent(...)`, and seeds invitations with `Resolve<IDelegatedViewerInvitationRepository>()`. Bus commands are checked by replacing the sender with a mock: `OverrideRegistrationOf(Substitute.For<IBusCommandSender>())`, then `Received().SendAsync(Arg.Is<InviteDelegateViewer>(...))`. Response snapshots use Verify with `ScrubMember(o => o.Token)`, because the token is a new GUID on every run.

## Related
- [web-onboarding.md](web-onboarding.md) — `RequestDelegateAccessCommand`, `GetDelegateViewerInvitationQuery`, `FindInvitedDelegatedStudentsQuery`, and sign-up with an invitation code.
- [web-host.md](web-host.md) — common-controller pattern and DI scanning.
- [web-auth.md](web-auth.md) — `ParentWithTokenAllowedOrStaff` / `Parent` policies.
- [messaging-contracts.md](messaging-contracts.md) — `InviteDelegateViewer`, `RevokeDelegatedViewer`, and the email commands.
- [oneschool-integration.md](oneschool-integration.md) — `IOneSchoolService` (account summary, merged parent).
