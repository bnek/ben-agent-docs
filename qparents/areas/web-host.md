---
summary: How the parent-facing Web host is wired — generic host + Autofac, middleware pipeline, the Controller → CommonController pattern, error handling, view-model conventions and the dev console.
read-when: Adding/changing a Web API controller, DI registration, middleware, options section, error handling, or anything in Program/Startup.
covers: ["src/Web/Program.cs", "src/Web/Startup.cs", "src/Web/LoggerSetup.cs", "src/Web/WebConstants.cs", "src/Web/OneSchoolConstants.cs", "src/Web/AutofacModules/**", "src/Web/Middleware/**", "src/Web/Config/**", "src/Web/Extensions/**", "src/Web/Exceptions/**", "src/Web/Models/**", "src/Web/ApplicationServices/**", "src/Web/ViewModels/**", "src/Web/Views/**", "src/Web/Infrastructure/{Behaviours,Constants,Error,Filters}/**", "src/Web/Infrastructure/WebAuditService.cs", "src/Web/CommonControllerLogic/{Helpers,Models}/**", "src/Web/Controllers/{QParentsApi,Main,MinifiedAssets,Console,ClientError,Audit}Controller.cs", "src/Web/CommonControllerLogic/{MinifiedAssets,Console,ClientErrorLog,Audit}CommonController.cs", "src/Web/wwwroot/{Console,js}/**", "src/Web/content/**"]
verified-at: 058ffebe3
---

# Web host

`src/Web` is the ASP.NET Core (`net10.0`) host for the parent portal: it serves the built Angular SPA from `wwwroot` (source: [parent-spa-shell.md](parent-spa-shell.md); build output: [spa-build.md](../guides/spa-build.md)) and the cookie-authenticated REST API (`/api/...`) used by web and mobile (Capacitor) clients. This doc covers host wiring and shared conventions. Feature controllers are covered by the other `web-*` area docs. Auth schemes and policies are in [web-auth.md](web-auth.md).

## Key files
| File | Responsibility |
|---|---|
| [src/Web/Program.cs](src/Web/Program.cs) | Generic host, bootstrap Serilog + SerilogTracing listener, Autofac container, dev-only config sources, explicit module registration |
| [src/Web/Startup.cs](src/Web/Startup.cs) | Services (CORS, antiforgery, session, DataProtection, MVC, NSwag, MediatR, options) and the request pipeline |
| [src/Web/LoggerSetup.cs](src/Web/LoggerSetup.cs) | Serilog config: reads from configuration and DI, enrichers (`Source=Web`, client IP), sensitive-data masking |
| [src/Web/Controllers/QParentsApiController.cs](src/Web/Controllers/QParentsApiController.cs) | Base for all controllers: `Qid`, `InTransaction`, `StatusCode(HttpStatusCode)`, `SeeOther` (303) |
| [src/Web/AutofacModules/](src/Web/AutofacModules/) | Autofac modules; `CommonControllerModule` registers every `*CommonController` |
| [src/Web/Infrastructure/Behaviours/TracingBehavior.cs](src/Web/Infrastructure/Behaviours/TracingBehavior.cs) | MediatR pipeline behaviour that wraps each request in a SerilogTracing activity |
| [src/Web/Infrastructure/Filters/DevelopmentOnlyFilter.cs](src/Web/Infrastructure/Filters/DevelopmentOnlyFilter.cs) | `[NotInProduction]` resource filter: returns 404 when `IsProduction()` |
| [src/Web/Middleware/UserIpMiddleware.cs](src/Web/Middleware/UserIpMiddleware.cs) | Saves the remote IP in the scoped `CachedUserIpService` (`IUserIpService`, used by ConsentManagement) |
| [src/Web/Infrastructure/WebAuditService.cs](src/Web/Infrastructure/WebAuditService.cs) | `BaseAuditService` subclass; reads the current user from the `qid` claim |
| [src/Web/CommonControllerLogic/Helpers/AccessHelper.cs](src/Web/CommonControllerLogic/Helpers/AccessHelper.cs) | `AdminAccessToStudent`: checks whether a staff admin-view session may see a student |
| [src/Web/Extensions/ConfigExtensions.cs](src/Web/Extensions/ConfigExtensions.cs) | `IsProductionEnvironment` / `IsLocalDevEnvironment` based on the `RuntimeEnvironment` config key (not `ASPNETCORE_ENVIRONMENT`) |
| [src/Web/Config/](src/Web/Config/) | Web-owned options classes (`WebOptions`, `BPointOptions`, `MfaOptions`, …), each with a section-name constant |

