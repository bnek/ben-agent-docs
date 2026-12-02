---
summary: Parent SPA (qparents-angular) bootstrap, route table and guard stack, shell/navigation, shared UI building blocks and public/static pages.
read-when: Adding or changing a parent SPA route, guard, nav link, home todo, shared component/helper, or a public page (landing, about, maintenance, system alert, contact the school).
covers: ["src/clients/qparents-angular/src/main.ts", "src/clients/qparents-angular/src/index.html", "src/clients/qparents-angular/src/styles.less", "src/clients/qparents-angular/src/app/*.ts", "src/clients/qparents-angular/src/app/*.{html,less}", "src/clients/qparents-angular/src/@types/**", "src/clients/qparents-angular/src/vite-env.d.ts", "src/clients/qparents-angular/src/app/models/**", "src/clients/qparents-angular/src/app/shared/guards/**", "src/clients/qparents-angular/src/app/shared/components/**", "src/clients/qparents-angular/src/app/shared/directives/**", "src/clients/qparents-angular/src/app/shared/helpers/**", "src/clients/qparents-angular/src/app/shared/svgs/**", "src/clients/qparents-angular/src/app/features/shell/**", "src/clients/qparents-angular/src/app/features/home/**", "src/clients/qparents-angular/src/app/features/about/**", "src/clients/qparents-angular/src/app/features/landing-page/**", "src/clients/qparents-angular/src/app/features/maintenance-message/**", "src/clients/qparents-angular/src/app/features/system-alert/**", "src/clients/qparents-angular/src/app/features/contact-the-school-page/**"]
verified-at: 058ffebe3
---

# Parent SPA — shell, routes & shared UI

The parent SPA is an Angular 21 standalone + Ionic app (`src/clients/qparents-angular`) served by `Web` from `wwwroot` (see [web-host.md](web-host.md)) and packaged for mobile via Capacitor ([parent-spa-mobile.md](parent-spa-mobile.md)). This doc covers how the app boots, how routes and guards are wired, the logged-in shell/navigation, home todos, shared UI pieces and the public pages. API client, session/CSRF and outage services are in [parent-spa-api-session.md](parent-spa-api-session.md); feature pages are in their own area docs.

## Key files

| File | Responsibility |
|---|---|
| `src/clients/qparents-angular/src/main.ts` | Entry point: loads runtime config, then `bootstrapApplication(AppComponent)` with router, Ionic, Formio, animations, title strategy and a startup initializer. |
| `src/clients/qparents-angular/src/app/config.routes.ts` | The single route table (`routes`) — every page, guard, resolver and title. |
| `src/clients/qparents-angular/src/app/app.component.ts` | Root component: registers home `TodoProviders`, icons, safe-area CSS vars, admin-view recolouring, deep links, legacy `/#` URL rewrite, analytics page views. |
| `src/clients/qparents-angular/src/app/page-title-strategy.ts` | Sets `document.title` from route `title` and announces "Navigated to X page" via `LiveAnnouncer` (a11y). |
| `src/clients/qparents-angular/src/app/features/shell/shell.component.ts` | Logged-in layout: Ionic split pane + menu, `SiteHeaderComponent`, desktop `NavLinksComponent`, `MobileNavComponent`. |
| `src/clients/qparents-angular/src/app/features/shell/navigation/navigation-links.service.ts` | Static `navLinks` array + `NavigationLinksService.filteredNavLinks$` (filters by user condition and features). |
| `src/clients/qparents-angular/src/app/shared/guards/` | Functional guards (`CanActivateFn` / `CanMatchFn`); factories for outage and feature checks. |
| `src/clients/qparents-angular/src/app/features/home/todos/todo-provider.ts` | `TodoProviders` injection token + `TodoProvider` interface for the home to-do list. |
| `src/clients/qparents-angular/src/app/configuration.ts` | Compile-time constants: feature name strings (`FEATURES`), cookie/header names, store URLs, T&C labels. |
| `src/clients/qparents-angular/src/app/models/` | Client models; `enums.ts` holds `Feature` (numeric) + `featureDescription()` (string). Import via `app/models` (`index.ts`). |
| `src/clients/qparents-angular/src/app/shared/components/site-header/` | Header; hosts `<app-system-alert />`. |

## Flow — startup and navigation

1. `main()` creates `ConfigurationService`, awaits `loadConfiguration()`, then provides that instance via `useValue` — config is available synchronously everywhere.
2. `bootstrapApplication` registers `provideRouter(routes, withComponentInputBinding(), withInMemoryScrolling(...))`, so route params/data/resolved values bind straight to component `input()`s.
3. Environment initializer (fire-and-forget, errors only logged): web-only `DataContext.maybeSignInAdmin()`, `CsrfTokenService.ensureCsrfToken`, then if the auth cookie says logged in, `verifyAuthenticated()` — on failure `clearAuthentication()`.
4. Router evaluates guards. Root `""` → `ShellComponent` behind `enforcedIsLoggedInGuard` (redirects to `/login?returnUrl=…`). Inside, a group with `acceptedTermsAndConditionsGuard` + `enforcedHasCompletedAccountGuard` holds the main pages; `profile`, T&C, `complete-your-account/*` and `about/*` are siblings with lighter guard sets.
5. Per route, `moduleHasOutageGuard("System", "Student", …)` asks `OutageCheckerService` for an `"outage"` → navigates to `/maintenance?id=…[&studentId=…]` and blocks; otherwise checks `"alert"` (non-blocking; seen alerts stored in localStorage by outage id) and allows.
6. `getUserHasRequiredFeatureGuard(Feature.X)` checks `EnrolmentsService.studentEnrolments$` for the feature string and redirects to `""` if no enrolment has it.
7. Unknown URLs (`**`) redirect to `""` if authenticated, else `login` (mobile) or `landing` (web).

