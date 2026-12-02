---
summary: Parent SPA account self-service — profile page, reauth-gated email/mobile/password changes, delegated viewers, and adding students.
read-when: Changing the profile page, the change email/mobile/password wizards, reauthentication, delegate viewer invite/approve/revoke, or the add-students flow.
covers: ["src/clients/qparents-angular/src/app/features/user-profile/**", "src/clients/qparents-angular/src/app/features/delegate-viewers/**", "src/clients/qparents-angular/src/app/features/add-students/**"]
verified-at: 058ffebe3
---

# Parent SPA — profile, delegates, add students

Angular/Ionic standalone components under `src/clients/qparents-angular/src/app/features/`. Covers the `profile` page and its wizards, delegated viewer management (parent side, plus the "accept additional invite" page for an existing delegate), and linking students to an account. Routes and guards are in `config.routes.ts` ([parent-spa-shell.md](parent-spa-shell.md)); API calls go through `QParentsApiService` ([parent-spa-api-session.md](parent-spa-api-session.md)). Server side: [web-delegated-viewers.md](web-delegated-viewers.md), [web-onboarding.md](web-onboarding.md), [web-student-data.md](web-student-data.md).

## Key files

Paths relative to `src/clients/qparents-angular/src/app/features/`.

| File | Responsibility |
|---|---|
| `user-profile/user-profile-root/user-profile-root.component.ts` | `profile` route; an `<ion-nav>` whose root is the profile page. |
| `user-profile/user-profile-page/user-profile-page.component.ts` | Profile page: change-email/mobile/password entry, biometrics and push toggles, verify identity, log out. |
| `user-profile/user-profile.service.ts` | Root service: reauth state machine, `lastPassword`, `changeEmail/changeMobile/changePassword`, `activeUser$` (a copy of `DataContext.user$` with a narrower type), `associateWithOneSchool`, `skipIdVerification`. |
| `user-profile/reauthenticate-modal/reauthenticate-modal.component.ts` | Password (or biometric) reauth modal; can offer to save a biometric credential. |
| `user-profile/change-{email,mobile,password}/*.component.ts` | Wizard host: `<ion-nav>` with a root step component plus reauth gate. Steps live in subfolders (e.g. `new-*-step`, `verify-*-step`, `*-updated-step`; email ends with `email-change-submitted-step`). |
| `delegate-viewers/services/delegate-viewers.service.ts` | Live delegate API wrapper (invite, resend, update features, change status). |
| `delegate-viewers/delegate-viewer-page/delegate-viewer-page.component.ts` | `students/:eqId/delegate-viewer/:viewerToken`: edit features, approve/reject/revoke/resend via confirm alert. |
| `delegate-viewers/resolvers/delegate-viewer.resolver.ts` | Resolves the viewer from the student's `delegateViewers` by token. |
| `delegate-viewers/invite-delegate/invite-delegate.component.ts` | Invite modal (name, email, features). Hosted by `students/students-page/student-information/student-information.component.ts`, not routed. |
| `delegate-viewers/accept-additional-delegate-invite/add-delegate-viewer-access.component.ts` | `students/add-delegate-student/:code`: an existing user accepts another delegate invite. |
| `delegate-viewers/services/*-todo-provider.service.ts` | Home todos: "awaiting approval" viewers, pending delegate invitations. |
| `add-students/add-students.component.ts` | Add-students page (two routes): suggested + pending students, manual add, "student not showing". |
| `add-students/suggested-students.service.ts` | Root service: `findStudents` stream (suggested/pending split), `requestAccess(eqId)`, `requestAccessByToken(token)`, shared `busy$`. |
| `add-students/add-student-manually/add-student-manually.component.ts` | Manual add by EQ ID + school selection. |
| `add-students/services/suggested-students-todo-provider.service.ts` | Home todo for suggested students. |

## Flow

**Reauth-gated profile change** (email/mobile/password):
1. The profile page calls `userProfileService.startReauthentication("/profile/change-email", false)`, which sets status `InProgress` and the modal opens (`isReauthenticating`).
2. The modal calls `UserProfileService.reauthenticate(email, password)` (API `authentication/reauthenticate`). On success it stores `lastPassword`. The page's `onReauthenticated` calls `completeReauthentication()`, which returns the target, and navigates to it.
3. The wizard host's `ionViewWillEnter` checks `reauthenticated()`. If it's false (deep link or refresh), it restarts reauth. If the user dismisses the modal, the host sends them back to `profile`.
4. Steps use `lastPassword()`. For example, `verify-email-address-step` calls `changeEmail(lastPassword(), email)`. `new-password-step` passes it as the old password.
5. The host's `ionViewWillLeave` calls `resetReauthentication()`, which clears the password and target.

