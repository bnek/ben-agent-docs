---
summary: Parent SPA login (reCAPTCHA, MFA, biometrics, session expiry), the logged-out onboarding/registration wizard, complete-your-account + GreenID identity verification, forgot/reset password and terms-and-conditions acceptance.
read-when: Changing the login page or MFA prompt, the create-account wizard steps, invitation-code / delegate-invitation entry, mobile verification, ID verification, password reset, or T&C acceptance screens in qparents-angular.
covers: ["src/clients/qparents-angular/src/app/features/login/**", "src/clients/qparents-angular/src/app/features/onboarding/**", "src/clients/qparents-angular/src/app/features/complete-your-account/**", "src/clients/qparents-angular/src/app/features/forgot-password/**", "src/clients/qparents-angular/src/app/features/terms-and-conditions/**"]
verified-at: 058ffebe3
---

# Parent SPA — login, onboarding & account completion

Everything a parent sees before reaching the logged-in home: logging in, creating an account (optionally from an emailed invitation), verifying a mobile number, accepting terms and conditions, resetting a password, and the post-login "complete your account" flow (GreenID identity verification, then linking to OneSchool). Routes and guards are declared in `src/clients/qparents-angular/src/app/config.routes.ts` (owned by [parent-spa-shell.md](parent-spa-shell.md)); every API call goes through `QParentsApiService` ([parent-spa-api-session.md](parent-spa-api-session.md)). Server side: [web-auth.md](web-auth.md), [web-onboarding.md](web-onboarding.md).

## Key files

All paths under `src/clients/qparents-angular/src/app/features/`.

| File | Responsibility |
|---|---|
| `login/login-page/login-page.component.ts` | Login page and orchestration: biometric auto-login, MFA retry, error mapping, where to go after login |
| `login/login.service.ts` | `login()` (reCAPTCHA → clear session → API login → `verifyAuthenticated` → `flagSignedIn`), plus native biometric credential storage |
| `login/recaptcha.service.ts` | Loads Google reCAPTCHA v3 script with the configured site key, `execute()` retries once after reset, throws `RecaptchaTokenError` |
| `login/mfa-input/`, `login/login-form/` | MFA code entry (`addInvalidTokenError()`), email/password form |
| `login/session-expiry-message/session-expiry-message.component.ts` | Global modal (mounted in `app.component.ts`) shown when the session expires (`userSignedOut$` with `type === "signOut"`) |
| `onboarding/onboarding-shell/onboarding-shell.component.ts` | Wizard layout; page title from the leaf route `title`; step indicator |
| `onboarding/account-creation-steps.service.ts` | `stepTemplates` maps URL prefixes → step number/title ("2 of 4") |
| `onboarding/create-account.service.ts` | Root singleton holding wizard state (form model, invitation code, agreed T&C keys, MFA result) and calling `createUser` |
| `onboarding/delegate-viewer-invitation.service.ts` | Holds the delegated-viewer invitation for the rest of the session (used by create-account *and* login) |
| `onboarding/verify-mobile/verify-mobile.component.ts` | Modal: `startMfaSession` → `verifyMfaSession` → emits `IMfaSessionResult` with `mfaSessionKey` |
| `onboarding/{do-you-have-an-invitation-code,is-this-you,delegate-viewer/is-this-you-delegate,check-school,terms-and-conditions,create-account,account-created}/` | One component per wizard step |
| `complete-your-account/complete-your-account.component.ts` | Post-login checklist; auto-calls `associateWithOneSchool()` once the user is DVS-verified but not linked |
| `complete-your-account/verify-identity/verify-identity.component.ts` | Injects GreenID scripts/CSS from `dvsHost` and runs the "continue" verification flow |
| `forgot-password/reset-password.service.ts` | `initiatePasswordReset(email)` and `submitPasswordReset(token, email, password)` |
| `terms-and-conditions/terms-and-conditions.service.ts` | Accepted/pending T&C streams (refreshed on sign-in, cleared on sign-out), onboarding/upgrade T&C fetch, `agreeToTermsAndConditions` |
| `terms-and-conditions/terms-and-conditions-sanitiser.service.ts` | Sanitises server-supplied T&C HTML before rendering |

## Flow

**Login** (`/login`, guarded by `enforcedIsLoggedOutGuard` + `moduleHasOutageGuard("System")`):
1. `ngOnInit` checks network (offline message), on mobile runs `PlatformService.checkVersion()`, initialises reCAPTCHA, then tries biometric auto-login (skipped when `?logout=true`).
2. `loginAttempt()` → `LoginService.login()`. The same `login` signal is re-submitted for MFA, carrying `mfaSessionId` and the token.
3. `loginFailed()` maps errors: **401** → server message; **420 with `invalidCode`** → invalid-code error on the MFA input; **420** → store `mfaSessionId`/`isNewDevice`/`mfaMedium` and show the MFA input (HTTP 420 = MFA challenge, see [web-auth.md](web-auth.md)); anything else → "Something went wrong" + `ensureCsrfToken` refresh.
4. On success: offer to save biometric credentials (mobile), register push token, then navigate — pending delegate invitation → `/students/add-delegate-student/:code`; else `DeepLinkService.consumePendingNavigation()` or `?returnUrl`; else `/`.

