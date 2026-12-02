---
summary: How parents and staff authenticate to the Web host — cookie login, MFA (Ping/stub), authorization policies, download tokens, WS-Fed admin view, password reset and reauthentication.
read-when: Changing login/logout, MFA behaviour, adding or choosing an [Authorize] policy, file-download auth, admin view impersonation, or forgot-password flows in src/Web.
covers: ["src/Web/Controllers/AuthenticationController.cs", "src/Web/Controllers/SessionController.cs", "src/Web/Controllers/TokenController.cs", "src/Web/Controllers/ResetPasswordController.cs", "src/Web/Controllers/AdminViewController.cs", "src/Web/CommonControllerLogic/AuthenticationCommonController.cs", "src/Web/CommonControllerLogic/ResetPasswordCommonController.cs", "src/Web/Infrastructure/Security/**", "src/Web/Infrastructure/Session/**", "src/Web/Services/Mfa/**", "src/Web/Integration/**", "src/Web/Services/PasswordService.cs", "src/Web/Services/IPasswordService.cs", "src/Web/Services/FederatedAuthenticationProvider.cs", "src/Web/Services/IAuthenticationProvider.cs", "src/Web/Services/CaptchaVerifyService.cs", "src/Web/Services/AdminViewService.cs", "src/Web/Services/IAdminViewService.cs", "src/Web/Validators/LoginRequestValidator.cs", "src/Web/Validators/ChangePasswordRequestValidator.cs", "src/Web/Commands/Common/**", "src/Web/AutofacModules/MfaModule.cs", "src/Web/Views/AdminViewPlaceholder.cshtml"]
verified-at: b5be8ea1b
---

# Web authentication & authorization

Parents sign in with email + password (verified by ERA identity management via `IdentityManagement.IUserAuthenticationService`, out of scope), optionally challenged by MFA, and receive an ASP.NET Core auth cookie. Support staff reach the portal only through the WS-Federation "admin view", which impersonates a parent read-only. A third scheme, `DownloadToken`, authenticates file downloads opened outside the SPA's cookie context. Host pipeline/middleware wiring lives in [web-host.md](web-host.md).

## Key files

| File | Responsibility |
|---|---|
| `src/Web/Infrastructure/Security/SecurityExtensions.cs` | `AddQParentsAuthentication` (Cookie default scheme, WS-Fed or mock, DownloadToken scheme) and `AddQParentsAuthorization` (all policies). Called from `src/Web/Startup.cs`. |
| `src/Web/Infrastructure/Security/QParentsPolicies.cs` | Policy name constants used in `[Authorize(Policy = ...)]`. |
| `src/Web/Controllers/AuthenticationController.cs` | `api/authentication`: login, account-owner login, logout, email confirm, `authenticationCheck`, reauthenticate. Thin — sets cookies and delegates. |
| `src/Web/CommonControllerLogic/AuthenticationCommonController.cs` | Login/MFA/audit logic, written with `onSuccess`/`onFailure` callbacks (legacy NancyFX port). |
| `src/Web/Services/Mfa/MfaService.cs` | Chooses SMS vs email challenge, auto-registers MFA users, validates tokens. |
| `src/Web/Integration/Mfa/` | `IMfaApi` with `PingApi` (real) and `StubMfaApi` (accepts fixed codes). |
| `src/Web/AutofacModules/MfaModule.cs` | Picks `StubMfaApi` vs `PingApi` from `MfaOptions.Mode`; registered in `src/Web/Program.cs`. |
| `src/Web/Services/FederatedAuthenticationProvider.cs` | `IAuthenticationProvider.SignIn/SignOut` — builds the parent principal and issues the cookie. |
| `src/Web/Controllers/SessionController.cs` | `GET api/session/downloadToken` — issues a data-protected download token. |
| `src/Web/Infrastructure/Security/DownloadToken/` | Handler, options, defaults (`DownloadToken` scheme and query-param name). |
| `src/Web/Controllers/AdminViewController.cs` | WS-Fed staff entry `/AdminView` → `/AdminView/Login`, `api/AdminView/User`, `api/AdminView/Logout`. |
| `src/Web/Controllers/ResetPasswordController.cs` + `src/Web/CommonControllerLogic/ResetPasswordCommonController.cs` | `api/forgot-password` request/confirm/submit. |
| `src/Web/Commands/Common/ReauthenticateCommand.cs` | MediatR command re-checking a password for sensitive actions (no new cookie). |
| `src/Web/Controllers/TokenController.cs` | `GET api/token/csrf-token` — antiforgery request token for the SPA. |
| `src/Web/Infrastructure/Security/UserIdentity.cs` | Claims wrapper; `IsAdminUser()` checks the `SupportStaff` role. |
| `src/Web/Infrastructure/Session/` | `IQParentsSession` — ASP.NET session store for "details updated" timestamps (not auth state). |

