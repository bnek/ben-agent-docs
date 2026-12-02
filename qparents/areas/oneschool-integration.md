---
summary: How Core talks to OneSchool via the EIP WCF/SOAP service (client wiring, relay auth, retries/circuit breaker, PII scrubbing) plus Core's photo/logo blob services, HTML cleaning, HMAC helper and options.
read-when: Adding or changing a OneSchool call, touching EIP config/bindings, retry or circuit-breaker behaviour, log scrubbing, student photo/school logo storage, AntiSamy HTML cleaning, or Core HMAC.
covers: ["src/Core/Services/**", "src/Core/Modules/**", "src/Core/Config/**", "src/Core/Infrastructure/**", "src/Core/Extensions/**", "src/Core/*.cs", "src/Core/antisamy.xml", "src/Contracts/OneSchool/**", "src/Contracts/Extensions/**", "src/Web/AutofacModules/CoreModule.cs", "src/Web/AutofacModules/ScrubbersModule.cs"]
verified-at: b5be8ea1b
---

# OneSchool integration (Core services)

`Core` owns the only path to OneSchool (the school system of record): every parent/student read or write goes through `OneSchoolService`, which serialises a DTO to XML, wraps it in an EIP message and sends it over a WCF channel. This area also covers Core's smaller services (student photo / school logo blob storage, AntiSamy HTML cleaning, HMAC token helper) and Core options. EF repositories and mapping-to-entities are in [data-domain.md](data-domain.md); the Consent API client is in [consent-notifications.md](consent-notifications.md).

## Key files

| File | Responsibility |
|---|---|
| [src/Core/Services/OneSchoolService.cs](src/Core/Services/OneSchoolService.cs) | Implements `IOneSchoolService` + `IAdministrationService`. All ops funnel through private `InvokeDetEipService<TIn,TOut>`. |
| [src/Core/Services/IOneSchoolService.cs](src/Core/Services/IOneSchoolService.cs) | Interface consumers inject (Web handlers, WebAdmin, workers). |
| [src/Core/Services/OneSchoolServiceBusinessProcessId.cs](src/Core/Services/OneSchoolServiceBusinessProcessId.cs), [OneSchoolServiceSystemExchangeId.cs](src/Core/Services/OneSchoolServiceSystemExchangeId.cs) | EIP routing IDs — one constant per operation, in both files. These are an external contract. |
| [src/Core/Modules/EipServiceModule.cs](src/Core/Modules/EipServiceModule.cs) | Autofac: singleton `ChannelFactory<EIPService>` chosen by `EipService:Binding`; channel per resolve; registers `EipAuthWrapper`. |
| [src/Core/EipAuthWrapper.cs](src/Core/EipAuthWrapper.cs) | Decorates `EIPService`; for `BasicHttpRelayBinding` adds a `ServiceBusAuthorization` SAS header (Azure Relay) per call. |
| [src/Core/RegistrationExtensions.cs](src/Core/RegistrationExtensions.cs) | `UseWcfSafeRelease()` (copied from Autofac.Wcf) — aborts faulted channels on release instead of throwing. |
| [src/Core/Services/RetryService.cs](src/Core/Services/RetryService.cs) | Polly retry + advanced circuit breaker factory (`IRetryService`). |
| [src/Core/Services/Scrubbers/](src/Core/Services/Scrubbers/) | `IRemoveSensitiveData` (non-generic dispatcher) and `IRemoveSensitiveData<T>` per DTO type; `ContainerResolvingScrubber` resolves the typed one from Autofac. |
| [src/Core/Services/DETEXMLSerializationUtility.cs](src/Core/Services/DETEXMLSerializationUtility.cs) | XML (de)serialisation of EIP payloads. |
| [src/Contracts/OneSchool/IOneSchoolContractRequirements.cs](src/Contracts/OneSchool/IOneSchoolContractRequirements.cs) | All OneSchool request/response DTOs. The `[Obsolete]` interface at the top is requirements documentation only — never implement it. |
| [src/Contracts/OneSchool/OneSchoolErrorCodes.cs](src/Contracts/OneSchool/OneSchoolErrorCodes.cs) | Error codes returned in `ErrorDetails.ErrorCode`. |
| [src/Contracts/Extensions/](src/Contracts/Extensions/) | Helper extensions over OneSchool DTOs (parent, student, status). |
| [src/Core/Config/](src/Core/Config/) | `EipServiceOptions`, `CircuitBreakerOptions` (+ `OneSchoolService`/`ConsentService` subclasses), `HmacOptions`, `FeatureFlagsOptions`, `UserCredentialOptions`. |
| [src/Core/Services/StudentPhotoService.cs](src/Core/Services/StudentPhotoService.cs), [SchoolLogoService.cs](src/Core/Services/SchoolLogoService.cs) | Azure Blob storage; abstract `BlobService` lives in `SchoolLogoService.cs`. |
| [src/Core/Services/HtmlCleanerService.cs](src/Core/Services/HtmlCleanerService.cs) + [src/Core/antisamy.xml](src/Core/antisamy.xml) | AntiSamy sanitiser; policy loaded as embedded resource `Core.antisamy.xml`. |
| [src/Core/Infrastructure/Hmac.cs](src/Core/Infrastructure/Hmac.cs) | `SIF_HMACSHA256` token generator (used by [src/Web/Extensions/HttpClientExtensions.cs](src/Web/Extensions/HttpClientExtensions.cs)). |

