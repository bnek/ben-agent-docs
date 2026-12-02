---
summary: How parents register, verify identity (GreenId DVS), get linked to OneSchool/students, accept T&Cs, and update their profile in the Web host.
read-when: Changing registration/account creation, onboarding MFA, ID verification, student access requests, T&C acceptance, or parent profile/contact updates.
covers: ["src/Web/Controllers/RegistrationController.cs", "src/Web/Controllers/IdentityVerificationController.cs", "src/Web/Controllers/UserController.cs", "src/Web/Controllers/TermsAndConditionsController.cs", "src/Web/Controllers/SchoolsController.cs", "src/Web/CommonControllerLogic/RegistrationCommonController.cs", "src/Web/CommonControllerLogic/UserCommonController.cs", "src/Web/CommonControllerLogic/TermsAndConditionsCommonController.cs", "src/Web/Commands/Onboarding/**", "src/Web/Queries/**", "src/Web/Services/UserService.cs", "src/Web/Services/UserViewModelEnricher.cs", "src/Web/Services/TermsAndConditionsService.cs", "src/Web/Services/ITermsAndConditionsService.cs", "src/Web/Services/DocumentVerificationService.cs", "src/Web/Services/IDocumentVerificationService.cs", "src/Web/Services/RequestStudentAccessService.cs", "src/Web/Validators/RegisterRequestValidator.cs", "src/Web/Validators/CreateAccountRequestValidator.cs", "src/Web/Validators/ActivateUserRequestValidator.cs", "src/Web/Validators/IValidator.cs", "src/Web/Mapping/UserToUserViewModelMapper.cs", "src/Web/Mapping/UpdatedDetailsViewModelToUpdateParentDetails.cs", "src/Web/Mapping/SchoolToSchoolViewModelMapper.cs", "src/Web/Views/TermsAndConditions.cshtml", "src/Web/Views/TermsAndConditionsForMobile.cshtml", "src/Web/Views/PendingTermsAndConditions.cshtml"]
verified-at: b5be8ea1b
---

# Web onboarding

Everything a parent does between "I have no account" and "I can see my children": account creation, pre-registration MFA, identity document verification (GreenId DVS), linking to OneSchool parent records (PPAO IDs), requesting access to students, T&C acceptance, and later profile/contact changes. Login/session/MFA-at-login live in [web-auth.md](web-auth.md); host wiring and the controller → `*CommonController` pattern in [web-host.md](web-host.md).

## Key files
| File | Responsibility |
|---|---|
| [UserController.cs](src/Web/Controllers/UserController.cs) | `POST api/user/create` (anonymous, **current** sign-up path → `CreateUserAccountCommand`), profile get/save, email/mobile/password settings, `associate-with-oneschool`. |
| [RegistrationController.cs](src/Web/Controllers/RegistrationController.cs) | `api/registration` (anonymous): **legacy invitation-code** flow + onboarding MFA endpoints (MediatR). |
| [RegistrationCommonController.cs](src/Web/CommonControllerLogic/RegistrationCommonController.cs) | Invitation-code validation, `Registration` record (keyed by `SessionId`), DVS token/result, `AcceptAccountOwnerInvitationCode` bus command, additional-PPAO association. |
| [Commands/Onboarding/](src/Web/Commands/Onboarding/) | MediatR commands + handlers (one file = record + handler), e.g. [CreateUserAccountCommand.cs](src/Web/Commands/Onboarding/CreateUserAccountCommand.cs). |
| [Queries/Onboarding/](src/Web/Queries/Onboarding/) | MediatR queries: schools, T&Cs, DVS config, `FindStudentsQuery`, delegate invitation lookups. |
| [IdentityVerificationController.cs](src/Web/Controllers/IdentityVerificationController.cs) | `api/id-verification`: DVS config, refresh status, skip. |
| [DocumentVerificationService.cs](src/Web/Services/DocumentVerificationService.cs) | GreenId V5 SOAP: register verification + one-time web token; fetch result and map document names to `IIdentityDocumentType`. |
| [RequestStudentAccessService.cs](src/Web/Services/RequestStudentAccessService.cs) | OneSchool side of student access: `RegisterPPAO` / `CreateAccount` / `AddStudentRelation`, low-doc email. |
| [TermsAndConditionsService.cs](src/Web/Services/TermsAndConditionsService.cs) + [TermsAndConditionsController.cs](src/Web/Controllers/TermsAndConditionsController.cs) | Which T&Cs apply per account type / upgrade / pending; HTML views for web and mobile. |
| [UserCommonController.cs](src/Web/CommonControllerLogic/UserCommonController.cs) | `GetUser` (builds `UserViewModel`, pending T&Cs), `SaveUser`, email/mobile/password changes. |
| [UserService.cs](src/Web/Services/UserService.cs) | `GetUserForStudentAsync` — the per-student authorisation check (resolves delegated viewer → owning parent, checks feature). Used across student-data endpoints. |
| [Validators/](src/Web/Validators/) | Hand-rolled `IValidator<T>.IsValid` (not FluentValidation), auto-registered by namespace in `AutofacModules/ValidatorsModule.cs`. |

## Flow

