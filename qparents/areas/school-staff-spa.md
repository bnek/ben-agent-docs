---
summary: React/MobX school-staff SPA hosted by WebAdmin — composition root, model→event→handler wiring, routing, API client, token refresh/logout, permissions, announcements UI.
read-when: Changing any screen, handler, route, permission check or API call in the school-staff announcements SPA (src/clients/WebAdmin.SchoolStaffUi).
covers: ["src/clients/WebAdmin.SchoolStaffUi/src/**", "src/clients/WebAdmin.SchoolStaffUi/vite.config.ts", "src/clients/WebAdmin.SchoolStaffUi/typings.d.ts"]
verified-at: 058ffebe3
---

# School-staff SPA (WebAdmin.SchoolStaffUi)

Vite + React 18 + MobX 6 + MUI 5 single-page app that school staff use to search, compose, publish, withdraw and delete announcements to parents. It is built into `src/WebAdmin/wwwroot/dist` and served by WebAdmin under `/school-staff-ui`; the WebAdmin controllers, `SchoolStaffUser` policy and host view are in [webadmin-school-staff.md](webadmin-school-staff.md). Build/serve/codegen across SPAs: [guides/spa-build.md](../guides/spa-build.md).

## Key files

All paths relative to `src/clients/WebAdmin.SchoolStaffUi/`.

| File | Responsibility |
|---|---|
| `src/main.tsx` | Entry: renders `StaffUiThemeProvider` → `Shell` → `RouterProvider`; imports models/routing from `main-di.ts`. |
| `src/main-di.ts` | Hand-written composition root (top-level `await Configuration.load()`): creates `ApiClient`, page models, `Router`, `AuthenticationTokenRefresher`, handler factories, and assigns every model/service event to a handler. |
| `src/services/routing/routing.tsx` | `configureRouting(...)` — route strings (all under `/school-staff-ui`) and `createBrowserRouter` table; page models passed in as props. |
| `src/services/routing/Router.ts` | Typed navigation wrapper (`router.announcement.goTo({announcementId})`, `.isActive()`, `.getParameters()`); raises `onRouteChanged`. |
| `src/services/api/ApiClient.ts` | One method per backend call, wrapping the generated `Api` client in `track(...)`. |
| `src/services/api/ApiClientBase.ts` | `track()`: loading ref-count events, 401 → refresh + single retry → `onUnauthorised`, other errors → `onError`. |
| `src/services/api/swagger/qParentsAdminDashboardApi.ts` | **Generated** swagger client + DTO types — do not edit. |
| `src/services/authentication/AuthenticationTokenRefresher.ts` | Session expiry timer and popup re-login. |
| `src/configuration/configuration.ts` | Runtime config: `/dist/config.json` (`dashboardUrl`) + `VITE_API_*` paths from `src/.env`. |
| `src/common/permissions/AnnouncementPermissions.ts` | Role → capability mapping and status-based action rules (`Permissions.announcement`). |
| `src/common/hooks.ts` | `useModel(model)` — calls `model.mounted()` / `unmounted()` from `useEffect`. |
| `src/components/announcementPage/AnnouncementPageModel.ts` | Edit/view page orchestrator; owns child models (edit, view, recipients, history, confirm dialog). |
| `src/handlers/*Handler.ts` | One class per use case with a `handle(e?)` method; constructor-injected services/models. |

## Architecture: model → event → handler

- **Models** (`src/components/<feature>/<Feature>Model.ts`) are MobX `makeAutoObservable` classes implementing `IModel` (`mounted`/`unmounted`), optionally `ILoadingModel` (`setIsLoading`) and `IPermissionModel` (`setPermissions`). They hold UI state and expose a `public readonly events = { onX: (e) => event(e) }` object of no-op defaults (`helpers/eventHelpers.ts`).
- **Views** (`<Feature>.tsx`) are `observer(...)` components taking `props.model`, calling `useModel(props.model)`; they call model methods, never the API.
- **Handlers** do the side effects: call `ApiClient`, push results back with model setters (`setAnnouncement`, `setLookups`, …), navigate via `Router`, show toasts/loading via `ShellModel`.
- **Wiring** is only in `main-di.ts`: `model.events.onX = async (e) => await getXHandler().handle(e)`. Handlers are instantiated per event via factory lambdas, so they must be stateless.
- Model-to-model events (e.g. `AnnouncementEditModel.events.onRecipientGroupChanged`) are wired inside the parent model's constructor, not in `main-di.ts`. Exception: the non-recipient emails callback is set via `announcementPageModel.setGetNonRecipients(...)`.
- `models[]` in `main-di.ts` is broadcast to by `ApiClientLoadingHandler` and `GetUserHandler`, which duck-type via `helpers/modelHelpers.ts` (`typeof model.setIsLoading/setPermissions === 'function'`).

## Flow