## Flow
Request pipeline order (from `Startup.Configure`):
1. Dev: developer exception page + NSwag (`/swagger`). Non-dev: HSTS.
2. Security headers (CSP `form-action` allows the BPoint `PaymentUrl`; frame-ancestors self).
3. `UseExceptionHandler` (see gotchas) → HTTPS redirect.
4. Static files: `wwwroot/.well-known` (served as JSON if the folder exists), then `wwwroot`.
5. Session → Serilog request logging → CORS → authentication → authorization → antiforgery (unless `Web:SkipCSRF`).
6. `NoIndexMiddleware` (only when not production and not local dev) → `ClientTypeMiddleware` → `UserIpMiddleware` (both from WebCommon, except UserIp).
7. `UseMvc` with conventional route `{controller=Home}/{action=Index}/{id?}`. Controllers use attribute routes.
8. Anything left unmatched gets `wwwroot/index.html` (SPA HTML5 routing fallback).

Controller → CommonController (the pattern every feature uses; see [ConsentRequestController.cs](src/Web/Controllers/ConsentRequestController.cs)):
1. The controller has `[Route("api/<feature>")]` and `[Authorize(Policy = QParentsPolicies.X)]`, inherits `QParentsApiController`, and takes a `<Feature>CommonController` in its primary constructor.
2. The action builds `new UserIdentity(User.Claims, User.Identity.AuthenticationType)` when it needs claims, and passes `Qid`.
3. The action calls a generic `CommonController.Method<TResult>(…, onComplete/onSuccess: Ok, onHttpStatusCode: StatusCode)`. The common controller holds the logic and returns through the callbacks, so it never references MVC result types.

## Invariants & gotchas
- **Authenticated by default.** A global `AuthorizeFilter` requires an authenticated user. Policies add up, so mark anonymous endpoints with `[AllowAnonymous]` explicitly (e.g. `MainController`, `ConsoleController`).
- **Endpoint routing is off** (`EnableEndpointRouting = false`, `UseMvc`). Don't add `MapControllers`/endpoint-only features.
- **JSON uses Newtonsoft** with `QParentsNamingStrategy` (WebCommon). System.Text.Json attributes have no effect. For lenient date parsing, see `[JsonConverter(typeof(SafeDateTimeConverter))]` on `FinanceRecordViewModel`.
- **Autofac auto-discovery.** Every subclass of `Core.Modules.AutoRegisteringModule` in the Web assembly is loaded automatically. Modules that take constructor arguments derive from plain `Module` and must be registered by hand in `Program.cs` (`BusModule`, `MfaModule`, `ConsentModule`, `ScrubbersModule`, `IdentityManagement`); see [oneschool-integration.md](oneschool-integration.md) for the `ScrubbersModule` double registration.
- `CommonControllerModule` registers types whose names end in `CommonController`. `CommonControllerLogicModule` registers everything in the `Web.CommonControllerLogic` namespace (`AsSelf`). Inject the concrete class, not an interface.
- **Exception handler status codes:** `BadHttpRequestException` → its own status code. `UnauthorizedAccessException` under `/api/student/request-access` → 403. Everything else → **400 if the client accepts JSON**, otherwise 500, with an empty body. Clients depend on this, so return explicit results from new endpoints (`ErrorResponse`/`ErrorMessageDto` bodies, see `DelegateViewerController`/`UserController`) rather than relying on exceptions.
- `Qid` throws `SecurityException` when the user is unauthenticated and parses `User.Identity.Name` as a Guid. `InTransaction` only works on controllers built with the `IParentPortalDbContext` constructor.
- **Session idle timeout is 10 s.** Session is only for short handoffs, not user state.
- **DataProtection** keys live in Blob storage (`StorageAccount` connection string, container `data-protection`) under application name `ParentPortal`, which is shared with WebAdmin. Changing the name invalidates cookies on both hosts. `ConfigureDataProtection` calls `AddDataProtection` twice (two blob names). The second call wins.
- **CORS:** dev origins are hard-coded (`:44301`, Vite `:4200`, Android `https://localhost`, iOS `capacitor://localhost`). In prod: `capacitor://{Web:ProtocolRelativeBaseUrl}` plus the WS-Fed realm (staff admin view). New client headers must be added to the `WithHeaders` list.
- Antiforgery header and cookie are both named `NCSRF`.
- `UseCookiePolicy` is registered after the terminal `app.Run`, so it never runs.
- Dead code: `CustomHeaderMiddleware` and `ValidateAntiforgeryTokenMiddleware` are not wired into the pipeline. `MinifiedAssetsController`/`MinifiedAssetsCommonController` are commented out.
- **Dev console** (`/console`, `wwwroot/Console/console.html`) is `[AllowAnonymous]` + `[NotInProduction]`, but every action is `[NonAction]`, so it is currently unreachable.
- Dev-only config sources: `appsettings.developer-overrides.json` (next to the binary) and user secrets.
- `Startup.cs` declares `InternalsVisibleTo("Tests.Web")`.

