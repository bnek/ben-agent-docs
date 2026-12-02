---
summary: EF Core data model and persistence — ParentPortalDbContext, entities, entity configurations, repositories, domain services, Guard/exceptions, Core mapper.
read-when: Adding or changing an entity, table column, repository, or DB query; touching ModifiedOn stamping, transactions, comb GUIDs, QLD time, or IMapper.
covers: ["src/Domain/**", "src/Core/Repositories/**", "src/Core/Mapping/**"]
verified-at: b5be8ea1b
---

# Data & Domain

`Domain` is the leaf project holding the EF Core model (`ParentPortalDbContext`, entities, `IEntityTypeConfiguration`s), domain services (clock, comb GUIDs, `ModifiedOn` stamping), `Guard` and domain exceptions. `Core/Repositories` holds the EF repository implementations (and most repository interfaces); `Core/Mapping` holds the Autofac-backed `IMapper`. Feature-specific repository behaviour belongs to the feature docs — this doc covers the shared pattern.

## Key files

| File | Responsibility |
|---|---|
| [src/Domain/ParentPortalDbContext.cs](src/Domain/ParentPortalDbContext.cs) | DbSets, explicit `ApplyConfiguration` list, generic `GetAll/Add/Update/AddRange/Delete`, audited `SaveChangesAsync`, `BeginTransaction`, `ExecuteWithEfDbExecutionStrategy` |
| [src/Domain/IParentPortalDbContext.cs](src/Domain/IParentPortalDbContext.cs) | Interface everything depends on (repos never take the concrete context) |
| [src/Domain/IoC/DomainModule.cs](src/Domain/IoC/DomainModule.cs) | Autofac registration used by `Web` and `WebAdmin` (and integration tests) |
| [src/Domain/IoC/RegistrationProvider.cs](src/Domain/IoC/RegistrationProvider.cs) | `UseDomain()` — MS DI equivalent, used by out-of-scope hosts (e.g. PushNotifications.Api) |
| [src/Domain/IoC/DbContextOptionsFactory.cs](src/Domain/IoC/DbContextOptionsFactory.cs) | SQL Server options with `EnableRetryOnFailure()` |
| [src/Domain/Entities/AggregateRoot.cs](src/Domain/Entities/AggregateRoot.cs) | Base for every persisted root; only carries `ModifiedOn` |
| [src/Domain/EntityConfiguration/](src/Domain/EntityConfiguration/) | One configuration per entity, deriving from `DefaultAggregateRootEntityConfiguration<T>` |
| [src/Domain/Entities/Users/User.cs](src/Domain/Entities/Users/User.cs) | Central aggregate (students, delegated students, PPAO ids, T&C acceptances stored as JSON) |
| [src/Domain/Services/](src/Domain/Services/) | `QParentsClock`, `CombGuidGeneratorService`, `AuditService` (ModifiedOn stamping) |
| [src/Domain/Repositories/IUserRepository.cs](src/Domain/Repositories/IUserRepository.cs) | The only repository interface living in Domain |
| [src/Core/Repositories/](src/Core/Repositories/) | All EF repository implementations + the other `I*Repository` interfaces; `DataPage<T>` paging result |
| [src/Core/Mapping/Mapper.cs](src/Core/Mapping/Mapper.cs) | Resolves `IMapper<TSource,TDestination>` from the Autofac scope |
| [src/Domain/Validation/Guard.cs](src/Domain/Validation/Guard.cs) | `AgainstNullOrWhitespace`, `AgainstMaxStringLength`, `AgainstNonEqualValues` |
| [src/Domain/Exceptions/](src/Domain/Exceptions/) | `DomainException` → `NotFoundException`, `NotAuthorisedException`; plus two plain `Exception` subclasses for delegate-viewer invitations |

## Flow

Save path for any repository write:

1. Repository calls `IParentPortalDbContext.Add/Update/Delete/AddRange` (generic, constrained to `AggregateRoot`).
2. `SaveChangesAsync(ct, withAudit: true)` → `AuditService.SetAuditData(this)` stamps `ModifiedOn` with `IQParentsClock.QldNow` on every Added/Modified `AggregateRoot`, then calls EF `SaveChangesAsync`.
3. Reads use `GetAll<T>(noTracking)`; repositories normally pass `true` (no tracking) and then call `Update(entity)` to re-attach on write (see `UserRepository.InsertOrReplaceAsync`).

## Invariants & gotchas