Generated WCF proxy (`src/Core/Service References/EIPServiceClient.cs`, `src/Core/Connected Services/**`, namespace `Core.OneSchoolServiceProxy`) — never hand-edit; Core only uses `EIPService`, `EIPMessage`, `BusinessMessageType`, `Header`, `ExceptionType` from it.

## Wiring

- `src/Web/Program.cs` calls `RegisterAssemblyModules<AutoRegisteringModule>(...)`; [src/Web/AutofacModules/CoreModule.cs](src/Web/AutofacModules/CoreModule.cs) derives from the empty marker [AutoRegisteringModule](src/Core/Modules/AutoRegisteringModule.cs) and registers `OneSchoolService` `AsImplementedInterfaces()`.
- `EipServiceModule` is registered explicitly in `src/Web/Program.cs` (and in `src/Workers.Cli/Program.cs`).
- [src/Web/AutofacModules/ScrubbersModule.cs](src/Web/AutofacModules/ScrubbersModule.cs) is registered **twice** in `src/Web/Program.cs` (harmless, last wins). Workers.Cli has its own `ScrubbersModule(IConfiguration)`.
- `RetryService` and `HtmlCleanerService` are registered in `src/Web/AutofacModules/ServicesModule.cs` (HtmlCleaner also in WebAdmin's).
- Options: `src/Web/Startup.cs` binds `OneSchoolServiceCircuitBreakerOptions` (`CircuitBreaker:OneSchoolService`) and `EipServiceOptions` (`EipService`). `FeatureFlagsOptions` (`FeatureFlags`) is registered as a plain instance, not `IOptions<T>`. Config/secrets workflow: [../guides/build-config.md](../guides/build-config.md).

## Flow — one OneSchool call

1. Public method (e.g. `GetParent`) builds a `*Parameters` DTO and calls `InvokeDetEipService<TIn,TOut>(param, nameof(Op), BusinessProcessId.X, SystemExchangeId.X)`.
2. Payload serialised and wrapped in `<TransferPackage>`; a correlation id is generated.
3. Inside the Polly policy: build `EIPMessage` (header `R_BusinessProcess`, `From.R_System`, new `MessageID`), log the scrubbed request, create a fresh `Owned<EipAuthWrapper>` (new WCF channel per attempt) and call `ProcessMessageThrowExceptionsAsync`.
4. Response: `null` → `ApplicationException`; `Item is ExceptionType` → `ApplicationException("…" + Reason)`; otherwise strip `<TransferPackage>` and deserialise `BusinessPayload` to `TOut`.
5. Logging uses SerilogTracing activities (`logger.StartActivity`) per stage; failures complete the activity at `Fatal` and rethrow.

Business failures are **not** exceptions: many responses carry `Success` + `ErrorDetails` (codes documented inline on the DTOs and in `OneSchoolErrorCodes`) — callers must check them.

## Invariants & gotchas

- **Scrubbers mutate in place.** `LogRequest` runs the scrubber on the *caller's request object* after it has been serialised — in Production, don't reuse a parameter object after the call. Responses are re-deserialised separately for logging, so the returned object is not scrubbed.
- **Scrubbing is Production-only.** `ScrubbersModule` registers the typed `IRemoveSensitiveData<T>` scrubbers only when `IsProduction()`; elsewhere `ContainerResolvingScrubber` finds nothing and full PII is logged. A DTO with no scrubber is logged unscrubbed everywhere.
- **Retry/circuit-breaker semantics** ([RetryService.cs](src/Core/Services/RetryService.cs)): retry wraps the breaker; retries every exception except `BrokenCircuitException` (`Constants.NoOfRetryAttempts`, linear back-off); breaker only counts `TimeoutException`. Breakers are cached **statically per service name** (`Constants.EipServiceName`, in `src/Domain/Constants.cs`) — the first options seen win for the process lifetime. `CircuitBreakerEnabled=false` → retry only.
- Retries also re-send writes (e.g. `ChangeParentContactDetails`, `CreateAccount`) — EIP calls are not idempotency-protected.
- `EipService:Binding` must be `BasicHttpBinding` (local/stub) or `BasicHttpRelayBinding` (Azure Relay, needs `Username`/`Password` and `SharedSecret:Name/Signature`); anything else throws at resolve time. For relay, an `http://` address switches security to `TransportCredentialOnly` (some environments have no HTTPS).
- `EipAuthWrapper` opens an `OperationContextScope` in its constructor and blocks on `.Result` for the SAS token — always resolve it via `Func<Owned<EipAuthWrapper>>` and dispose it.
- `GetParent` rewrites school emails `principal@…` → `admin@…` (`TemporaryHackToChangeSchoolEmailToAdmin`) — intentional until OneSchool supports configurable addresses.
- `ApproveStudent` / `AddReconciledPayment` (`IAdministrationService`) are not part of the real OneSchool contract; only the OneSchoolStub implements them.
- `OneSchoolParentDetails.OneSchoolParentId` is actually a PPAO id; `OneSchoolParentId` on search/create responses is the real parent id. Don't conflate.
- `FeatureFlagsOptions` lives in `src/Core/Config/` but is in namespace `WebCommon.Config`.
- Two HMAC implementations exist: [src/Core/Infrastructure/Hmac.cs](src/Core/Infrastructure/Hmac.cs) and [src/ConsentManagement/Hmac.cs](src/ConsentManagement/Hmac.cs) — change the one the caller actually imports.
- Student photos are resized and encrypted (`IEncryptDecrypt`) before upload; uploads go to a temp blob first and are moved by `PromoteTempPhoto`.

## Recipes

### How to add a OneSchool operation
1. Add request/response DTOs (`[Serializable]`, XML-serialisable) to [IOneSchoolContractRequirements.cs](src/Contracts/OneSchool/IOneSchoolContractRequirements.cs); optionally add the `[OperationContract]` line to the requirements interface for documentation.
2. Add constants to `OneSchoolServiceBusinessProcessId` and `OneSchoolServiceSystemExchangeId` (values come from DataHub/OneSchool).
3. Add the method to `IOneSchoolService` and implement it in `OneSchoolService` via `InvokeDetEipService<TIn,TOut>(…, nameof(Method), …)`.
4. If the request or response contains PII, add `IRemoveSensitiveData<T>` in `src/Core/Services/Scrubbers/` — assembly scanning registers it (Production only).
5. Implement the operation in the OneSchoolStub (out of scope; see [README.md](README.md) §Running) so local dev works.

### How to change retry / circuit-breaker behaviour
Tune via config section `CircuitBreaker:OneSchoolService` (properties in [CircuitBreakerOptions.cs](src/Core/Config/CircuitBreakerOptions.cs)). Retry count is `Constants.NoOfRetryAttempts`. Remember breakers are static per service name — restart required.

### How to change allowed HTML
Edit [src/Core/antisamy.xml](src/Core/antisamy.xml) (embedded resource); keep the resource name `Core.antisamy.xml`.

## Testing notes

`OneSchoolService` has a secondary constructor without circuit-breaker options (applies `OneSchoolServiceCircuitBreakerOptions` defaults) — convenient when constructing it by hand. Locally, the OneSchoolStub stands in for EIP using `BasicHttpBinding`.

## Related

- [web-host.md](web-host.md) — overall DI/module registration in Web.
- [web-student-data.md](web-student-data.md), [web-onboarding.md](web-onboarding.md), [web-payments.md](web-payments.md) — main consumers of `IOneSchoolService`.
- [data-domain.md](data-domain.md) — repositories and mapping.
- [messaging-contracts.md](messaging-contracts.md) — other Contracts content, logging helpers.
- [../guides/build-config.md](../guides/build-config.md) — options/secrets.
