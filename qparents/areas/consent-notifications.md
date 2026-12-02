---
summary: How Web talks to the external Consent Management API, plus parent-side push registration, announcements, outages and minimum app version.
read-when: Changing consent request endpoints or the ConsentManagement library, push notification registration, parent announcement reads, outage banners, or the mobile minimum-version check.
covers: ["src/ConsentManagement/**", "src/Web/Controllers/ConsentRequestController.cs", "src/Web/Controllers/PushNotificationsController.cs", "src/Web/Controllers/AnnouncementsController.cs", "src/Web/Controllers/OutagesController.cs", "src/Web/Controllers/AppVersionController.cs", "src/Web/CommonControllerLogic/ConsentRequestCommonController.cs", "src/Web/CommonControllerLogic/PushNotificationsCommonController.cs", "src/Web/CommonControllerLogic/AnnouncementsCommonController.cs", "src/Web/CommonControllerLogic/OutagesCommonController.cs", "src/Web/CommonControllerLogic/AppVersionCommonController.cs", "src/Web/AutofacModules/ConsentModule.cs", "src/Web/AutofacModules/PushNotificationModule.cs", "src/Web/Config/PushNotificationsOptions.cs", "src/Web/Config/MinAppVersionOptions.cs", "src/Core/Repositories/*Announcement*.cs", "src/Core/Repositories/*Outage*.cs", "src/Core/Repositories/*PushNotificationRegistration*.cs"]
verified-at: b5be8ea1b
---

# Consent & parent notifications

Parent-facing "messages" features in `Web`: school consent requests (proxied to an external Consent Management API by the `ConsentManagement` library), push notification device registration, reading/archiving school announcements, outage banners and the mobile minimum-version check. Staff-side creation of announcements and outages lives in WebAdmin (see Related). Every controller here follows the thin-controller + `CommonControllerLogic` pattern described in [web-host.md](web-host.md).

## Key files

| File | Responsibility |
|---|---|
| [ConsentRequestController.cs](src/Web/Controllers/ConsentRequestController.cs) | `api/consent`: `count`, `summary`, `{studentEqId}/{requestId:guid}/{schoolCode}` (GET/POST). Class policy `ParentWithTokenAllowedOrStaff`; POST requires `Parent`. |
| [ConsentRequestCommonController.cs](src/Web/CommonControllerLogic/ConsentRequestCommonController.cs) | Feature flag, user resolution (incl. admin view), consent-feature filtering, DTO → view model, auditing. |
| [ConsentRequestsService.cs](src/ConsentManagement/ConsentRequestsService.cs) | `IConsentRequestsService` impl: account-owner checks, URL building, HMAC headers, Polly retry + circuit breaker. |
| [Hmac.cs](src/ConsentManagement/Hmac.cs) | `SIF_HMACSHA256` token generator used by this library (its own copy; not `Core/Infrastructure/Hmac.cs`). |
| [ConsentOptions.cs](src/ConsentManagement/Config/ConsentOptions.cs) | `Consent` config section: `ConsentMode`, `RequestsEnabled`, `RequestsUrl`, `FunctionKey`, `DataHubApplicationKey`, `Hmac`. |
| [ConsentRequestsServiceStub.cs](src/ConsentManagement/Stub/ConsentRequestsServiceStub.cs) | Random fake data (seeded `Random`) for local dev. Large file (~3.3k lines) — don't read it whole. |
| [ConsentModule.cs](src/Web/AutofacModules/ConsentModule.cs) | Picks real service vs stub. Built in `src/Web/Program.cs` from the `Consent` section. |
| [PushNotificationsCommonController.cs](src/Web/CommonControllerLogic/PushNotificationsCommonController.cs) | `api/pushnotification/register|unregister` (policy `Parent`); validates platform, delegates to `PushNotifications.IPushNotificationService` (out of scope). |
| [AnnouncementsCommonController.cs](src/Web/CommonControllerLogic/AnnouncementsCommonController.cs) | `api/announcements`: list, count, get, archive list, read/read-all/archive; maps entity → `AnnouncementModel`. |
| [OutagesCommonController.cs](src/Web/CommonControllerLogic/OutagesCommonController.cs) | `api/outages` (anonymous): current outage by platform/type/module, or by id. |
| [AppVersionCommonController.cs](src/Web/CommonControllerLogic/AppVersionCommonController.cs) | `api/versions` (anonymous): minimum app versions from `MinAppVersionOptions`; upgrade report only logs. |
| [IAnnouncementRepository.cs](src/Core/Repositories/IAnnouncementRepository.cs), [IOutageRepository.cs](src/Core/Repositories/IOutageRepository.cs), [IPushNotificationRegistrationRepository.cs](src/Core/Repositories/IPushNotificationRegistrationRepository.cs) | EF Core data access (shared with WebAdmin / PushNotifications). |

## Flow — consent summary / response

