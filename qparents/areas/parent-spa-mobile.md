---
summary: How the parent SPA runs as the Capacitor iOS/Android app — native config, device/platform services, push notifications, deep links and the app-update gate.
read-when: Changing anything that behaves differently in the mobile app, native project config, push notifications, deep/universal links, or the minimum-version gate.
covers: ["src/clients/qparents-angular/capacitor.config.ts", "src/clients/qparents-angular/config.xml", "src/clients/qparents-angular/trapeze-config.yml", "src/clients/qparents-angular/run-ios.sh", "src/clients/qparents-angular/local-deep-link-test.html", "src/clients/qparents-angular/android/**", "src/clients/qparents-angular/ios/**", "src/clients/qparents-angular/src/config/capacitor/**", "src/clients/qparents-angular/src/.well-known/**", "src/clients/qparents-angular/src/app/shared/components/capacitor-events/**", "src/clients/qparents-angular/src/app/features/mobile-app-update/**", "src/clients/qparents-angular/src/app/shared/services/DeviceService.ts", "src/clients/qparents-angular/src/app/shared/services/PlatformService.ts", "src/clients/qparents-angular/src/app/shared/services/NetworkService.ts", "src/clients/qparents-angular/src/app/shared/services/PreferencesService.ts", "src/clients/qparents-angular/src/app/shared/services/PushNotificationsRegistrationService.ts", "src/clients/qparents-angular/src/app/shared/services/pushnotifications.service.ts", "src/clients/qparents-angular/src/app/shared/services/deep-link.service.ts", "src/clients/qparents-angular/src/app/shared/services/native-settings-launcher.service.ts", "src/clients/qparents-angular/src/app/shared/services/app-state-change.service.ts"]
verified-at: 058ffebe3
---

# Parent SPA — mobile (Capacitor)

The "mobile app" is the same `qparents-angular` SPA packaged with Capacitor 8 (`android/`, `ios/App` via SPM). This area covers the native shells, the services that branch on "am I native?", push notifications, deep/universal links, and the forced-upgrade screen. Server endpoints (`api/versions/*`, `api/pushnotification/*`) are in [consent-notifications.md](consent-notifications.md); runtime config loading and the API client are in [parent-spa-api-session.md](parent-spa-api-session.md).

## Key files
| File | Responsibility |
|---|---|
| [capacitor.config.ts](src/clients/qparents-angular/capacitor.config.ts) | `appId`, `webDir: dist/qparents-angular/browser`, `androidScheme: https`, `hostname: localhost`, status bar / edge-to-edge colours. |
| [src/config/capacitor/config.json](src/clients/qparents-angular/src/config/capacitor/config.json) | Runtime config bundled into the app (`SERVER_URL`, `RECAPTCHA_API_KEY`); copied to the output root by the `capacitor`/`capacitorDebug` Angular configs. |
| [trapeze-config.yml](src/clients/qparents-angular/trapeze-config.yml) | Pipeline-time rewrite of version/build number, bundle ID/package name and deep-link host in the native projects. |
| [DeviceService.ts](src/clients/qparents-angular/src/app/shared/services/DeviceService.ts) | `isMobileApp` (`Capacitor.isNativePlatform()`), platform, device/app info, push-permission and biometric status observables. |
| [PlatformService.ts](src/clients/qparents-angular/src/app/shared/services/PlatformService.ts) | `checkVersion()` — minimum-version gate. |
| [deep-link.service.ts](src/clients/qparents-angular/src/app/shared/services/deep-link.service.ts) | Handles custom-scheme and universal links, plus push-tap routes. |
| [pushnotifications.service.ts](src/clients/qparents-angular/src/app/shared/services/pushnotifications.service.ts) | Capacitor push plugin: permission, native registration, token storage, received/tapped handlers. |
| [PushNotificationsRegistrationService.ts](src/clients/qparents-angular/src/app/shared/services/PushNotificationsRegistrationService.ts) | Sends the token to the API (`registerToken` / `unregisterToken`). |
| [capacitor-events.component.ts](src/clients/qparents-angular/src/app/shared/components/capacitor-events/capacitor-events.component.ts) + [app-state-change.service.ts](src/clients/qparents-angular/src/app/shared/services/app-state-change.service.ts) | Resume handling (`App.appStateChange`). |
| [mobile-app-update.component.ts](src/clients/qparents-angular/src/app/features/mobile-app-update/mobile-app-update.component.ts) | `/update/:versionInfo` screen with store links. |
| [PreferencesService.ts](src/clients/qparents-angular/src/app/shared/services/PreferencesService.ts), [NetworkService.ts](src/clients/qparents-angular/src/app/shared/services/NetworkService.ts), [native-settings-launcher.service.ts](src/clients/qparents-angular/src/app/shared/services/native-settings-launcher.service.ts) | Thin wrappers: Capacitor Preferences (biometric-credential flags), Network status, opening the OS notification settings. |
| [AndroidManifest.xml](src/clients/qparents-angular/android/app/src/main/AndroidManifest.xml), [App.entitlements](src/clients/qparents-angular/ios/App/App/App.entitlements), [Info.plist](src/clients/qparents-angular/ios/App/App/Info.plist) | App-link intent filter / associated domains, `qparents` URL scheme, `aps-environment`, permission strings. |
| [src/.well-known/](src/clients/qparents-angular/src/.well-known/) | `apple-app-site-association` and `assetlinks.json`, copied to `.well-known/` in the build and served by Web ([web-host.md](web-host.md)). |

## Flow
**Startup:** `AppComponent.ngOnInit` calls `DeepLinkService.init()` and renders `<app-capacitor-events>`. `init()` exits on web. On native it subscribes to `appUrlOpen` and handles `App.getLaunchUrl()` once.

