---
summary: How to build, serve, lint, test and regenerate API clients for the two SPAs, and where their output lands in the .NET hosts' wwwroot.
read-when: Running or building either SPA locally, changing angular.json / vite.config.ts / lint config, regenerating a TypeScript API client after an API change.
covers: ["src/clients/*/package.json", "src/clients/qparents-angular/angular.json", "src/clients/qparents-angular/tsconfig*.json", "src/clients/qparents-angular/eslint.config.js", "src/clients/qparents-angular/.prettierrc.json", "src/clients/qparents-angular/.prettierignore", "src/clients/qparents-angular/GenerateApiClient.ps1", "src/clients/qparents-angular/UpdateApiClient.ps1", "src/clients/WebAdmin.SchoolStaffUi/tsconfig*.json", "src/clients/WebAdmin.SchoolStaffUi/.eslintrc.cjs", "src/clients/WebAdmin.SchoolStaffUi/vite.config.ts", "scripts/GenerateApiClients.ps1", "scripts/GenerateTypescriptApiClient.ps1"]
verified-at: 058ffebe3
---

# SPA build, lint, test & codegen

Two independent npm projects under `src/clients/`, each building straight into a .NET host's `wwwroot`: the Angular/Ionic parent SPA (`qparents-angular` → `src/Web/wwwroot`) and the React/Vite school-staff SPA (`WebAdmin.SchoolStaffUi` → `src/WebAdmin/wwwroot/dist`). Run all npm commands from the SPA's own directory. CI ordering (SPA build before `dotnet publish`) lives in [build-config.md § CI / packaging](build-config.md#ci--packaging).

## Key files

| File | Responsibility |
|---|---|
| [qparents-angular/package.json](src/clients/qparents-angular/package.json) | Parent SPA scripts (`start`, `build`, `build-release`, `watch`, `test`, `lint*`, `pretty`, `build-capacitor*`); `postinstall` runs `patch-package` |
| [qparents-angular/angular.json](src/clients/qparents-angular/angular.json) | Build configurations (`production` default, `development`, `capacitor`, `capacitorDebug`), dev-server proxy, Karma test target, lint target |
| [qparents-angular/src/proxy.conf.json](src/clients/qparents-angular/src/proxy.conf.json) | `ng serve` proxies API paths to the Web host on `https://localhost:44301` |
| [qparents-angular/eslint.config.js](src/clients/qparents-angular/eslint.config.js) | ESLint 9 flat config (typescript-eslint strict + Angular + prettier, a11y template rules) |
| [qparents-angular/GenerateApiClient.ps1](src/clients/qparents-angular/GenerateApiClient.ps1) / [UpdateApiClient.ps1](src/clients/qparents-angular/UpdateApiClient.ps1) | Kiota codegen of `QParentsApiClient` into `src/app/shared/services/client` |
| [WebAdmin.SchoolStaffUi/package.json](src/clients/WebAdmin.SchoolStaffUi/package.json) | Staff SPA scripts (`dev`, `build`, `build:watch`, `lint`, `pretty`, `preview`) |
| [WebAdmin.SchoolStaffUi/vite.config.ts](src/clients/WebAdmin.SchoolStaffUi/vite.config.ts) | Vite root `src`, `base: "/dist"`, `manifest: true`, output to WebAdmin `wwwroot/dist`, type-check via `vite-plugin-checker` |
| [WebAdmin.SchoolStaffUi/.eslintrc.cjs](src/clients/WebAdmin.SchoolStaffUi/.eslintrc.cjs) | ESLint 8 legacy config (double quotes, semicolons, max-len 200) |
| [scripts/GenerateApiClients.ps1](scripts/GenerateApiClients.ps1) → [GenerateTypescriptApiClient.ps1](scripts/GenerateTypescriptApiClient.ps1) | `swagger-typescript-api` codegen of the WebAdmin API into `WebAdmin.SchoolStaffUi/src/services/api/swagger` |

## Commands

| Action | Parent SPA (`src/clients/qparents-angular`) | Staff SPA (`src/clients/WebAdmin.SchoolStaffUi`) |
|---|---|---|
| Dev server | `npm run start` (`ng serve`, development config, proxy to Web) | Launch WebAdmin — it starts Vite via middleware ([README](src/clients/WebAdmin.SchoolStaffUi/README.md)); or `npm run dev` |
| Build into host | `npm run build` / `npm run build-release` (identical: `ng build`, default `production`) | `npm run build` (`tsc -b && vite build`) |
| Watch | `npm run watch` (development config — see gotchas) | `npm run build:watch` (`tsc --build --watch` — type-check only, no bundle) |
| Lint | `npm run lint`, `lint:error-only` (`--quiet`), `lint:fix` | `npm run lint` (`--max-warnings 0`) |
| Format | `npm run pretty` (`src/app/**/*.{ts,html,less}`) | `npm run pretty` (`./**/*.{ts,html,less}`) |
| Unit tests | `npm run test` (Karma + Jasmine via `@angular/build:karma`) | none |
| Mobile build | `npm run build-capacitor` / `build-capacitor-debug` → see [parent-spa-mobile.md](../areas/parent-spa-mobile.md) | — |

## Invariants & gotchas

- **Only the `production` Angular config writes to the host.** `outputPath` is overridden to `../../Web/wwwroot` (browser subfolder `""`) only in `production`; `development` (`npm run watch`) and the Capacitor configs use the default `dist/qparents-angular`. So `npm run watch` does **not** refresh what the Web host serves.
- **Angular never cleans `src/Web/wwwroot`** (`deleteOutputPath: false`, because the folder holds other host content). With `outputHashing: all`, every build adds new hashed bundles; old ones stay. [src/Web/.gitignore](src/Web/.gitignore) only ignores `index.html`, `ui/**` and `errors/**` — check `git status` before committing after a build.
- **Vite empties its outDir** (`emptyOutDir: true`) — never put hand-written files in `src/WebAdmin/wwwroot/dist`. WebAdmin locates the hashed entry via the Vite `manifest.json`; keep `manifest: true` and `base: "/dist"` in sync with the host (see [school-staff-spa.md](../areas/school-staff-spa.md)).
- **Staff `npm run build` type-checks first** (`tsc -b` over `tsconfig.app.json` + `tsconfig.node.json`, both `noEmit`); a type error fails the build before Vite runs. In dev the same check runs as an overlay via `vite-plugin-checker`.
- **Staff lint fails on any warning** (`--max-warnings 0`), including `react-refresh/only-export-components` warnings. Parent lint `eqeqeq` is only a warning.
- **Staff `pretty` glob omits `.tsx`** — most of that codebase isn't touched by `npm run pretty`. The parent `pretty` only covers `src/app/**`.
- **Generated clients are lint-exempt, don't hand-edit them.** Angular ignores `src/app/shared/services/client/**` in `eslint.config.js`; the staff generator prepends `// @ts-nocheck` + an eslint-disable line to every file. Both generators delete and replace the whole output folder.
- **Codegen needs the host running locally**: Web on `https://localhost:44301` (Kiota, `--disable-ssl-validation`) and WebAdmin on `https://localhost:44302` (swagger-typescript-api). If the staff swagger download fails the script prints "Skipping…" and exits **without error**, leaving the old client.
- Kiota is not an npm dependency — install the `kiota` CLI separately. `swagger-typescript-api` is pinned to `13.0.16` and installed globally by the script if missing.
- Two ESLint generations: Angular uses ESLint 9 flat config, staff UI uses ESLint 8 `.eslintrc.cjs`. Don't copy rules between them verbatim.
- Angular budgets in `production`: initial bundle warns at 500 kB (errors only at 25 MB); component styles warn at 4 kB.

## Recipes

### How to regenerate the parent SPA API client (after a Web API change)
1. Run the Web host (`dotnet run --project src/Web/Web.csproj`) so `https://localhost:44301/swagger/v1/swagger.json` is reachable.
2. From `src/clients/qparents-angular`, run `./GenerateApiClient.ps1` (fresh generate) or `./UpdateApiClient.ps1` (re-run using Kiota's lock file in the output folder).
3. Commit the regenerated `src/app/shared/services/client/**`. Client wiring/middleware: [parent-spa-api-session.md](../areas/parent-spa-api-session.md).

### How to regenerate the school-staff API client
1. Run WebAdmin (`dotnet run --project src/WebAdmin/WebAdmin.csproj`) so `https://localhost:44302/swagger/v1/swagger.json` is reachable.
2. Run `scripts/GenerateApiClients.ps1` (any cwd — it `Push-Location`s to `scripts/`). Confirm it did not print "Skipping…".
3. Commit `src/clients/WebAdmin.SchoolStaffUi/src/services/api/swagger/**`.

### How to test a production-like build in a host
1. Parent: `npm run build` in `qparents-angular`, then run Web — it serves the files from `src/Web/wwwroot`.
2. Staff: `npm run build` in `WebAdmin.SchoolStaffUi`, then run WebAdmin. Whether WebAdmin uses the built `dist` or the Vite dev server depends on its environment config — see [webadmin-school-staff.md](../areas/webadmin-school-staff.md).

### How to add a lint rule
- Parent: add to the `rules` of the `**/*.ts` or `**/*.html` block in `eslint.config.js`; run `npm run lint:error-only` to see only errors.
- Staff: add to `rules` in `.eslintrc.cjs`; remember warnings fail `npm run lint`.

## Testing notes

- Parent SPA: Karma/Jasmine via `ng test` with `tsconfig.spec.json`; polyfills include `zone.js/testing` and `@angular/localize/init`. Only a handful of `*.spec.ts` files exist (e.g. `src/app/app.component.spec.ts`); new Ionic components/pages are generated with `spec: false` (see `schematics` in `angular.json`).
- Staff SPA: no test runner configured.

## Related

- [build-config.md](build-config.md) — .NET build, config, CI pipeline order
- [parent-spa-shell.md](../areas/parent-spa-shell.md), [parent-spa-api-session.md](../areas/parent-spa-api-session.md), [parent-spa-mobile.md](../areas/parent-spa-mobile.md)
- [school-staff-spa.md](../areas/school-staff-spa.md), [webadmin-school-staff.md](../areas/webadmin-school-staff.md), [web-host.md](../areas/web-host.md)
- Human READMEs: [qparents-angular/README.md](src/clients/qparents-angular/README.md), [WebAdmin.SchoolStaffUi/README.md](src/clients/WebAdmin.SchoolStaffUi/README.md)
