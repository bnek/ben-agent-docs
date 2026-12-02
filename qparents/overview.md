---
summary: Project map for QParents (Parent Portal) — components, project-wide invariants, commands, and a task router to the area docs.
read-when: Start here for any change in Web, WebAdmin, ConsentManagement, Domain, Infrastructure, Contracts, Core or the SPAs under src/clients.
covers: ["src/ParentPortal.sln", "src/Directory.Packages.props", "src/Directory.Build.props", "src/{Web,WebAdmin,Core,Domain,Infrastructure,Contracts,ConsentManagement}/*.csproj", "src/Web/Program.cs", "src/Web/Startup.cs", "src/WebAdmin/Program.cs", "src/clients/*/package.json", "src/clients/qparents-angular/src/main.ts", "src/clients/WebAdmin.SchoolStaffUi/src/main.tsx"]
verified-at: 058ffebe3
---

# QParents Parent Portal

QParents is the Queensland Department of Education's parent portal. Parents and carers sign in to see their children's school data (enrolments, attendance, reports, timetables, invoices), pay invoices, answer consent requests, invite delegated viewers and manage their account. `Web` hosts the Angular SPA and the REST API used by web and mobile (Capacitor) clients. `WebAdmin` is the staff host: a Razor dashboard for central-office support and a Vite SPA for school staff (announcements). OneSchool, reached through the DoE EIP (WCF/SOAP), is the system of record for school data. Most writes go to OneSchool asynchronously over Azure Service Bus and are handled by `Workers.Cli`.

Scope: `Web`, `WebAdmin`, `ConsentManagement`, `Domain`, `Infrastructure`, `Contracts`, `Core`, plus the two SPAs under `src/clients/` — `qparents-angular` (parent SPA, also the Capacitor iOS/Android app) and `WebAdmin.SchoolStaffUi` (school-staff SPA). Workers, stubs, DbUp, tests and the other integration libraries are out of scope and are only referenced.

Path convention: all source/file paths and links in these docs (e.g. `src/Web/Program.cs`, `README.md`) are relative to the root of the QParents code repo — the agent's working directory. Links between agent docs (e.g. `areas/web-auth.md`, `../guides/build-config.md`) are relative to the doc containing them.

## Component map

| Project (`src/…`) | Responsibility | Area doc |
|---|---|---|
| `Web/` host wiring, middleware, errors | Program/Startup, Autofac, Controller → `*CommonController` pattern | [web-host](areas/web-host.md) |
| `Web/` auth | Cookie login, MFA, policies, download tokens, WS-Fed admin view, password reset | [web-auth](areas/web-auth.md) |
| `Web/` onboarding | Sign-up, GreenId ID verification, PPAO linking, student access requests, T&C, profile | [web-onboarding](areas/web-onboarding.md) |
| `Web/` student data | Student details/medical, reports, absences, timetable PDF, photos, file downloads | [web-student-data](areas/web-student-data.md) |
| `Web/` delegated viewers | `api/viewer` invite/accept/approve/block lifecycle | [web-delegated-viewers](areas/web-delegated-viewers.md) |
| `Web/` payments | Invoices, BPoint iframe payments, duplicate guard, reconciliation | [web-payments](areas/web-payments.md) |
| `ConsentManagement/` + `Web/` notifications | Consent API client (HMAC, Polly), push registration, announcements, outages, app version | [consent-notifications](areas/consent-notifications.md) |
| `WebAdmin/` dashboard | Host, OIDC auth, policies, account/audit/outage/T&C/Service Bus pages | [webadmin-dashboard](areas/webadmin-dashboard.md) |
| `WebAdmin/` school staff API | Announcements lifecycle, student search, filters for the Vite SPA | [webadmin-school-staff](areas/webadmin-school-staff.md) |
| `Domain/`, `Core/Repositories`, `Core/Mapping` | EF Core model, `ParentPortalDbContext`, repositories, clock/GUIDs, `IMapper` | [data-domain](areas/data-domain.md) |
| `Core/` services | OneSchool EIP client, retry/circuit breaker, PII scrubbers, blob photo/logo, AntiSamy, HMAC, options | [oneschool-integration](areas/oneschool-integration.md) |
| `Contracts/`, `Infrastructure/` | Service Bus commands/events, sender/publisher, audit-record base, Serilog helpers | [messaging-contracts](areas/messaging-contracts.md) |
| Build, config, CI | Central package versions, appsettings/options/secrets, Azure Pipelines | [guides/build-config](guides/build-config.md) |
| `clients/qparents-angular/` shell | Angular 21 + Ionic bootstrap, route table/guards, nav, home todos, shared UI, public pages | [parent-spa-shell](areas/parent-spa-shell.md) |
| `clients/qparents-angular/` API & session | Kiota client + middleware, CSRF, `DataContext`, runtime `config.json`, outages, admin view | [parent-spa-api-session](areas/parent-spa-api-session.md) |
| `clients/qparents-angular/` mobile | Capacitor native shells, push, deep links, app-update gate | [parent-spa-mobile](areas/parent-spa-mobile.md) |
| `clients/qparents-angular/` features | Login/onboarding/T&C · profile/delegates/add students · student pages · announcements/consent/payments | [auth-onboarding](areas/parent-spa-auth-onboarding.md) · [profile-delegates](areas/parent-spa-profile-delegates.md) · [student-info](areas/parent-spa-student-info.md) · [comms-payments](areas/parent-spa-comms-payments.md) |
| `clients/WebAdmin.SchoolStaffUi/` | React/MobX/Vite announcements SPA served by WebAdmin under `/school-staff-ui` | [school-staff-spa](areas/school-staff-spa.md) |
| SPA build, lint, codegen | npm scripts, output into host `wwwroot`, Kiota / swagger-typescript-api clients | [guides/spa-build](guides/spa-build.md) |