The biometrics toggle uses the same modal with an empty target and `saveBiometricCredentialOnSuccess = true`.

**Delegate viewer actions**: the page reads `delegateViewer` and `student` inputs from route resolvers (`studentResolver` comes from `features/consent/services/studentResolver.ts`). An action sets `actionModel`, which opens the `ion-alert`. On `confirm`, it calls `DelegateViewersService`. The returned `DelegateViewerViewModel[]` replaces `student.delegateViewers` on the `DataContext.user$` value, then `dataContext.updateUser(user)` and `location.back()`.

**Add students**: `SuggestedStudentsService` refreshes on `userSignedIn$` and resets on `anyUserSignedOut$`. After each successful `requestAccess*` it calls `refresh()`. `next()` (onboarding variant only) calls `dataContext.refreshData()` and navigates to `/`.

## Invariants & gotchas

- **Two delegate services.** `shared/services/DelegateViewerService.ts` is unreferenced (its own TODO says so). Use `features/delegate-viewers/services/delegate-viewers.service.ts`.
- **Several actions send the same status.** `revokeInvite`, `revokeAccess` and `reject` all send status `"Remove"`, and `approve` sends `"Active"`. The UI difference is only alert copy. Status strings are the server contract ([web-delegated-viewers.md](web-delegated-viewers.md)).
- **Changes patch the shared user.** Delegate changes don't refetch: they patch the `DataContext` user in place. Any new mutation must do the same, or the student pages show stale viewers.
- **Feature lists are filtered.** Selectable features come from `DELEGATE_VIEWER_FEATURES` (`src/app/configuration.ts`). The invite modal shows only features present on the student or its enrolments. The UI requires at least one selected feature for both invite and update.
- **`lastPassword` stays in memory.** It is held in a root signal until `resetReauthentication()` runs. Every wizard host must call that in `ionViewWillLeave`.
- **`activeUser$` is a copy.** `changeEmail`/`changeMobile` update `UserProfileService.activeUser$` locally. They don't call `DataContext.updateUser`.
- **The add-students page serves two routes.** Its behaviour comes from route `data` (`showNextButton`, `showBackButton`). Add new variants via route data, not by checking the URL.
- **Error mapping.** `requestAccessBase` maps HTTP 403/404 to `StudentState.Invalid`. Manual add completes only on `StudentState.MatchAcceptedApprovalPending`.
- **Admin view.** Pages read `AdminViewService.isAdminView` to hide actions. Change email/mobile/password routes sit behind `notAdminViewGuard` ([parent-spa-api-session.md](parent-spa-api-session.md)).
- **Modals close on sign-out.** Modals (reauth, invite) subscribe to `UserSessionEvents.userSignedOut$` and dismiss themselves. Copy this pattern in new modals.

## Recipes

### How to add a reauth-gated profile action
1. Create `user-profile/change-x/change-x.component.ts` modelled on `change-email/change-email.component.ts` (an `<ion-nav>` with a root step, the reauth modal, and the `ionViewWillEnter`/`ionViewWillLeave` hooks).
2. Add step components under `change-x/`. Navigate between them with `IonNav` push.
3. Add the API call to `UserProfileService`, following the `changeEmail` pattern (try/catch returning a result object).
4. Register the `profile/change-x` child route in `config.routes.ts` (add `notAdminViewGuard` if it mutates).
5. On the profile page, add an `onChangeX()` that calls `startReauthentication("/profile/change-x", false)`.

### How to add a delegate viewer action
1. Add a method to `delegate-viewers.service.ts` that calls `QParentsApiService`.
2. Extend `ActionType`, `openActionAlert` and `executeAction` in `delegate-viewer-page.component.ts`. Keep the `DataContext` patch.
3. Show the button according to `DelegateStatus` (`delegate-status/delegate-status.component.ts`).

### How to add a home todo from this area
Follow the to-do recipe in [parent-spa-shell.md](parent-spa-shell.md); example here: `pending-approval-delegate-viewers-todo-provider.service.ts`.

## Testing notes

There are no spec files in these folders.

## Related

- [parent-spa-auth-onboarding.md](parent-spa-auth-onboarding.md): complete-your-account, ID verification, and the delegate invitation service used by `add-delegate-viewer-access`.
- [parent-spa-student-info.md](parent-spa-student-info.md): student information page that hosts the invite modal.
- [parent-spa-mobile.md](parent-spa-mobile.md): biometrics and push services used by the profile page.