**Deep link** (`handleUrl`):
1. Accept `qparents://…` or `http(s)` whose host ends with an `allowedHosts` entry (`qparents.qld.edu.au`, `.devtunnels.ms`) or the current host.
2. Normalise to an internal path (`qparents://attendance` → `/attendance`).
3. `/onboarding…` is opened externally via `AssetService.openUrlOnMobile` (temporary, see code comment).
4. If authenticated or the path is in `canAccessWhenLoggedOut`, navigate inside `NgZone`. A failed launch navigation falls back to `/`.
5. Otherwise store `pendingNavigation` and go to `/login`. After sign-in, login-page reads it with `consumePendingNavigation()` before `returnUrl`.

**Push:** login-page calls `PushNotificationsRegistrationService.registerToken()`. This requests permission, calls `PushNotifications.register()`, stores the token in localStorage (`PushNotificationToken`) and POSTs it after a 1 s debounce. Receiving or tapping a notification with `data.routePath` (iOS: `data.aps.alert.data.routePath`) calls `DeepLinkService.handleRoutePath`. The user profile page calls `unregisterToken()`.

**Resume** (`AppStateChangeService.handleAppStateChange(true)`): shows the full-screen loading pane, refreshes push and biometric status, then calls `ensureCsrfToken` + `getAuthenticationCheck`. If that fails, it calls `dataContext.flagSignedOut(true)`. Last, it runs `PlatformService.checkVersion()`.

**Version gate:** `checkVersion()` only runs when native, online and not in an outage. It reads `getMinimumApiVersion().additionalData.ios|android` and compares dotted numeric versions, zero-extended. If the app is older, it navigates to `/update/{current}|{target}`. `MobileAppUpdateComponent` splits that value, shows the store link from `APPLE_STORE_APP_PAGE` / `GOOGLE_PLAY_APP_PAGE` (`src/app/configuration.ts`) and calls `recordMobileAppNeedsUpgrade`.

## Invariants & gotchas
- **Branch on `DeviceService.isMobileApp`, not on `getPlatform()`.** Non-DI code (CookieService, DataContext, LocalStorageService, login.service…) imports the module singleton `deviceService`. Keep the singleton export and the class in sync.
- `/update` takes **one** route param holding `current|target`. The anonymous-route detection only supports one parameter (comment in `PlatformService`).
- When you add a public (logged-out) route that deep links must reach, also add it to `canAccessWhenLoggedOut` in `deep-link.service.ts`. Otherwise the link is parked until the user logs in.
- A new universal-link host must be added in four places: `allowedHosts`, the Android intent filter, the iOS associated domains, and `trapeze-config.yml` `DEEPLINK_HOST`. The source native files hard-code the UAT host, and trapeze rewrites it per environment in the pipeline.
- Paths excluded from app links (`/api/*`, `/content/documents/*`, `/registration/*`, `/onboarding/*`) must match in **both** `.well-known` files. The AASA `appID` is blank in source (filled outside the repo — don't commit team IDs).
- Trapeze removes `android:networkSecurityConfig` for pipeline builds, so the local network-security config (`res/xml/network_security_config.xml`) only affects dev builds.
- The default bundle IDs differ: iOS `BUNDLE_ID` is `…dete.qparents` and Android `PACKAGE_NAME`/`appId` is `…deta.qparents`. Don't "fix" either without checking the store listings.
- `DeepLinkService` skips the launch URL when the page has `?logout=true`, so a logout reload doesn't replay a stale link. Keep that query param on logout redirects.
- `CapacitorEventsComponent` must delegate to a service. Its code comment says the dependencies were `undefined` when the handler lived in the component.
- Card payments on mobile depend on the Cordova advanced HTTP plugin (`window.cordova.plugin.http`, redirects disabled) — keep it installed; flow in [parent-spa-comms-payments.md](parent-spa-comms-payments.md).
- Firebase config files and signing material come from a password manager (README). Never commit them.

## Recipes
### How to point a local device build at your machine
1. Set `SERVER_URL` in `src/config/capacitor/config.json` (for example, to a Dev Tunnel URL). See the README "Mobile Development" section.
2. Build with `npm run build-capacitor-debug` (`ng build --configuration=capacitorDebug && npx cap sync --inline`), then open the native project. For iOS, `run-ios.sh` wraps `npx cap run ios --target <simulator id>`.
3. To test links, open `local-deep-link-test.html` on the device. It has `qparents://` and Dev Tunnel https samples.

### How to send a push notification to a new screen
1. Have the sender put the route in `data.routePath` (handled in `pushnotifications.service.ts`).
2. If the route is reachable when logged out, add it to `canAccessWhenLoggedOut`.

### How to add a native-only feature
1. Guard it with `DeviceService.isMobileApp` (or `PlatformRestrictionDirective` in templates — see [parent-spa-shell.md](parent-spa-shell.md)).
2. Add the npm plugin version in `package.json`, then run `npx cap sync` (part of `build-capacitor`). Add any permission strings to `Info.plist` / `AndroidManifest.xml`.

## Related
- [parent-spa-api-session.md](parent-spa-api-session.md) — runtime config, CSRF, auth check, outages
- [parent-spa-auth-onboarding.md](parent-spa-auth-onboarding.md) — login (push registration, biometrics, pending deep link)
- [consent-notifications.md](consent-notifications.md) — push and app-version API endpoints
- [web-host.md](web-host.md) — serving `.well-known`
- [qparents-angular README](src/clients/qparents-angular/README.md) — Mobile Development, Android/iOS setup, Azure DevOps iOS archive (SPM)
- [deployment/app-center.md](docs/deployment/app-center.md), [guides/build-config.md](../guides/build-config.md) — mobile pipeline stages
- [guides/spa-build.md](../guides/spa-build.md) — SPA build and serve commands
