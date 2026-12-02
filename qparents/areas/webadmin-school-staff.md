---
summary: WebAdmin API backing the School Staff Vite SPA — announcements lifecycle, student search, student filters, current user.
read-when: Changing school-staff announcements (save/publish/withdraw/delete/send), student search, or the SPA host/API endpoints in WebAdmin.
covers: ["src/WebAdmin/Controllers/AnnouncementsController.cs", "src/WebAdmin/Controllers/SchoolStaffUiController.cs", "src/WebAdmin/Controllers/SchoolController.cs", "src/WebAdmin/Controllers/School/**", "src/WebAdmin/Controllers/StudentSearch/**", "src/WebAdmin/Controllers/Users/**", "src/WebAdmin/Controllers/PagedDto.cs", "src/WebAdmin/Commands/**", "src/WebAdmin/Queries/**", "src/WebAdmin/Infrastructure/Security/Announcement*.cs", "src/WebAdmin/Views/SchoolStaffUi/**"]
verified-at: 058ffebe3
---

# WebAdmin — School Staff UI API

School staff (non-central-office OneSchool users) use a Vite React SPA hosted by WebAdmin to compose announcements to parents and search students. This doc covers the WebAdmin side: the SPA host view, the `api/*` controllers it calls, and the MediatR commands/queries plus resource authorization handlers behind them. SPA source (`src/clients/WebAdmin.SchoolStaffUi`) is in [school-staff-spa.md](school-staff-spa.md); its build/codegen in [spa-build.md](../guides/spa-build.md). The central-office dashboard is in [webadmin-dashboard.md](webadmin-dashboard.md).

## Key files
| File | Responsibility |
|---|---|
| [SchoolStaffUiController.cs](src/WebAdmin/Controllers/SchoolStaffUiController.cs) | Catch-all route under `WebAdminConstants.SchoolStaffUiRoute` (`school-staff-ui`) → returns the SPA shell |
| [Views/SchoolStaffUi/Index.cshtml](src/WebAdmin/Views/SchoolStaffUi/Index.cshtml) | SPA shell, no layout; `vite-src="~/main.tsx"` tag helpers (Vite.AspNetCore) |
| [AnnouncementsController.cs](src/WebAdmin/Controllers/AnnouncementsController.cs) | `api/announcements`: save (`?publish=true`), publish, get, search, recipient-details, emails (non-recipients), withdraw, delete |
| [StudentSearch/StudentSearchController.cs](src/WebAdmin/Controllers/StudentSearch/StudentSearchController.cs) | `api/student-search`: search, search with parent detail, get by EQ ID |
| [School/SchoolController.cs](src/WebAdmin/Controllers/School/SchoolController.cs) | `api/schools/student-filters`: year levels + timetable classes + excursions in parallel |
| [Users/UserController.cs](src/WebAdmin/Controllers/Users/UserController.cs) | `api/user`: location, OneSchool roles, zone ID and session max-age expiry for the SPA |
| [Commands/](src/WebAdmin/Commands/) | MediatR announcement commands (`Save`, `AddAnnouncementUsers`, `Publish`, `SendAnnouncementsToParents`, `Withdraw`, `Delete`) |
| [Queries/](src/WebAdmin/Queries/) | MediatR queries: announcements, recipients, student search, year levels/classes/excursions, school logo |
| [AnnouncementAuthRequirementHandler.cs](src/WebAdmin/Infrastructure/Security/AnnouncementAuthRequirementHandler.cs) | Per-announcement Read/Write/Publish/Withdraw rules |
| [AnnouncementCollectionRequirementHandler.cs](src/WebAdmin/Infrastructure/Security/AnnouncementCollectionRequirementHandler.cs) | List authorization: every item must be in a school the user has a location claim for |

Two `SchoolController`s exist: [Controllers/SchoolController.cs](src/WebAdmin/Controllers/SchoolController.cs) is the MVC `/school` page for the **dashboard** (`DashboardUser`, triggers participating-school sync over the bus); [Controllers/School/SchoolController.cs](src/WebAdmin/Controllers/School/SchoolController.cs) is the SPA API.

