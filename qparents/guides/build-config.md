---
summary: How the in-scope projects are built, versioned, configured (appsettings/options/user secrets/overrides) and packaged by CI.
read-when: Adding or upgrading a NuGet package, adding a config setting or Options class, changing local dev configuration, or touching the Azure Pipelines build.
covers: ["src/Directory.Build.props", "src/Directory.Build.targets", "src/Directory.Packages.props", "src/Web/Web.csproj", "src/WebAdmin/WebAdmin.csproj", "src/Core/Core.csproj", "src/Domain/Domain.csproj", "src/Infrastructure/Infrastructure.csproj", "src/Contracts/Contracts.csproj", "src/ConsentManagement/ConsentManagement.csproj", "src/Web/appsettings*.json", "src/WebAdmin/appsettings*.json", "src/Web/web.config", "src/Web/Parameters.xml", "src/Web/PostDeploy.ps1", "src/Web/app.config", "src/WebAdmin/web.config", "src/WebAdmin/app.config", "auzre-pipelines/**"]
verified-at: 058ffebe3
---

# Build, configuration & CI

Covers MSBuild-level settings shared by all projects in `src/`, how the two hosts (`Web`, `WebAdmin`) layer configuration, and what the Azure Pipelines build produces. Local machine setup (Docker, DbUp, certificates) is in [README.md](README.md) §Prerequisites/§Setup/§Running. Don't repeat it here.

## Key files

| File | Responsibility |
|---|---|
| [src/Directory.Packages.props](src/Directory.Packages.props) | Central Package Management. **All** NuGet versions live here. |
| [src/Directory.Build.props](src/Directory.Build.props) | `AnyCPU`, `AutoGenerateBindingRedirects` for every project |
| [src/Directory.Build.targets](src/Directory.Build.targets) | Copies the shared `src/appsettings.developer-overrides.json` (if present) into every project's output |
| [src/Web/Web.csproj](src/Web/Web.csproj), [src/WebAdmin/WebAdmin.csproj](src/WebAdmin/WebAdmin.csproj) | Hosts: `net10.0`, `UserSecretsId`, project references |
| [src/Web/appsettings.json](src/Web/appsettings.json), [src/WebAdmin/appsettings.json](src/WebAdmin/appsettings.json) | Base config: section per Options class, empty connection strings, `__Token__` placeholders |
| `src/{Web,WebAdmin}/appsettings.Development.json` | Local dev values (e.g. `Mfa.Mode: Stub`, `WebAdmin.SkipCSRF: true`) |
| [src/Web/Program.cs](src/Web/Program.cs), [src/WebAdmin/Program.cs](src/WebAdmin/Program.cs) | Configuration sources + Autofac modules built from config |
| [src/Web/Startup.cs](src/Web/Startup.cs) `ConfigureOptions` | `IOptions<T>` bindings for Web |
| [auzre-pipelines/build-and-test.yml](auzre-pipelines/build-and-test.yml) | Shared build + test stages (template) |
| [auzre-pipelines/main.yml](auzre-pipelines/main.yml), [auzre-pipelines/nightly.yml](auzre-pipelines/nightly.yml) | CI trigger (branch push) and nightly schedule; both use the template |

## Configuration flow (hosts)

1. Default host sources: `appsettings.json` → `appsettings.{Environment}.json` → environment variables → command line.
2. Then `appsettings.developer-overrides.json` (from the output directory, optional) and user secrets (`UserSecretsId` in the csproj) are added on top:
   - **Web** adds them **only when `IsDevelopment()`** ([src/Web/Program.cs](src/Web/Program.cs) `ConfigureAppConfiguration`).
   - **WebAdmin** adds them **in every environment** ([src/WebAdmin/Program.cs](src/WebAdmin/Program.cs)).
3. Some sections are read eagerly in `Program.cs` to build Autofac modules (Web: `FeatureFlags`, `EraService`, `Mfa`, `Consent`, `ConnectionStrings:ServiceBus`). The rest are bound as `IOptions<T>` in `Startup.ConfigureOptions` (Web) or `builder.Services.Configure<T>` (WebAdmin).
4. Connection strings (`ParentPortalDbContext`, `StorageAccount`, `ServiceBus`) are read with `GetConnectionStringOrThrow` ([src/Domain/Extensions/ConfigurationExtensions.cs](src/Domain/Extensions/ConfigurationExtensions.cs)). If one is missing, startup fails fast. The base `appsettings.json` leaves them empty, so supply them through user secrets or overrides.

## Invariants & gotchas