- **No EF migrations.** Schema changes go through the out-of-scope `DbUp` project (see [README.md](README.md) §Setup/§Running). Changing an entity configuration without a matching DbUp script breaks at runtime. Integration tests build the schema from the model with `Database.GenerateCreateScript()` (`src/TestCommon/Infrastructure/TestDbHelper.cs`), so tests can pass even if the DbUp script is missing.
- **Configurations are registered by hand** in `ParentPortalDbContext.OnModelCreating` — a new `*EntityConfiguration` class is ignored until it is added there. Configurations are `internal`.
- **Two "audit services" exist.** `Domain.Services.IAuditService` only stamps `ModifiedOn`. Audit *log* rows (`AuditRecord`) are written by `Infrastructure.Auditing.BaseAuditService` via `IAuditRecordRepository` — see [messaging-contracts.md](messaging-contracts.md). Don't confuse the two interfaces (same name, different namespaces).
- `SaveChangesAsync(ct, false)` skips `ModifiedOn` stamping — used for audit archiving (`AuditRecordRepository.ArchiveAuditRecordsAsync`) and test seeding. `ModifiedOn` is required (`DefaultAggregateRootEntityConfiguration`), so new rows saved with `withAudit: false` need it set some other way.
- **Retry strategy + transactions.** `EnableRetryOnFailure()` is on, so a user-initiated transaction must be wrapped: `ExecuteWithEfDbExecutionStrategy(async () => { using var tx = await BeginTransaction(); ... })`. The only usage is `src/Web/Controllers/QParentsApiController.cs` (see [web-host.md](web-host.md)).
- **Connection-string key differs by registration path:** `DomainModule` reads `ConnectionStrings:ParentPortalDbContext`; `UseDomain()` reads connection string `QParents` (throws if missing). See [build-config guide](../guides/build-config.md).
- `DomainModule` registers the context `InstancePerLifetimeScope`; clock, `AuditService`, comb GUID generator are singletons. For background/batch work create a child scope and resolve a fresh context (pattern in `AuditRecordRepository.ArchiveAuditRecordsAsync`).
- **JSON columns on `User`.** `Students`, `DelegatedStudents`, `PPAOIds`, `UpdatedDetails`, `VerifiedIdentityDocuments`, `LastAcceptedTermsAndConditions` are Newtonsoft-serialised into `*Json` columns using `PrivateResolver` + non-public default ctors (`UserEntityConfiguration`). They're not queryable in LINQ; renaming a property/private field on those nested types silently drops data on read.
- **`ParentUserLookup` mirrors `User.PPAOIds`.** `UserRepository.InsertOrReplaceAsync` re-syncs the lookup table after saving the user (and skips PPAO ids already owned by another user). Always save users through the repository, never `dbContext.Users` directly. `IsOtherUserAssociatedWithPPAOId` returns `false` when `FeatureFlagsOptions.PPAOIdCheck` is off.
- Entities use private/protected setters and a private parameterless ctor "required by EF"; mutate through entity methods (e.g. `User.AddPPAOId`).
- Time is Queensland (`Australia/Brisbane`, NodaTime) via `IQParentsClock`; never use `DateTime.Now` in domain code. `ICombGuidGeneratorService` produces SQL Server-ordered COMB GUIDs (`RT.Comb` `Provider.Sql`) — use it for new clustered-key ids.
- Repository interface location is split: `IUserRepository` is in `src/Domain/Repositories/`, all others sit next to their implementation in `src/Core/Repositories/`.

## Recipes

### How to add a new entity/table
1. Add the class under `src/Domain/Entities/{Feature}/`, deriving from `AggregateRoot`, with a private parameterless ctor and private setters.
2. Add `src/Domain/EntityConfiguration/{Entity}EntityConfiguration.cs` deriving from `DefaultAggregateRootEntityConfiguration<T>`; call `base.Configure(builder)` first; set table name and key explicitly.
3. Add a `DbSet<T>` to both `ParentPortalDbContext` and `IParentPortalDbContext`, and an `ApplyConfiguration(...)` line in `OnModelCreating`.
4. Write the DbUp migration script (out of scope project `src/DbUp`).

### How to add a repository
1. Add `I{Name}Repository.cs` and `{Name}Repository.cs` in `src/Core/Repositories/`; inject `IParentPortalDbContext` via primary ctor.
2. No manual registration: `Web`'s and `WebAdmin`'s `AutofacModules/RepositoriesModule.cs` scan the Core assembly for types ending in `Repository` (`InstancePerLifetimeScope`, `AsImplementedInterfaces`). The class name must end in `Repository`.
3. For paged admin searches return `DataPage<T>` (see `AnnouncementRepository.SearchAsync`).

### How to add a mapper
Implement `IMapper<TSource,TDestination>` (both `Map(source)` and `Map(source, objectToEnrich)`), e.g. `VerifiedDocumentToDvsVerificationResultMapper`. The hosts' `Mappers`/`MapperModule` Autofac modules scan the assembly; callers use `IMapper.Map<TSource,TDestination>()`, which throws `ApplicationException` if none is registered.

## Testing notes

- Repositories are usually substituted with NSubstitute in unit tests (`Substitute.For<IUserRepository>()`).
- EF-backed integration tests register `DomainModule` against a per-run test DB created by `TestDbHelper` (schema from `GenerateCreateScript()`, seeded with one T&C row and a few schools, saved with `withAudit: false`). CI excludes `TestCategory=EF` tests (`auzre-pipelines/build-and-test.yml`).

## Related

- [web-host.md](web-host.md) — DI wiring and the transactional controller base.
- [messaging-contracts.md](messaging-contracts.md) — audit-record creation (`Infrastructure/Auditing`).
- [web-payments.md](web-payments.md), [web-delegated-viewers.md](web-delegated-viewers.md), [consent-notifications.md](consent-notifications.md) — feature-specific repositories.
- [../guides/build-config.md](../guides/build-config.md) — connection strings and local SQL Server.
