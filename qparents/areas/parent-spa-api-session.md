---
summary: How the parent Angular SPA talks to the Web API — Kiota client + middleware, CSRF token, auth/session state, runtime config, outage checks, admin view, client regeneration.
read-when: Adding/changing an API call in the parent SPA, regenerating the Kiota client, debugging 401/CSRF/session/logout behaviour, base URL or config.json issues, outage/alert checks, admin-view sign-in.
covers: ["src/clients/qparents-angular/src/app/shared/services/*.ts", "src/clients/qparents-angular/src/app/shared/services/kiotaMiddleware/**", "src/clients/qparents-angular/src/app/shared/services/client/qParentsApiClient.ts", "src/clients/qparents-angular/src/app/services/**", "src/clients/qparents-angular/src/environments/**", "src/clients/qparents-angular/src/proxy.conf.json", "src/clients/qparents-angular/GenerateApiClient.ps1", "src/clients/qparents-angular/UpdateApiClient.ps1", "src/clients/qparents-angular/.kiota/workspace.json"]
verified-at: 058ffebe3
---

# Parent SPA — API client & session

All parent-SPA (web and Capacitor mobile) traffic to the `Web` host goes through one Kiota-generated client wrapped by `QParentsApiService`. Session state (signed-in flag, user, CSRF token, admin-view context) lives in `DataContext` and a few small services. Server-side auth contracts (HTTP 420 = MFA challenge, empty 400 bodies) are owned by [web-auth.md](web-auth.md) and [web-host.md](web-host.md); bootstrap order in `main.ts` and route guards are owned by [parent-spa-shell.md](parent-spa-shell.md); device/platform services by [parent-spa-mobile.md](parent-spa-mobile.md).

## Key files

All paths below are under `src/clients/qparents-angular/src/app/shared/services/` unless shown otherwise.

| File | Responsibility |
|---|---|
| `qparents-api.service.ts` | `QParentsApiService` — the **only** consumer of the Kiota client. Builds the middleware chain and adapter, sets the base URL, and exposes one method per endpoint (`login`, `getUser`, `getOutage`, …). Also: mobile `customFetch`, photo upload, push-installation-id hashing. |
| `client/` | Kiota output (`qParentsApiClient.ts`, `models/`, folder-per-route under `api/`, e.g. `client/api/announcements/item/read`). Generated — don't hand-edit. |
| `kiotaMiddleware/*.ts` | Middleware: `TrackRequestPromiseHandler`, `IncludeCredentialsHandler`, `ClientDetailsHandler`, `RequestErrorLoggingHandler`; `CapacitorRequestAdapter.ts` converts fetch ⇄ `CapacitorHttp`. |
| `DataContext.ts` | Session/user state: `user$`, `verifyAuthenticated`, `refreshData`, `flagSignedIn/Out`, `clearAuthentication`, `maybeSignInAdmin`. |
| `CsrfTokenService.ts`, `CsrfTokenProvider.ts` | Fetch/clear the antiforgery token; store it in `sessionStorage["NCSRF"]`. |
| `is-user-authenticated.service.ts` | `isUserAuthenticated$` + flag persisted in **localStorage** key `AUTH_COOKIE_NAME`. |
| `UserSessionEvents.ts` | `signIn` / `signOut` / `signOutSilent` event stream other services subscribe to. |
| `admin-view.service.ts`, `admin-view-redirect.service.ts` | Admin-view status (signals read from `sessionStorage`), `isAdminViewDomain` host check, landing redirect. |
| `configuration.service.ts`, `url-resolver.service.ts` | Runtime `config.json` (`SERVER_URL`, `RECAPTCHA_API_KEY`) + build-time `environment.showToastsOnError`; base-URL holder/resolver. |
| `outage-checker.service.ts` | `check(modules, "outage" \| "alert")` → `systemAlert$` / `outageSubject`. Called by `shared/guards/module-has-outage.guard.ts`. |
| `src/app/configuration.ts` | Constants: `CSRF_HEADER_NAME`, `AUTH_COOKIE_NAME`, `ADMIN_VIEW_COOKIES`. |
| `src/environments/*.ts` | Build-time flags only (`environment.model.ts` shape); swapped by `angular.json` per configuration. |
| `src/proxy.conf.json` | `ng serve` proxy: `/api`, `/console`, `/adminView`, `/AdminView` → `https://localhost:44301`. |
| `GenerateApiClient.ps1`, `UpdateApiClient.ps1` | Kiota codegen (project root). |

## Flow

Request pipeline (order set in the `QParentsApiService` constructor):

1. `TrackRequestPromiseHandler` — adds the request promise to static `QParentsApiService.activePromises`; `logout()` / `adminViewLogout()` await them before posting.
2. `IncludeCredentialsHandler` — `credentials: "include"` so auth cookies flow.
3. `ClientDetailsHandler` — `Client-Platform` (`"Web"` without a device) plus `Client-Device/Uuid/OS-Version/App-Version` on device.
4. `RequestErrorLoggingHandler` — returns OK responses and **420/403/404/400/303/opaque redirects untouched** (callers inspect them); any other status → log, optional toast (`showToastsOnError`), `throw new Error(body)`. A 401 while authenticated calls `DataContext.flagSignedOut(false)` (resolved via `Injector` to avoid a DI cycle).
5. Kiota default middlewares, with `customFetch` on mobile: `CapacitorHttp` for normal calls; when `Accept` is binary (pdf/zip/octet-stream/image/…) it downloads via `FileTransfer` to a temp `.pdf` and returns the bytes.

