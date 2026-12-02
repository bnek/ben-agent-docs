---
summary: WebAdmin host wiring, OIDC auth + policies, and the central-office admin pages (accounts, audit, outages, T&C, Service Bus).
read-when: Changing WebAdmin startup/middleware/auth, or adding/changing a staff dashboard page (Razor MVC).
covers: ["src/WebAdmin/Program.cs", "src/WebAdmin/Bundles.cs", "src/WebAdmin/AutofacModules/**", "src/WebAdmin/Config/**", "src/WebAdmin/Exceptions/**", "src/WebAdmin/Infrastructure/**", "src/WebAdmin/Mapping/**", "src/WebAdmin/Middleware/**", "src/WebAdmin/Services/**", "src/WebAdmin/Controllers/{Main,Account,AccountSearch,AuditLog,AuditSearch,Edit,Delete,Debug,Auth,Messaging,OutageAlert,TermsAndConditions}Controller.cs", "src/WebAdmin/Views/**", "src/WebAdmin/ViewModels/**", "src/WebAdmin/wwwroot/assets/**"]
verified-at: b5be8ea1b
---

# WebAdmin dashboard

`WebAdmin` is the internal staff host. One process serves two audiences split by the `LocationCode` claim: **central-office support staff** get the Razor MVC dashboard in this doc (account search/edit/delete, audit log, outage alerts, T&C, Service Bus overview). **School staff** get the Vite SPA under `/school-staff-ui` and its API, which [webadmin-school-staff.md](webadmin-school-staff.md) covers.

## Key files
| File | Responsibility |
|---|---|
| [src/WebAdmin/Program.cs](src/WebAdmin/Program.cs) | Minimal hosting: Autofac, options, DataProtection, MVC (`EnableEndpointRouting = false`, `UseMvc`), NSwag + Vite dev server in Development, middleware order, exception handler |
| [src/WebAdmin/Infrastructure/Security/SecurityExtensions.cs](src/WebAdmin/Infrastructure/Security/SecurityExtensions.cs) | `AddDashboardAuthentication` (cookie + OIDC code flow) and `AddDashboardAuthorization` (policies + announcement handlers) |
| [src/WebAdmin/Infrastructure/Security/AuthorizationPolicies.cs](src/WebAdmin/Infrastructure/Security/AuthorizationPolicies.cs) | Policy names `DashboardUser`, `SchoolStaffUser` |
| [src/WebAdmin/Infrastructure/Security/Permissions.cs](src/WebAdmin/Infrastructure/Security/Permissions.cs) | `Roles.Announcements` OneSchool role sets (`AdminRoles`, `CohortRoles`, …) |
| [src/WebAdmin/Middleware/SecurityDividerMiddleware.cs](src/WebAdmin/Middleware/SecurityDividerMiddleware.cs) | Redirects users to their half of the app by `LocationCode` |
| [src/WebAdmin/Middleware/UserMiddleware.cs](src/WebAdmin/Middleware/UserMiddleware.cs) | Fills the scoped `IUser` ([Services/User.cs](src/WebAdmin/Services/User.cs)) from claims |
| [src/WebAdmin/Middleware/ExceptionTranslator.cs](src/WebAdmin/Middleware/ExceptionTranslator.cs) | Maps exceptions to status codes and JSON `{ message }` |
| [src/WebAdmin/AutofacModules/](src/WebAdmin/AutofacModules/) | `AutoRegisteringModule`s that are picked up automatically: mappers, repositories, services (`WebAuditService`, `HtmlCleanerService`, `UserStatisticsService`), correlation. `BusModule` is registered explicitly |
| [src/WebAdmin/Bundles.cs](src/WebAdmin/Bundles.cs) | WebOptimizer CSS/JS bundles for the Razor pages (`/assets/all.css`, `/assets/all.js`) |
| [src/WebAdmin/Controllers/AccountSearchController.cs](src/WebAdmin/Controllers/AccountSearchController.cs) | Typical dashboard controller: view action plus a JSON `search` action |
| [src/WebAdmin/Infrastructure/CsvResponse.cs](src/WebAdmin/Infrastructure/CsvResponse.cs) | `CsvResult` for audit export (uses `Mapping/AuditRecordCsvMapper`) |
| [src/WebAdmin/Views/Shared/_layout.cshtml](src/WebAdmin/Views/Shared/_layout.cshtml) | AdminLTE layout that includes the bundles |

## Flow
Request pipeline order (in `Program.cs`):
1. Development only: developer exception page, OpenAPI/Swagger UI, WebSockets, Vite dev server.
2. Security headers → `UseExceptionHandler` (logs, then `ExceptionTranslator`) → WebOptimizer → HTTPS redirect → static files.
3. `UseAuthentication` → `SecurityDividerMiddleware` → `UserMiddleware` → `UseAuthorization` → antiforgery (unless `WebAdmin:SkipCSRF`).
4. `CustomHeaderMiddleware` → `RequestMetadaTrackingMiddleware` (WebCommon) → `UseMvc` (default route `{controller=Main}/{action=Index}`) → `UseCookiePolicy`. `UseCookiePolicy` must stay after `UseMvc`, as the comment in `Program.cs` explains.