**Onboarding wizard** (`/onboarding/*`, logged-out only, wrapped in `OnboardingShellComponent`):
1. `invitation-code` — no code → `check-school`; valid code → `registration/account-owner/invitation/:code`, a legacy redirect to `verify-invitation/:code`.
2. `verify-invitation/:code` (`IsThisYouComponent`) — "already have an account" → `login`; otherwise → `terms-and-conditions` with `?invitationCode=` (cleared if the name doesn't match).
   `onboarding/delegate-invitation/:code` (outside the shell, `hasDelegateInvitationGuard`) loads the delegated-viewer invitation, then → `terms-and-conditions`.
3. `check-school` — school search; unsupported school opens a modal, otherwise → `terms-and-conditions`.
4. `terms-and-conditions` — fetches T&C for `AccountType.DelegateViewer` or `QParentsAccountOwner`, stores agreed keys in `CreateAccountService`, → `create-account` (`queryParamsHandling: "preserve"`).
5. `create-account` — with a mobile number, opens `VerifyMobileComponent` first and only calls `createAccount()` after a successful MFA result; otherwise creates directly. → `account-created`.

**After login**: `acceptedTermsAndConditionsGuard` routes users with outstanding T&C to `pending-terms-and-conditions` / `add-terms-and-conditions` (account-upgrade T&C). `complete-your-account` shows the steps; `verify-identity` returns to it on `VERIFIED`/`VERIFIED_WITH_CHANGES`, offers "skip" on `IN_PROGRESS`, and calls `skipIdVerification()` on failure or cancel.

**Password reset**: `/login/forgotPassword` → email link → `/login/confirmResetPassword` (redirect that keeps the query params) → `/login/changeForgottenPassword` (`ResetPasswordComponent`).

## Invariants & gotchas

- **Don't rename emailed URLs** (invitation, delegate-invitation, legacy `registration/*` redirects, `login/confirmResetPassword`) — full list in [parent-spa-shell.md](parent-spa-shell.md).
- Wizard state lives in **root singletons** (`CreateAccountService`, `DelegateViewerInvitationService`, `InvitationCodeService`), not in the route. A hard refresh loses it: `create-account` sends users back to `invitation-code` if no T&C were agreed. `createAccount()` clears the model and the delegate invitation on success only.
- The invitation code reaches `create-account` through the `invitationCode` query string, read from `window.location` rather than `ActivatedRoute`. Keep `queryParamsHandling: "preserve"` on the T&C → create-account hop.
- Bug: `create-account.component.ts` navigates to the literal string `"${this.invitationCode}"` (plain quotes, not a template literal) when the name doesn't match. Fix it if you touch that path.
- `confirmEmail`/`confirmationPassword` are copied from `email`/`password` client-side; the server still expects both.
- `createUser` errors arrive as JSON in `error.message`; only `emailAlreadyRegistered` is handled specifically.
- `DelegateViewerInvitationService.invitationResponse` also changes **login**: if set, a successful login goes to add-delegate-student rather than `returnUrl`.
- reCAPTCHA: with no site key configured, `execute()` returns `""` and login proceeds without a token; `initialize()` rejects instead. Login uses action `"login"`.
- Mobile only: logging in as the App Store review account (`handleMobileLoginAccount`) switches the API base URL via `updateBaseUrlForMobile` and refreshes CSRF. Biometric credentials are keyed by `ConfigurationService.serverUrl`.
- T&C titles and checkbox labels come from `TERMS_AND_CONDITIONS_TITLES` / `TERMS_AND_CONDITION_LABELS` in `app/configuration`, keyed by the upper-cased prefix of the T&C key before the first `-`. A new T&C type needs entries there.
- Always render T&C HTML through `TermsAndConditionsSanitiserService`.
- `complete-your-account` routes have `enforcedHasNotCompletedAccountGuard` commented out, so completed users can still open them.
- GreenID scripts are loaded at runtime from the server-supplied `dvsHost`. With no DVS config, or if the scripts fail to load, the page navigates to `/`.

## Recipes

### How to add an onboarding wizard step
1. Create the component under `features/onboarding/<step>/`.
2. Add a child route under `onboarding` in `config.routes.ts` with a `title` (the shell shows it as the page heading).
3. Add a `stepTemplates` entry in `onboarding/account-creation-steps.service.ts` (`urlStartsWith`, `stepNumber`, `stepTitle`). The total step count is the highest `stepNumber`.
4. Keep any state in `CreateAccountService` (and send it in `createAccount()`'s `CreateAccountRequest`), then update the previous step's `router.navigate` target.

### How to handle a new login error status
Add a branch in `LoginPageComponent.loginFailed()`. Read the response shape from the Kiota `LoginResponse` model (generated; see [parent-spa-api-session.md](parent-spa-api-session.md)).

### How to add a new T&C type
Add title/label entries keyed by the key prefix in `app/configuration`. The server decides which keys are onboarding, upgrade or pending.

## Testing notes

There are no spec files under these feature folders. For general SPA test setup see [../guides/spa-build.md](../guides/spa-build.md).

## Related

- [parent-spa-shell.md](parent-spa-shell.md): routes, guards (`enforcedIsLoggedOutGuard`, `acceptedTermsAndConditionsGuard`, `hasDelegateInvitationGuard`)
- [parent-spa-api-session.md](parent-spa-api-session.md): `QParentsApiService`, `DataContext`, CSRF, `InvitationCodeService`, `IdVerificationService`
- [parent-spa-mobile.md](parent-spa-mobile.md): biometrics, push registration, deep links, app-version gate
- [parent-spa-profile-delegates.md](parent-spa-profile-delegates.md): add-students / add-delegate-student after login
- [web-auth.md](web-auth.md), [web-onboarding.md](web-onboarding.md): server endpoints