## Flow — parent login (`POST api/authentication/login`)

1. `LoginRequestValidator` → 400 on invalid input.
2. `IUserAuthenticationService.AuthenticateUser` (ERA). "User not activated" or failure → 401 with a `LoginResponse`.
3. Load `User` by QId; missing or `IsDeleted` → 401.
4. If `Mfa.Enabled`:
   - **No `Token` in request** → `MfaService.DetermineRisk`. Sends an SMS (or email if `MfaMedium.Email`/no mobile; falls back to email on daily-limit/invalid-phone). If the Ping trusted-device cookie doesn't mark the device trusted → **420** with an email/mobile challenge (`DeviceTag`, `SessionId`, `IsNewDevice`).
   - **`Token` present** → reCAPTCHA check (`CaptchaVerifyService`), then `MfaService.ValidateToken`; failure → 420.
5. Update last-login audit, write `AuditAction.Login`, `IAuthenticationProvider.SignIn`.
6. Controller sets the JS-readable `IsAuthenticated` cookie and, if returned, the HttpOnly Ping trusted-device cookie (lifetime `Mfa.TrustedDeviceCookieLifeTimeDays`).

Admin view: WS-Fed sign-in → `OnSecurityTokenValidated` adds role `SupportStaff` → `/AdminView?ppaoId&ctrCd&schoolUserId` validates params → `/AdminView/Login` checks the user is an account owner and writes context cookies (`SchoolUserId`, `CentreCode`, `ParentId`, `IsAdminView`) → SPA calls `api/AdminView/User`, which builds the merged parent view and writes admin audit records per student.

## Invariants & gotchas