## Wiring
- Every SPA endpoint is `[Authorize(Policy = AuthorizationPolicies.SchoolStaffUser)]`. The policy (in `SecurityExtensions.cs`, `AddPolicy(AuthorizationPolicies.SchoolStaffUser, …)`) requires a `DoeClaimTypes.OneSchoolRoles` claim in `Roles.Announcements.CohortRoles` **and** a `LocationCode` claim that is not the central office code. Central-office users therefore cannot use the SPA. Login/claims: [webadmin-dashboard.md](webadmin-dashboard.md).
- The two announcement handlers are registered as singleton `IAuthorizationHandler`s in `SecurityExtensions.cs`. Role groups (`AdminRoles`, `WholeSchoolRoles`, `WholeYearLevelRoles`, `CohortRoles`) are in [Permissions.cs](src/WebAdmin/Infrastructure/Security/Permissions.cs).
- MediatR scans the WebAdmin assembly (`Program.cs`), so new `IRequestHandler`s need no registration. Vite: `AddViteServices()` and, in Development, `UseViteDevelopmentServer(true)` in `src/WebAdmin/Program.cs`.
- Student/class/excursion data comes from `IStudentService`, `IExcursionsService`, `ITimetableClassesService`, `ISchoolService`, `IParentService` in `src/QParents.Integration/DataHub` (not documented here). Queries scope by `IUser.ZoneId` (the user's school).

## Flow — save and publish an announcement
1. `POST api/announcements/save?publish=…` → `SaveAnnouncementCommand` builds a new `Announcement` (creator = current user, `SchoolId = user.ZoneId`), authorizes `NotificationOperations.Write`, then `IAnnouncementRepository.SaveAsync`.
2. When publishing (via `?publish=true` or `POST {id}/publish`) the controller runs three steps:
   1. `GetRecipientDetailsForAnnouncementQuery`: for Draft announcements this is a **live** DataHub search (`SearchStudentDetailsIncludingParentsQuery`, current enrolments, year level + class or excursion). For Published/Withdrawn it reads stored `AnnouncementUsers`, excluding delegate viewers.
   2. `AddAnnouncementUsersCommand`: adds one recipient per (parent QId, student EQ ID) when the parent account owns that student. It also adds active delegate viewers who have the Announcements feature ([web-delegated-viewers.md](web-delegated-viewers.md)).
   3. `PublishAnnouncementCommand`: authorizes `Publish`, calls `announcement.Publish(...)`, saves, then sends `SendAnnouncementsToParentsCommand`.
3. `SendAnnouncementsToParentsCommand` sends two bus commands per distinct recipient user: `SendAnnouncementToParent` (push) and `SendAnnouncementEmailToParent`. Consumers are covered in [messaging-contracts.md](messaging-contracts.md) and [consent-notifications.md](consent-notifications.md).
4. Withdraw: `WithdrawAnnouncementCommand` → authorize `Withdraw` → `announcement.Withdraw(...)`. Delete: `DeleteAnnouncementCommand` → authorize `Write` → `Announcements.Remove`.

## Invariants & gotchas
- **Authorize every operation inside the handler.** The policy only checks role/location. Each command/query loads the announcement, filters by `SchoolId == user.ZoneId` (in most handlers), and calls `IAuthorizationService.AuthorizeAsync(user.UserPrincipal, announcement, NotificationOperations.X)`. On failure it throws `NotAuthorisedException`.
- Item rules (`AnnouncementAuthRequirementHandler`):
  - The user's location must match.
  - Drafts are visible only to the owner (email claim = `CreatedByEmail`) or `AdminRoles`.
  - `Write` requires a status that is not Published/Withdrawn, plus a distribution-range role: `EntireSchool` needs `WholeSchoolRoles`, `EntireYearLevel` needs `WholeYearLevelRoles`, and any write needs `CohortRoles`.
  - `Publish` requires Draft. `Withdraw` requires Published.
- `SaveAnnouncementCommand` authorizes against the **newly constructed** entity, so the current user is always the "owner" at check time. Ownership of an existing announcement is not re-checked there; review this before relying on it for edit protection.
- `GET api/announcements/search` bypasses MediatR: it calls `IAnnouncementRepository.SearchAsync` directly, then authorizes the whole page with the collection handler (location only).
- Recipients are fixed at publish time. Once an announcement is Published, recipient details come from `AnnouncementUsers`, not DataHub. `GetNonRecipientEmailsQuery` throws `DomainException` for unpublished announcements.
- `ClassType == "Excursion"` overloads `ClassId` as the excursion id (string literal in `GetRecipientDetailsForAnnouncementQuery`; other class types use `AnnouncementsClassType` constants).
- `AddAnnouncementUsersCommand` loads **all** non-deleted users with their students and delegate viewers into memory before matching recipients. Watch performance if you change it.
- Reply emails are `;`-delimited. `SaveAnnouncementCommand` passes `TrimEntries` twice (probably meant `RemoveEmptyEntries`), so empty segments survive.
- Letterhead: the `api/schools/letterhead` endpoint and `SchoolLetterheadDto` are commented out and kept intentionally. `GetSchoolLogoQuery` has no controller caller.
- `api/user` returns 401 if `LocationName`/`LocationCode` claims or the cookie ticket's `IssuedUtc` are missing. Max-age expiry = issued + `SecurityOptions.MaxAge`.

## Recipes
### Add an announcement operation (e.g. duplicate)
1. Add a `record XCommand : IRequest` + handler in `src/WebAdmin/Commands/`. Load by id **and** `SchoolId == user.ZoneId`, and throw `NotFoundException` if missing.
2. If a new rule is needed, add an operation to [NotificationOperations.cs](src/WebAdmin/Infrastructure/Security/NotificationOperations.cs) and a branch in `AnnouncementAuthRequirementHandler`. Then authorize in the handler.
3. Add an action to `AnnouncementsController` that sends the command. The class-level `SchoolStaffUser` policy applies automatically.
4. For entity state changes, add the method on `Announcement` ([data-domain.md](data-domain.md)).

### Add a student filter or search parameter
1. Add a query in `src/WebAdmin/Queries/` that calls the relevant DataHub service with `user.ZoneId`.
2. Expose it via `School/SchoolController.GetStudentFilters` (extend `StudentFiltersDto`) or `StudentSearchController`.

### Test as different staff levels
See README.md §"QParents School view": test identities (lvl6, lvl3, ep) map to different role groups. Students must have `Announcements` in `Enabled_Features` to receive announcements.

## Related
- [webadmin-dashboard.md](webadmin-dashboard.md) — WebAdmin host, login, claims, dashboard pages
- [data-domain.md](data-domain.md) — `Announcement`, `AnnouncementUser` entities, `IAnnouncementRepository`
- [messaging-contracts.md](messaging-contracts.md) — `IBusCommandSender`, announcement messages
- [consent-notifications.md](consent-notifications.md) — parent-side announcements
- [README.md](README.md) §QParents School view