**Startup / session**
1. `Configuration.load()` fetches `/dist/config.json`; `ApiClient.baseUrl = dashboardUrl`.
2. `Shell` mounts → `shellModel.events.onGetUser` → `GetUserHandler`: `GET` current user, `shellModel.setUser`, builds `new Permissions(user.permissions)` and pushes to every permission model, starts `AuthenticationTokenRefresher` with `user.maxAgeExpires` / `warnMaxAgeExpiry`.
3. Refresher checks every 10 s. Inside the warn window it opens a popup at `loginPath?returnUrl=<origin><loginReturnPath>` (OIDC challenge). The popup lands on `/school-staff-ui/login-complete` → `LoginCompleteModel` → `CompletedAuthenticationTokenRefreshHandler` posts `login-successful` to `window.opener` → opener closes popup and re-runs `GetUserHandler` (restarts timer). Expired (> 5 s grace) → `LogOutHandler` (`window.location.href = logoutPath`).
4. Any API 401 → `refreshAuthenticationToken()` (GET `apiBaseUrl + VITE_API_AUTHENTICATION_TOKEN_REFRESH_PATH`) then one retry; retry failure → logout.

**Announcement page** (`/school-staff-ui/announcement/:announcementId?`, no id = new)
1. `mounted()` resets children → `onGetLookups` → `GetAnnouncementLookupsHandler` (student filters: classes, excursions, year levels) → `setLookups` → `onGetAnnouncement` → `GetAnnouncementHandler` reads id from `router.announcement.getParameters()` → `setAnnouncement` → recipients fetch.
2. Recipients: existing announcement → recipient details by id; new → student search by year level / class / excursion instances (re-fetched on `onRecipientGroupChanged`).
3. Save/publish/withdraw/delete go through `ConfirmDialogModel` (except plain save) then the matching handler; `publish()` saves first (`save(true)` → `?publish=true`) if the edit model `hasChanges`. Save of a new announcement navigates to its new id.

## Invariants & gotchas

- `ApiClient` methods return `null` (or a default) on failure — `track` swallows errors after raising `onError`. Handlers must null-check.
- `ApiClientBase.track` does not `await` `refreshAuthenticationToken()` before retrying, so the retry can race the refresh.
- Role capabilities (`canSendToSchool/YearLevel/Cohort`, `canCreateNew`) check role names (`ExecutivePrincipal`, `QParent_Administrator`, `Level1`–`Level6`); status rules (`canEdit`, `canPublish`, `canDelete`, `canWithdraw`, `canView`) check **only** status. The server enforces real authorization — see [webadmin-school-staff.md](webadmin-school-staff.md). Keep role lists in sync with the server-side announcement authorization handlers. `canManage()` is currently unused.
- `Permissions` starts empty until `GetUserHandler` completes — UI gated on roles is hidden on first render.
- `AnnouncementPageModel.setAnnouncement` temporarily detaches `onRecipientGroupChanged` while populating the edit model to avoid duplicate recipient fetches — keep that pattern when adding child-model events.
- `vite.config.ts`: `root: "src"`, `base: "/dist"`, `appType: "custom"`, output `../../../WebAdmin/wwwroot/dist` with `manifest: true` and `emptyOutDir` — WebAdmin reads the manifest; don't change `base`/`outDir` without updating the host. Runtime config must stay at `src/public/config.json` (served as `/dist/config.json`).
- Route prefix `/school-staff-ui` must match the WebAdmin SPA controller route.
- Don't edit `services/api/swagger/*`; regenerate with `scripts/GenerateApiClients.ps1` (uses `scripts/GenerateTypescriptApiClient.ps1` / `swagger-typescript-api`).
- `src/.env` holds the `VITE_API_*` paths; don't add secrets there — it is bundled into client JS.

## Recipes

### How to add an action on an existing page
1. Add an event type in `src/components/<page>/events/<Name>Event.ts` and an `onX` entry in the model's `events`.
2. Add a model method that validates/permission-checks then raises `this.events.onX(...)`.
3. Add `src/handlers/<Name>Handler.ts` with constructor-injected deps and `handle(e)`; add the API call to `ApiClient.ts` wrapped in `track(...)` if needed.
4. In `main-di.ts`: add a `getXHandler` factory and `model.events.onX = async (e) => await getXHandler().handle(e)`.

### How to add a page
1. Create `<Page>Model.ts` (implement `IModel`, plus `ILoadingModel`/`IPermissionModel` if relevant) and `<Page>.tsx` (`observer` + `useModel`).
2. Add the route in `routing.tsx` (`configureRouting` param + route string + router entry) and a `RouteWith(out)Parameters` property in `Router.ts` (constructor arg).
3. In `main-di.ts`: instantiate the model, add it to `models[]`, pass it to `configureRouting`/`Router`, and wire its events.

### How to call a new backend endpoint
1. Add the endpoint in WebAdmin ([webadmin-school-staff.md](webadmin-school-staff.md)), regenerate the swagger client.
2. Add a method to `ApiClient.ts` using `this.track(() => this.http.api.<op>(...), "<description>")`; the description becomes the error message `Failed to <description>`.

## Testing notes

No test runner or test files in this package; verification is `tsc` (via `vite-plugin-checker` in dev and `tsc -b` in `npm run build`) and `npm run lint`.

## Related

- [webadmin-school-staff.md](webadmin-school-staff.md) — API controllers, policy, SPA host view
- [webadmin-dashboard.md](webadmin-dashboard.md) — WebAdmin login/claims
- [guides/spa-build.md](../guides/spa-build.md) — build, dev server, codegen
- [Package README](src/clients/WebAdmin.SchoolStaffUi/README.md)