- Authenticated-by-default (global `AuthorizeFilter`, opt out with `[AllowAnonymous]`) — see [web-host.md](web-host.md).
- **Pick the policy by who may call and whether a download token is acceptable.** `Parent` / `Staff` / `ParentOrStaff` / `TokenNotAllowed` reject `DownloadToken` identities via `RequireAssertion` on `Identity.AuthenticationType`; `ParentWithTokenAllowed*` accept it. A method-level policy is combined with the class-level one (e.g. `AcademicController` adds `TokenNotAllowed`).
- **Status 420 is a client contract** ("Enhance Your Calm", from NancyFX) meaning "MFA challenge / invalid code / captcha failed". Don't change it to 429 — the SPA and mobile app depend on it.
- Cookie auth never redirects: `OnRedirectToLogin`/`OnRedirectToAccessDenied` both return **401**.
- Parent cookie ticket: 20 min, non-persistent, `AllowRefresh = false`. The principal has two identities — a QParents identity (`Qid`, `NameIdentifier`, role `Parent`) and the ERA claims identity, kept separate to avoid claim collisions. `User.Identity.Name` is the QId.
- Download tokens are `IDataProtector("DownloadToken")`-protected JSON of only `Qid`, `QParentsRole`, `NameIdentifier` claims, passed as query param `DownloadToken`, valid 20 min (`ExpiryInMinutes` in `SecurityExtensions`). The handler replaces spaces with `+` before base64 decoding. Data-protection keys must be shared across instances (see [web-host.md](web-host.md)).
- `FederatedAuthenticationOptions.UseMock` (WebCommon; README calls it `UseMockedWsFed`) swaps WS-Fed for `MockAuthenticationHandler` with a fixed fake user and a random QId per process start. `DevAADClaimTransformer` is registered only when the metadata address is Azure AD.
- The comment in `SecurityExtensions` says WS-Fed events don't reliably set the admin-view cookies, so `AdminViewController` sets them again — keep both in sync.
- Admin view only works for **account owners**; delegated-viewer-only users are redirected to `/admin-view/inactive-error`.
- Forgot-password `request` always returns 200 (no account enumeration). `submit` activates users who never confirmed their email by sending `ActivateUserWithConfirmedEmail`.
- Reauthenticate only verifies the password and audits `AuditAction.Reauthenticate`; it does not re-issue the cookie or run MFA.
- CSRF: antiforgery header/cookie `NCSRF`, validated by the built-in `app.UseAntiforgery()` in `src/Web/Startup.cs` and skipped entirely when `Web:SkipCSRF` is set. `ValidateAntiforgeryTokenMiddleware` is not wired in (see [web-host.md](web-host.md)). The parent SPA's Kiota client does not send the `NCSRF` header ([parent-spa-api-session.md](parent-spa-api-session.md)) — confirm whether an endpoint really validates antiforgery before relying on it.
- Session (10 s idle, see [web-host.md](web-host.md)) must not hold auth state.
- `QParentsAspNetCoreSession.SetStudentMedicalConditionsTimestamp` writes to `studentTimestampDictionary`, not the medical dictionary — looks like a bug; confirm before relying on it.

## Recipes

### How to protect a new endpoint
1. Rely on the global filter, or add `[Authorize(Policy = QParentsPolicies.X)]` on the controller/action.
2. If the endpoint is opened by a plain link (PDF/file), use a `...WithTokenAllowed...` policy and have the client append `?DownloadToken=<token>` from `api/session/downloadToken`.
3. For staff-visible data, use `ParentOrStaff` / `ParentWithTokenAllowedOrStaff` and check admin-view access (see [web-student-data.md](web-student-data.md)).

### How to add a new policy
1. Add a constant to `QParentsPolicies.cs`.
2. Add `.AddPolicy(...)` in `AddQParentsAuthorization`, listing schemes explicitly and adding the download-token exclusion assertion if needed.

### How to change MFA behaviour
- Provider choice: `MfaOptions.Mode` (`Stub`/`Ping`) → `MfaModule`. Stub accepts the codes in `StubMfaApi.successTokens` (`111111`, `123123`).
- Channel/fallback rules: `MfaService.DetermineRisk`. Login branching: `AuthenticationCommonController.Login`.
- New `IMfaApi` provider: implement `src/Web/Integration/Mfa/IMfaApi.cs`, add a `MfaMode` value in `src/Web/Config/MfaOptions.cs`, register it in `MfaModule`.

## Testing notes

- Local MFA: set `Mfa.Mode = Stub` and use code `111111` — see README [Running with MFA](README.md#running-with-mfa).
- Local admin view without ADFS: enable the mocked WS-Fed provider — README [WS-Federation Authentication](README.md#ws-federation-authentication) and [Trigger Admin View](README.md#trigger-admin-view).

## Related

- [web-host.md](web-host.md) — pipeline, middleware, data protection, controller pattern.
- [web-onboarding.md](web-onboarding.md) — registration, account-owner invitations, change password on the user profile.
- [web-student-data.md](web-student-data.md) — file downloads that consume download tokens.
- [webadmin-dashboard.md](webadmin-dashboard.md) — WebAdmin's separate auth.
- README: [MFA - PingID](README.md#mfa---pingid-pipp24).