Session lifecycle:

1. Startup (`main.ts`, see shell doc): `loadConfiguration()` → `ensureCsrfToken` → `maybeSignInAdmin()` (web only) → `verifyAuthenticated()`; on false → `clearAuthentication()`.
2. `refreshData()`: admin view ? `GET api/adminView/user` (ids from sessionStorage) : `ensureCsrfToken` + `GET api/user`; pushes a `User` into `user$`, or throws `"User is not logged in."`.
3. Sign-in: `flagSignedIn(email)` raises `signIn`, sets the localStorage flag; mobile remembers the email; web admin view copies `ADMIN_VIEW_COOKIES` cookies into sessionStorage and deletes the cookies.
4. Sign-out: `clearAuthentication()` clears user + flag; web removes admin-view keys; mobile deletes **all** Capacitor cookies except `PingIdTrustedDevice`; then clears the CSRF token.

## Invariants & gotchas

- Never call `new QParentsApiClient` / `createQParentsApiClient` elsewhere — add a method to `QParentsApiService` so the middleware chain applies. Feature code may import generated **models** from `shared/services/client/models` directly.
- `GenerateApiClient.ps1` and `UpdateApiClient.ps1` use `--clean-output`: anything hand-written under `shared/services/client/` is deleted on regeneration. Generate reads `https://localhost:44301/swagger/v1/swagger.json`, so the `Web` host must be running locally.
- Because 400/403/404/420 don't throw at the middleware level, Kiota's own error mapping decides what callers see. Several wrappers translate those into return values (`getDelegatedViewerInvitation` → `undefined` on 404, `acceptDelegateViewerInvitation` / `associateWithOneSchoolParent` → `messageEscaped` string). Follow that pattern rather than adding try/catch in components.
- CSRF: the token lives in `sessionStorage["NCSRF"]`; the server's antiforgery header/cookie name is also `NCSRF` (`src/Web/Startup.cs`). The only code that writes the `NCSRF` **request header** is `QParentsHttpInterceptor` (`http.interceptor.ts` via `http-header.service.ts`), and no registration of it was found in `src/` — no Kiota middleware sets the header. Whether `Web` actually enforces the header for these calls is unverified — check before relying on header-based CSRF for a new endpoint.
- Base URL: `UrlResolverService` starts from `config.json` `SERVER_URL`. On a non-localhost, non-`capacitor://` origin that differs from it, the window origin wins (admin-view/support host). `updateBaseUrlForMobile(true)` swaps to a hard-coded train URL for mobile test accounts and rebuilds the client — `client` is replaced, so don't cache `apiService.client` references.
- Release-time settings go in `config.json` (fetched at runtime); build-time flags go in all three `environment*.ts` files and `environment.model.ts`.
- Auth flag is in **localStorage** (survives tabs/restarts); CSRF token and admin-view context are in **sessionStorage** (per tab).
- `isAdminView()` is always false on mobile; `isAdminViewDomain` is a host-substring check (`support`, `localtest.me`).
- `OutageCheckerService.checkerStatus.checking` is a re-entry latch reset by `module-has-outage.guard.ts`, not by the service. Module names (`OutageModules`) must match the server's `moduleName`.
- `src/app/services/client/**` is a small Kiota tree outside `shared/`; no imports of it were found. It matches the `outputPath` in `.kiota/workspace.json` (Kiota workspace config), so `kiota client generate` writes there, not to `shared/services/client`. Use the `.ps1` scripts; don't add to that tree.

## Recipes

### How to call a new API endpoint
1. Add the endpoint in `Web` and run it locally (`https://localhost:44301`).
2. From `src/clients/qparents-angular`, run `./UpdateApiClient.ps1` (uses `kiota-lock.json`) or `./GenerateApiClient.ps1` for a full regenerate. See README "Code generation".
3. Add a method to `QParentsApiService` calling `this.client.api.<route>…get/post(...)`; map expected 4xx into return values there if callers need them.
4. Call it from a feature service, not directly from components.

### How to add a request header for every call
Add a `Middleware` class in `kiotaMiddleware/` (pattern: `ClientDetailsHandler`) and insert it into `this.handlers` in the `QParentsApiService` constructor **before** `...defaultHandlers`.

### How to add a runtime config value
Read the key in `ConfigurationService.loadConfiguration()` and expose a getter; add it to the deployed `config.json` (see [spa-build guide](../guides/spa-build.md)). For a build-time flag, extend `environment.model.ts` and all three environment files.

### How to gate a page on an outage
Add the module to `OutageModules` (must match server data) and use the existing `module-has-outage.guard.ts` on the route (see [parent-spa-shell.md](parent-spa-shell.md)).

## Testing notes

No area-specific test setup was read. Middleware classes are plain classes with constructor-injected services and can be tested by stubbing `next.execute`.

## Related

- [web-auth.md](web-auth.md) — login, MFA (420), cookies, antiforgery on the server.
- [web-host.md](web-host.md) — API error conventions, Swagger.
- [parent-spa-shell.md](parent-spa-shell.md) · [parent-spa-mobile.md](parent-spa-mobile.md) · [parent-spa-auth-onboarding.md](parent-spa-auth-onboarding.md) · [spa-build guide](../guides/spa-build.md)
- [`src/clients/qparents-angular/README.md`](src/clients/qparents-angular/README.md) — dev server, code generation, mobile setup.