- **Never put a `Version` on a `PackageReference`.** CPM is on. Add or upgrade versions only in `Directory.Packages.props`. `CentralPackageTransitivePinningEnabled` is on, so a `PackageVersion` entry also pins transitive dependencies. For example, `System.Security.Cryptography.Xml` is pinned to patch a vulnerable version pulled in by the WCF (`System.ServiceModel.*`) stack. Keep that pin when upgrading WCF.
- **The target framework is `net10.0` for every in-scope project, and EF Core/ASP.NET packages are 10.0.x.** The Service Bus client is `Azure.Messaging.ServiceBus`. Older notes that say `net8.0` / EF 8.0.11 / `Microsoft.Azure.ServiceBus` are out of date; trust the csproj and the props file.
- There is one developer overrides file for the whole solution: `src/appsettings.developer-overrides.json` (listed in `.gitignore`, linked by `Directory.Build.targets`). It is not per project. Its settings apply to every host that reads it.
- In production, WebAdmin will still read an overrides file or user secrets if present (no environment guard). Don't ship one.
- `__Name__` values (e.g. `EipService.Address`, `EraService.*`) are deploy-time token placeholders. Real values come from the release pipeline or user secrets, not from source.
- `src/Web/appsettings.json` contains checked-in third-party credentials. Don't add more, and don't copy them anywhere. Put new secrets in user secrets locally and in pipeline variables for deployment.
- `src/Web/Parameters.xml` (WebDeploy parameters) targets `system.serviceModel` and `system.identityModel` XPaths in `web.exe.config`. `src/Web/app.config` now only contains `<runtime>` binding redirects, so these parameters look legacy. `PostDeploy.ps1` deletes `web.exe.*.config` and itself from the deployed site.
- `src/Web/web.config` only strips the `Server` / `X-Powered-By` headers. App settings do not belong there.
- README §WS-Federation mentions `UseMockedWsFed` (Web) / `UseMockedAuth` (WebAdmin). Neither key appears in any `src/**/*.cs`, so treat that README section as stale. Auth switches are covered in [web-auth.md](../areas/web-auth.md) and [webadmin-dashboard.md](../areas/webadmin-dashboard.md).
- Dev-only toggles: `Web:SkipCSRF` / `WebAdmin:SkipCSRF` disable antiforgery, and `Mfa:Mode` (`None`/`Ping`/`Stub`; Stub accepts a fixed code, see `appsettings.Development.json`). Never enable them in base `appsettings.json`.

## Recipes

### How to add a NuGet package
1. Add `<PackageVersion Include="X" Version="…" />` to [src/Directory.Packages.props](src/Directory.Packages.props) (keep alphabetical order).
2. Add `<PackageReference Include="X" />` (no version) to the consuming csproj.

### How to add a config setting / Options class (Web)
1. Create `XOptions` with a `public const string X = "X";` section-name constant (pattern: [src/Web/Config/WebOptions.cs](src/Web/Config/WebOptions.cs)).
2. Add the section with non-secret defaults to `src/Web/appsettings.json`, and dev values to `appsettings.Development.json`.
3. Bind it in `Startup.ConfigureOptions`: `services.Configure<XOptions>(Configuration.GetSection(XOptions.X));`. If an Autofac module needs it at container build time, read it in `Program.cs` `ConfigureContainer` instead, like `MfaOptions`.
4. Secret values: empty or `__Token__` in JSON, real value in user secrets or pipeline variables.
5. WebAdmin: same pattern, but bind in [src/WebAdmin/Program.cs](src/WebAdmin/Program.cs) (`builder.Services.Configure<T>`). There is no Startup class.

### How to add a connection string
Add an empty key under `ConnectionStrings` in both hosts' `appsettings.json`, read it with `GetConnectionStringOrThrow("Name")`, and set the value in user secrets or the overrides file locally.

## CI / packaging

- `main.yml`: triggers on `develop`, `master` and project branches. It uses variable group `Common`, runs the `build-and-test.yml` template, then git-tags the build number on `develop` and release/hotfix branches. `nightly.yml`: runs on a cron schedule and adds the mobile stage.
- Build stage (Windows, .NET `10.0.x`, Node 24):
  1. Derives `VersionString` = `yyyy.MM.dd.N` from the build number and passes it as `/p:Version=$(VersionString)`.
  2. Lints and builds the Angular client (`src/clients/qparents-angular`, `npm run build-release`) and the Vite School Staff UI (`src/clients/WebAdmin.SchoolStaffUi`, `npm run build`) **before** `dotnet publish`, so their output is packaged with the hosts. SPA scripts and output paths: [spa-build.md](spa-build.md).
  3. Publishes zips for `Web`, `WebAdmin` and `PushNotifications.Api`, plus Workers.Cli as a continuous WebJob and DbUp as a folder.
- Test stage (Ubuntu): starts Azurite and runs `dotnet test` with `--filter TestCategory!=EF`, so EF/SQL-dependent tests don't run in CI. If tests fail, Verify `*.received.*` files are published as an artifact. Tests are out of scope for these docs.
- The directory name `auzre-pipelines/` is misspelled. Pipeline definitions reference it by that path, so don't rename it casually.

## Related

- [README.md](README.md): prerequisites, `ResetTheWorld.ps1`, running locally, client configuration
- [Contribute.md](Contribute.md)
- [web-host.md](../areas/web-host.md): how options are consumed in the Web pipeline
- [webadmin-dashboard.md](../areas/webadmin-dashboard.md): WebAdmin host, Vite integration, OIDC `Security` section
- [spa-build.md](spa-build.md): SPA build, lint, codegen and output into host `wwwroot`
- [oneschool-integration.md](../areas/oneschool-integration.md): `EipService` / `EraService` / circuit-breaker options