1. `ConsentRequestController` passes the caller's `Qid`, `UserIdentity` and query (`StudentSummaryQuery`, optional `adminPpaoId`) to `ConsentRequestCommonController`.
2. If `Consent:RequestsEnabled` is false, `count`/`summary` return `0` with `LoadedSuccessfully = true` — no API call.
3. User is loaded by QId, or — when `userIdentity.IsAdminUser()` — by `adminPpaoId` (missing/unknown → `NotFoundException`). See [web-auth.md](web-auth.md) for admin view.
4. Enrolments are filtered to students whose `Student.Features` contains `Feature.ConsentManagement.Humanize()` (the OneSchool `Enabled_Features` flag).
5. `ConsentRequestsService` rejects any student the user is not account owner of (`UnauthorizedAccessException`), then calls the API. Students are encoded as `EQID(upper).PPAOId.SchoolCode`; the API calls school code `zoneId`.
6. `SendCore` adds headers: `Authorization: SIF_HMACSHA256 <token>`, `Timestamp`, `x-functions-key`, `applicationKey`, `X-Forwarded-For` (from `IUserIpService`, fed by `src/Web/Middleware/UserIpMiddleware.cs`), `UserId`; then `EnsureSuccessStatusCode()`.
7. GET single request audits `AuditAction.GetConsentRequest`; POST audits `SubmitConsentResponse` unless the API returned `208 AlreadyReported` (duplicate submission). Both map `UnauthorizedAccessException` → 401; POST returns 201.

## Invariants & gotchas

- **Count/summary never fail the page.** Any exception is logged and returned as `LoadedSuccessfully = false`; check logs, not HTTP status, when debugging. Single-request GET/POST do *not* swallow errors (only 401 is mapped).
- **Stub only in Debug builds.** `ConsentMode = Stub` is honoured inside `#if DEBUG`; Release builds always register the real `ConsentRequestsService`.
- **Config key is `Consent:ConsentMode`** (property name in `ConsentOptions`). Base `src/Web/appsettings.json` uses `Consent:Mode`, which binds to nothing, so the default (`Default`) applies; `appsettings.Development.json` uses the correct key.
- **Account-owner check lives in the service**, not the controller — every new `IConsentRequestsService` method must repeat it (and the stub must implement the method too).
- **Resilience config:** policy comes from `IRetryService.GetRetryWithCircuitBreakerPolicyAsync` with `Constants.ConsentServiceName` / `Constants.NoOfRetryAttemptsConsentApi` and `ConsentServiceCircuitBreakerOptions` (bound in `src/Web/Startup.cs`). A secondary constructor uses default breaker options. Retry/breaker internals: [oneschool-integration.md](oneschool-integration.md).
- `HttpClient.BaseAddress` is set in the service constructor from `RequestsUrl`; resource paths are relative (`api/students/...`) — no leading slash.
- Summaries are ordered by `WithdrawnDate ?? ResponseDate ?? DueDate` descending in the service.
- **Push platforms:** only `apns` and `gcm` (case-insensitive) are accepted; others → 400. Missing QId → 401.
- **Withdrawn announcements** must not expose `Content`, `Link`, `LinkDescription`, `CreatedByName` or `ReplyEmail`; `ReplyEmail` is also null unless `AllowReply`. Keep this in `MapModel` when adding fields.
- Announcement timestamps use `IQParentsClock.QldNow` (Queensland time). Admin view resolves the target user via `adminPpaoId` for list/count/archived reads only; read/archive actions use the caller's QId.
- Outages: module match is case-insensitive, must be `IsCurrent`, and match one requested platform; `Message` is always passed through `HtmlCleanerService.CleanHtml` before returning.
- Minimum app version returns both `iOS` and `ios` keys (old/new mobile clients) plus `android`, `windowsPhone` — don't remove either iOS key.

## Recipes

### Add a call to the Consent Management API
1. Add the method to [IConsentRequestsService.cs](src/ConsentManagement/IConsentRequestsService.cs); DTOs go in `src/ConsentManagement/Contracts/`.
2. Implement in `ConsentRequestsService` using `Send(resource, user, method, body)` — include the `IsAccountOwnerForStudent` check first.
3. Implement it in `ConsentRequestsServiceStub` too (otherwise Debug/stub builds break).
4. Orchestrate in `ConsentRequestCommonController` (feature flag, user resolution, audit via `IAuditService` with a new `AuditAction` if it's a write), then add a thin action in `ConsentRequestController` with the right policy.

### Add a consent config value
Add a property to `ConsentOptions`; it is bound from the `Consent` section both via `IOptions` (`Startup.cs`) and eagerly in `Program.cs` for `ConsentModule`. Config/secrets conventions: [build-config.md](../guides/build-config.md).

### Add a field to parent announcements
Extend the entity ([data-domain.md](data-domain.md)), then `AnnouncementModel` and `AnnouncementsCommonController.MapModel` — decide whether it must be nulled for `Withdrawn`.

## Testing notes

- Local consent: set `Consent:ConsentMode` to `Stub` in a Debug build; the student must also have the ConsentManagement feature in OneSchool `Enabled_Features` (see [README.md](README.md)).
- Push notifications need `PushNotifications.Api` running — see README §"Running PushNotifications.Api". README §"Testing push notifications - Console" describes the `/console` `pushNotification` command, but every `ConsoleController` action is currently `[NonAction]` (see [web-host.md](web-host.md)), so that route is unreachable.

## Related

- [web-host.md](web-host.md) — controller/common-controller pattern, DI, `UserIpMiddleware`
- [web-auth.md](web-auth.md) — `QParentsPolicies`, admin view (`adminPpaoId`)
- [webadmin-school-staff.md](webadmin-school-staff.md) — staff creation of announcements
- [webadmin-dashboard.md](webadmin-dashboard.md) — outage administration
- [oneschool-integration.md](oneschool-integration.md) — `IRetryService`, `HtmlCleanerService`, `Core` HMAC
- [messaging-contracts.md](messaging-contracts.md) — `IAuditService`