## Invariants & gotchas

- **Do not rename emailed-link routes.** `onboarding/verify-invitation/:code` and `onboarding/delegate-invitation/:code` are in sent emails; `registration/account-owner/invitation/:code` and `registration/delegated-viewer/invitation/:code` are legacy redirects to them. `AppComponent.redirectOldAngularRoutes` strips leading `/#` from old AngularJS bookmarks. `login/confirmResetPassword` redirects to `changeForgottenPassword` keeping query params.
- **Two feature vocabularies.** Guards and nav use the numeric `Feature` enum (`models/enums.ts`); enrolment data and many features use strings from `FEATURES` in `configuration.ts`. They meet via `featureDescription()` — note `Feature.ConsentManagement` ↔ `"Consent Requests"`. Adding a feature means updating both.
- **Guard order is significant**: outage guards may navigate away; put `moduleHasOutageGuard` before guards that hit the API when outage should win. `canActivateChild` on a parent applies to all children (e.g. `profile`, `consent-requests`).
- **Pre- and post-login copies** of accessibility/privacy/T&C exist: root routes (`enforcedIsLoggedOutGuard`, `data.postLogin: false`) vs `about/*` inside the shell (`postLogin: true`). Change both.
- **Route `title` is required for a11y** — `PageTitleStrategy` announces it; routes without a title (e.g. `attendance`, `consent-requests` root) announce nothing.
- `profile/change-*` use `notAdminViewGuard` — staff "admin view" sessions must not change parent credentials. Admin view also recolours `--ion-color-primary*` in `AppComponent.ngOnInit`.
- `app.module.ts` is **not imported anywhere** (legacy AngularJS-era providers with a TODO to migrate); `configuration.LOCALHOST_DEV.ts` is likewise unreferenced. Don't add providers there — use `providedIn: "root"` or `main.ts`.
- Analytics: page views strip EQ IDs with `/\/\d{10}\w/` before sending (privacy). Keep student IDs out of URLs in other shapes, or extend that regex.
- `ShellComponent.excludeLinks` filters `routerLink === "/profile"` but the nav entry is `"profile"` (no slash), so it currently matches nothing — check before relying on it.
- Show/hide template content per platform with `PlatformRestrictionDirective` (`shared/directives/`, takes `DevicePlatforms`); in code branch on `DeviceService.isMobileApp` ([parent-spa-mobile.md](parent-spa-mobile.md)).
- Path aliases `@/*` → `src/*` and `app/*` → `src/app/*` (`tsconfig.json`); both are used. Component selector prefix `app`, styles in LESS (`angular.json`).

## Recipes

### How to add a page
1. Create a standalone component under `src/app/features/<feature>/` (LESS, `app-` selector).
2. Add a route in `config.routes.ts` inside the right group (usually the completed-account group under `ShellComponent`); set `title`.
3. Add `canActivate: [moduleHasOutageGuard("System", "Student", …)]` with the relevant outage modules, and `getUserHasRequiredFeatureGuard(Feature.X)` if feature-gated.
4. Use `resolve: { … }` + `input()`s for preloaded data (component input binding is on).
5. Add a nav entry (below) if it should appear in the menu.

### How to add a nav link
1. Append to `navLinks` in `navigation-links.service.ts` with `routerLink`, an icon registered in `shared/helpers/icons.ts` (`addQParentsIcons`), `label`.
2. Gate with `requiredAnyFeatures` and/or `condition({ user, userHasAcceptedQpaoTermsAndConditions })`; add `countFunc`/`totalAmountFunc` for badges (they run in an injection context, so `inject()` is allowed).

### How to add a home to-do type
1. Implement `TodoProvider.getTodos$()` returning `GenericTodo` (`component` + `inputs` + `date`) — example: `features/payments/paymentsTodoProvider.service.ts`.
2. Register it as a `multi: true` provider for `TodoProviders` in `AppComponent.providers`.

### How to add a guard
Write a functional `CanActivateFn` in `src/app/shared/guards/` using `inject()`; for parameterised guards return a factory (pattern: `moduleHasOutageGuard(...modules)`, `getUserHasRequiredFeatureGuard(feature)`). Both styles exist: `getUserHasRequiredFeatureGuard` returns a `RedirectCommand`; `enforcedIsLoggedInGuard` and `moduleHasOutageGuard` call `router.navigate` and return `false`.

## Testing notes

Specs are sparse and use `TestBed.configureTestingModule` (e.g. `src/app/app.component.spec.ts`, `src/app/features/landing-page/landing-page.component.spec.ts`). Commands (`ng test`, `ng lint`) are in `package.json`; see [spa-build.md](../guides/spa-build.md).

## Related

- [parent-spa-api-session.md](parent-spa-api-session.md) — config loading, CSRF/session, `OutageCheckerService`, admin view
- [parent-spa-mobile.md](parent-spa-mobile.md) — Capacitor, deep links, safe area, app-update route
- [parent-spa-auth-onboarding.md](parent-spa-auth-onboarding.md) — login, onboarding, complete-your-account, T&C guards
- [web-host.md](web-host.md) · [web-auth.md](web-auth.md) · `src/clients/qparents-angular/README.md`