**New account (current path)**
1. Optional MFA: `POST api/registration/startMfaSession` → `StartRegistrationMfaSessionCommand` registers a fresh random MFA user id, sends SMS, returns an encoded `MfaSessionKey` (data protection purpose `"MfaRegistrationSession"`). `verifyMfaSession` / `resendMfaToken` (and `startEmailMfaSession` for email) continue the session.
2. `POST api/user/create` → `CreateUserAccountHandler`: validate → if mobile given, decode session key and require the mobile is paired in MFA → if `InvitationCode` given, validate with OneSchool **and** require first/last name to match → `IRegistrationService.RegisterUser` (identity provider) → audit `CreateAccount` → new `User` with accepted T&C keys → if a `DelegatedViewerInvitationCode` is present, link via `IDelegatedViewerInvitationService` (see [web-delegated-viewers.md](web-delegated-viewers.md)), else save.
3. Parent logs in ([web-auth.md](web-auth.md)), then verifies ID: `GET api/id-verification/config` → GreenId widget → `refresh-status`. Or `skip` → `SkipIdVerificationCommand` calls `User.SkipIdVerification()` and saves via `dbContext`.
4. Student access: `FindStudentsQuery` returns suggested students with a `SuggestedStudentTokenDto` (handed to the client as a data-protected token that the controller unprotects); `StudentController` (`api/student/request-access[-by-token]`, owned by [web-student-data.md](web-student-data.md)) sends `RequestStudentAccessWithPpaoIdCommand` (school-invited parent), `RequestStudentAccessWithOneSchoolParentIdCommand` (file `RequestStudentAccessWithParentIdCommand.cs`) or `RequestStudentAccessManuallyCommand` (by EQ ID).
5. `AssociateWithOneSchoolAccountCommand` (`POST api/user/associate-with-oneschool`) links an existing OneSchool parent; returns 404/403/400 by result code.

**Legacy invitation-code path** (`RegistrationCommonController`, marked obsolete in `TermsAndConditionsService`): `account-owner-invitation` validates code and creates a `Registration` → `GET api/registration` gets a DVS token → `account-owner-auto-activate` stores verified documents (and if already logged in, dispatches `AcceptAccountOwnerInvitationCode` in-process via `CommandDispatcher`) → `account-owner-register` creates the identity and **sends** `AcceptAccountOwnerInvitationCode` over Service Bus. `associate-additional-invitation` adds another PPAO ID to an existing account owner (wrapped in `InTransaction`).

## Invariants & gotchas
- **One PPAO ID ↔ one active user.** Every path checks `IUserRepository.IsOtherUserAssociatedWithPPAOId` / `HasInvitationCodeAlreadyBeenActivatedAsync`; keep this when adding a new linking path.
- Command handlers signal "not allowed / no match" with `Domain.Exceptions.NotFoundException`; the calling controller turns it into 404. `UnauthorizedAccessException` on `/api/student/request-access` becomes 403 in the global handler (`src/Web/Startup.cs`, see [web-host.md](web-host.md)).
- `EraRegistrationFailedException` is caught **only** in `UserController.CreateAccount` → 409 with `EmailAlreadyRegistered`. Validation failures throw `BadHttpRequestException`.
- All MFA steps are no-ops when `MfaOptions.Enabled` is false (start returns empty string). If a user skipped pre-registration MFA, `CreateUserAccountHandler` registers them with MFA using their QId.
- The data protector purpose string `"MfaRegistrationSession"` must match across all onboarding MFA commands (`Start*`/`Resend*`/`VerifyRegistrationMfaTokenCommand`) and `CreateUserAccountHandler`, or key decoding fails.
- Low-documentation users (`User.IsLowDocumentation`): student access only succeeds if OneSchool already shows students; registering a PPAO sends `SendLowDocEmail` over the bus.
- Profile edits are **not** written locally: `SaveUser` maps `UpdatedDetailsViewModel` → `Contracts.Commands.UpdateParentDetails` and sends it on Service Bus; only account owners may save, and `OneSchoolParentId` is forced to `user.PPAOIds.First()` (legacy mobile API). Email change honours `UserServiceOptions.SkipConfirmationWhenChangingUserEmail`. Message handling is in [messaging-contracts.md](messaging-contracts.md).
- T&C sets: onboarding = `PrivacyStatement` + `QPAOTermsAndConditions` (account owner) or `QPDVTermsAndConditions` (delegated viewer). Upgrade = all current T&Cs not yet accepted.
- Missing T&C rows locally cause a registration loop — seed with `data\setup\create-terms-and-conditions.sql` (README §Local Development).
- GreenId client is created per call via `Func<Owned<IGreenIdV5DocumentVerificationService>>` — dispose with `await using`. GreenId itself is out of scope; use the interface only.

## Recipes
### Add an onboarding command or query
1. Create `src/Web/Commands/Onboarding/{Name}Command.cs` with a `record … : IRequest<TResponse>` and a `…Handler : IRequestHandler<…>` in the same file (see [RequestStudentAccessWithPpaoIdCommand.cs](src/Web/Commands/Onboarding/RequestStudentAccessWithPpaoIdCommand.cs)). Queries go in `src/Web/Queries/Onboarding/`.
2. No registration needed — MediatR scans the Web assembly (`Startup.cs` `AddMediatR`) and wraps every request with `TracingBehavior`.
3. Inject `IMediator` in the controller and `mediator.Send(...)`; map domain exceptions to status codes in the controller.
4. Audit via `IAuditService.CreateAuditRecord(AuditAction.X, ...)`; pass the QId explicitly if the user isn't signed in yet.

### Add a validator
Implement `IValidator<T>` in `src/Web/Validators/` — `ValidatorsModule` registers everything in that namespace. Inject `IValidator<T>`.

### Add a new T&C type to onboarding
Extend the switch in `TermsAndConditionsService.GetTermsAndConditionsForOnboarding`; the type itself lives in the Domain ([data-domain.md](data-domain.md)).

## Related
- [web-auth.md](web-auth.md), [web-host.md](web-host.md), [web-student-data.md](web-student-data.md), [web-delegated-viewers.md](web-delegated-viewers.md), [oneschool-integration.md](oneschool-integration.md) (`IOneSchoolService`), [messaging-contracts.md](messaging-contracts.md)
- [README.md](README.md) — §Registering an Account Owner and a Student, §Identity verification