Auth flow: an unauthenticated request is challenged with OIDC (code flow, scopes such as `announcements`, `datahub_api`, `os_auth`). API requests (`IsApiEndpointRequest`) get a 401 instead of a redirect. In `OnTokenValidated`, the DoE claims (`UserId`, `UserGuid`, `LocationCode`, `LocationName`, `OneSchoolRoles`) are copied by hand from the **access token** onto the cookie identity. Tokens are stored in the auth properties. The cookie does not slide and expires after `Security:MaxAge`. `AuthController` exposes `auth/login`, `auth/logout` and `auth/refresh`, and signing out revokes the refresh token.

## Invariants & gotchas
- **Every MVC action requires authentication** because a global `AuthorizeFilter` is added in `AddMvc`. Use `[AllowAnonymous]` to opt out (see `AccountController`, `AuthController`). Each dashboard controller also needs `[Authorize(Policy = AuthorizationPolicies.DashboardUser)]`. Without it, school staff can call the action directly even though the divider middleware redirects them in the browser. `DebugController` (`/throwexception`) has no policy.
- `DashboardUser` means `LocationCode == Security:CentralOfficeLocationCode`. `SchoolStaffUser` means a `CohortRoles` role **and** a non-central-office location. Both policies are built from `SecurityOptions` (WebCommon).
- `SecurityDividerMiddleware` skips API and auth endpoints. Any other path outside `/Account` sends non-central-office users to `/{WebAdminConstants.SchoolStaffUiRoute}`. If you add a non-API page for school staff, update this middleware.
- `UserMiddleware` throws `NotAuthorisedException` (→ 403) for school staff with missing claims. Central-office users are not checked.
- Throw domain exceptions instead of returning error bodies: `NotAuthorisedException` → 403, `NotFoundException` → 404, `System.ComponentModel.DataAnnotations.ValidationException`/`DomainException` → 400, anything else → 500 with a generic message. `WebAdmin.Exceptions.ValidationException` is **not** mapped.
- Antiforgery uses header/cookie `NCSRF`. Razor forms must include `@Html.AntiForgeryToken()` (see `Views/Delete/index.cshtml`).
- DataProtection uses application name `ParentPortal` and keys stored in the `data-protection` blob container, shared with `Web`. Changing either value logs users out of both hosts.
- JSON uses Newtonsoft with `QParentsNamingStrategy`, not System.Text.Json.
- Mutating admin actions write an audit record with `IAuditService.CreateAuditRecord` and log through Serilog (see `OutageAlertController.AuditAction`). User deletion also publishes the `UserDeleted` bus event (`DeleteController`).
- User-supplied HTML (outage messages, T&C) is passed through `HtmlCleanerService.CleanHtml` before it is saved.
- T&C routes use the `termsAndConditionsType` route constraint (`EnumRouteConstraint<TermsAndConditionsType>`). Creating new T&C is blocked while a future-dated version exists, and the version number increments per type.
- README §"WS-Federation Authentication" mentions `UseMockedAuth`, but no WebAdmin code reads it. Local auth instead uses the OIDC mock (README §"QParents School view"). In `DEBUG` builds, the OIDC backchannel accepts any certificate.

## Recipes
### How to add a dashboard page
1. Add `src/WebAdmin/Controllers/XController.cs` with `[Route("x")]` and `[Authorize(Policy = AuthorizationPolicies.DashboardUser)]`. Inject repositories or `Core.Mapping.IMapper` through the primary constructor.
2. Add view models in `src/WebAdmin/ViewModels/`. To map entities, add an `IMapper<TSource, TDest>` in `src/WebAdmin/Mapping/`. `MapperModule` registers it automatically.
3. Add `src/WebAdmin/Views/X/index.cshtml`. It uses `Shared/_layout.cshtml` through `_ViewStart`.
4. Put page JS in `wwwroot/assets/js/` and append it to `Bundles.JsFiles`. Bundles are not discovered automatically.
5. For POSTs, add `@Html.AntiForgeryToken()` and audit the change through `IAuditService`.
6. Add a navigation link in `Views/Shared/_layout.cshtml`.

### How to register a new service
Add it to `AutofacModules/ServicesModule.cs`, or create another `AutoRegisteringModule` subclass in `AutofacModules/`, which `RegisterAssemblyModules` picks up. Bind options with `builder.Services.Configure<T>` in `Program.cs`.

### How to add a CSV export
Return `new CsvResult(fileName, array)` and register a CsvHelper `ClassMap` in `CsvResponse.cs`, following the `AuditSearchController.Export` pattern.

## Related
- [webadmin-school-staff.md](webadmin-school-staff.md): school staff SPA, announcements API, and the announcement authorization handlers
- [messaging-contracts.md](messaging-contracts.md): `BusModule`/`MessagingModule`, `IBusEventPublisher`, auditing base
- [data-domain.md](data-domain.md): `IUserRepository`, `IAuditRecordRepository`, outage/T&C entities
- [../guides/build-config.md](../guides/build-config.md): `appsettings`, user secrets, `Security`/`WebAdmin` sections
- [web-auth.md](web-auth.md): parent-side auth (shares DataProtection keys)
- [README.md](README.md) §"QParents School view" (local run on port 44302 with oidc-mock)