Dependencies: `Contracts` and `Domain` are leaves. `Core` → Contracts, Domain. `Infrastructure` → Contracts, Core, Domain. `ConsentManagement` → Contracts, Core, Domain, Infrastructure. `Web` → ConsentManagement, Core (+ out-of-scope `Common`, `GreenId`, `IdentityManagement`, `PushNotifications`, `WebCommon`). `WebAdmin` → Contracts, Core, Domain, Infrastructure (+ `QParents.Integration` for DataHub, `WebCommon`).

Out-of-scope projects you will meet: `WebCommon` (shared host plumbing: JSON naming strategy, client-type middleware, `SecurityOptions`), `Workers.Cli` (all bus message handlers), `DbUp` (schema migrations), `OneSchoolStub` (local EIP), `PushNotifications.Api`.

SPA ↔ host: the Angular `production` build writes into `src/Web/wwwroot`; the Vite build writes into `src/WebAdmin/wwwroot/dist`. Each SPA calls its host through a generated TypeScript client regenerated from the running host's Swagger ([spa-build](guides/spa-build.md)).

## Commands

All target `net10.0`; run from the repo root. Local setup (Docker SQL Server/Azurite/Seq, certificates, DbUp) is in [README.md](README.md).

| Action | Command |
|---|---|
| Restore | `dotnet restore src/ParentPortal.sln` |
| Build | `dotnet build src/ParentPortal.sln` |
| Run Web | `dotnet run --project src/Web/Web.csproj` (usually Visual Studio, `https://localhost:44301`) |
| Run WebAdmin | `dotnet run --project src/WebAdmin/WebAdmin.csproj` (`https://localhost:44302`) |
| Reset local environment | `./ResetTheWorld.ps1` (Administrator; recreates Docker containers) |
| Database schema | Run the `DbUp` project — there are no EF migrations |
| Parent SPA dev / build | In `src/clients/qparents-angular`: `npm run start` (proxies to Web) / `npm run build` (into `src/Web/wwwroot`) |
| Staff SPA build | In `src/clients/WebAdmin.SchoolStaffUi`: `npm run build` (`tsc -b && vite build`); dev server starts with WebAdmin |
| More SPA commands (lint, test, mobile, codegen) | [guides/spa-build.md](guides/spa-build.md) |

## Invariants & gotchas

- **Versions:** every in-scope project targets `net10.0`; EF Core/ASP.NET packages are 10.0.x; Service Bus client is `Azure.Messaging.ServiceBus`. Package versions live only in `src/Directory.Packages.props` (CPM) — never put `Version` on a `PackageReference`. See [build-config](guides/build-config.md).
- **Schema changes need a DbUp script.** Entity configurations are registered by hand in `ParentPortalDbContext.OnModelCreating`. See [data-domain](areas/data-domain.md).
- **Both hosts are authenticated by default** (global `AuthorizeFilter`); opt out with `[AllowAnonymous]`. Both use MVC with endpoint routing **off** (`UseMvc`), Newtonsoft JSON with `QParentsNamingStrategy`, and antiforgery header/cookie `NCSRF`.
- **DataProtection is shared** between Web and WebAdmin (app name `ParentPortal`, blob container `data-protection`). Changing either logs everyone out of both hosts.
- **Autofac discovery by convention:** `AutoRegisteringModule` subclasses, `*Repository`, `*CommonController`, `IMapper<,>` and MediatR handlers are picked up by scanning. Modules that need config are registered explicitly in `Program.cs`.
- **Bus message class names are the wire contract** (queue/topic = `typeof(T).Name`). Don't rename, and don't fix misspellings like `AbsenceReasonSubmiting`. Handlers live in out-of-scope `Workers.Cli`. See [messaging-contracts](areas/messaging-contracts.md).
- **Client contracts:** HTTP 420 means "MFA challenge" ([web-auth](areas/web-auth.md)); Web's exception handler returns 400 with an empty body to JSON clients ([web-host](areas/web-host.md)); some legacy 200 responses are kept on purpose ([web-student-data](areas/web-student-data.md)). Check the SPA and mobile clients before changing status codes.
- **Two `IAuditService` interfaces:** `Infrastructure.Auditing.IAuditService` writes audit-log rows; `Domain.Services.IAuditService` stamps `ModifiedOn`. Mutating actions write an audit record first.
- **Queensland time:** use `IQParentsClock.QldNow`, never `DateTime.Now`, in domain code.
- **Generated SPA clients are never hand-edited.** Both generators wipe their output folder (Kiota `--clean-output`, staff script deletes `swagger/`); add wrappers in `QParentsApiService` / `ApiClient.ts` instead. See [spa-build](guides/spa-build.md).
- **Emailed-link and deep-link routes are contracts** (invitation routes, universal-link hosts, `.well-known` exclusions). See [parent-spa-shell](areas/parent-spa-shell.md) and [parent-spa-mobile](areas/parent-spa-mobile.md).
- **Secrets:** use user secrets or pipeline variables. `src/Web/appsettings.json` already contains checked-in credentials; don't add more or copy them.