## Recipes
### How to add an API endpoint to a new feature
1. Add `src/Web/CommonControllerLogic/<Feature>CommonController.cs` with generic methods that take `Func<…, TResult>` callbacks. It is registered automatically (name suffix).
2. Add `src/Web/Controllers/<Feature>Controller.cs`: `[Route("api/<feature>")]`, `[Authorize(Policy = QParentsPolicies.…)]`, inherit `QParentsApiController`, add `[ProducesResponseType]` for NSwag.
3. Put response DTOs in `src/Web/ViewModels/` and request bodies in `src/Web/ViewModels/WriteModels/`. Shared helper models go in `src/Web/CommonControllerLogic/Models/`.
4. For a MediatR command/query, put it in the Web assembly. It is picked up by `AddMediatR(...RegisterServicesFromAssemblyContaining<Program>)` and traced by `TracingBehavior`.

### How to register a new service
- No constructor parameters: add it to an existing `AutoRegisteringModule` (e.g. `ServicesModule`) or create a new `AutoRegisteringModule` subclass. It is discovered automatically.
- Needs options at container build time: derive from `Module`, read the section in `Program.ConfigureContainer`, and call `cb.RegisterModule(new XModule(opts))`.

### How to add an options section
1. Add `src/Web/Config/XOptions.cs` with a `const string` section name.
2. Bind it in `Startup.ConfigureOptions` (`services.Configure<XOptions>(…)`) and inject `IOptions<XOptions>`. For secrets and local config, see [../guides/build-config.md](../guides/build-config.md).

## Related
- [web-auth.md](web-auth.md): `AddQParentsAuthentication`, `QParentsPolicies`, `UserIdentity`, admin view
- [consent-notifications.md](consent-notifications.md): `ConsentRequestController` feature details
- [messaging-contracts.md](messaging-contracts.md): `BusModule` targets, `BaseAuditService`, logging helpers
- [../guides/build-config.md](../guides/build-config.md): configuration, user secrets, local environment
- [README.md](README.md), [src/clients/qparents-angular/README.md](src/clients/qparents-angular/README.md); SPA source: [parent-spa-shell.md](parent-spa-shell.md), [parent-spa-api-session.md](parent-spa-api-session.md); SPA build into `wwwroot`: [spa-build.md](../guides/spa-build.md)