## Task router

| If you are… | Read |
|---|---|
| Adding a Web API endpoint, DI registration, middleware or options section | [areas/web-host.md](areas/web-host.md) |
| Choosing an `[Authorize]` policy, changing login/MFA/admin view/download tokens | [areas/web-auth.md](areas/web-auth.md) |
| Changing sign-up, ID verification, student access requests, T&C or profile updates | [areas/web-onboarding.md](areas/web-onboarding.md) |
| Changing report/timetable/photo/absence/student-detail endpoints | [areas/web-student-data.md](areas/web-student-data.md) |
| Changing delegated viewer invitations or statuses | [areas/web-delegated-viewers.md](areas/web-delegated-viewers.md) |
| Changing invoices, BPoint or payment reconciliation | [areas/web-payments.md](areas/web-payments.md) |
| Changing consent requests, push registration, parent announcements, outages, app version | [areas/consent-notifications.md](areas/consent-notifications.md) |
| Adding a central-office dashboard page or changing WebAdmin auth/pipeline | [areas/webadmin-dashboard.md](areas/webadmin-dashboard.md) |
| Changing school-staff announcements or student search | [areas/webadmin-school-staff.md](areas/webadmin-school-staff.md) |
| Adding an entity, table, repository or mapper | [areas/data-domain.md](areas/data-domain.md) |
| Adding a OneSchool operation, tuning retries, PII scrubbing, photo/logo storage, HTML cleaning | [areas/oneschool-integration.md](areas/oneschool-integration.md) |
| Adding a bus command/event or audit record | [areas/messaging-contracts.md](areas/messaging-contracts.md) |
| Adding a NuGet package, config setting or connection string; changing CI | [guides/build-config.md](guides/build-config.md) |
| Adding a parent SPA page, route, guard, nav link or home to-do | [areas/parent-spa-shell.md](areas/parent-spa-shell.md) |
| Calling a new Web endpoint from the parent SPA; CSRF/401/session/config.json issues | [areas/parent-spa-api-session.md](areas/parent-spa-api-session.md) |
| Changing mobile-only behaviour, push, deep links, native config, app-update gate | [areas/parent-spa-mobile.md](areas/parent-spa-mobile.md) |
| Changing the SPA login, MFA prompt, create-account wizard, ID verification, password reset, T&C screens | [areas/parent-spa-auth-onboarding.md](areas/parent-spa-auth-onboarding.md) |
| Changing the SPA profile page, change email/mobile/password, delegates, add students | [areas/parent-spa-profile-delegates.md](areas/parent-spa-profile-delegates.md) |
| Changing SPA student details, attendance/absences, reports, timetables, upcoming events | [areas/parent-spa-student-info.md](areas/parent-spa-student-info.md) |
| Changing SPA announcements, consent forms (Form.io) or invoice payments | [areas/parent-spa-comms-payments.md](areas/parent-spa-comms-payments.md) |
| Changing a school-staff SPA screen, handler, route or permission | [areas/school-staff-spa.md](areas/school-staff-spa.md) |
| Building/serving an SPA, lint config, regenerating a TypeScript API client | [guides/spa-build.md](guides/spa-build.md) |

## Other docs

- [README.md](README.md) — prerequisites, local setup, running, MFA/admin-view/payments/School view test notes. Its WS-Federation section (`UseMockedWsFed`/`UseMockedAuth`) is stale; see [web-auth](areas/web-auth.md) and [webadmin-dashboard](areas/webadmin-dashboard.md).
- [Contribute.md](Contribute.md) — environment deployment order and environment descriptions (Dev → Production).
- [src/clients/qparents-angular/README.md](src/clients/qparents-angular/README.md) — parent SPA dev server, code generation, mobile (Android/iOS) setup.
- [src/clients/WebAdmin.SchoolStaffUi/README.md](src/clients/WebAdmin.SchoolStaffUi/README.md) — school staff SPA dev setup.
- [deployment/app-center.md](docs/deployment/app-center.md) — iOS app distribution.
