---
summary: How the hosts send Service Bus commands/publish events, how the Contracts library defines messages, plus the shared audit-record base service and Serilog helpers.
read-when: Adding or changing a bus command/event, sending one from Web/WebAdmin, touching correlation IDs, audit records, or the Serilog binary-data policy.
covers: ["src/Infrastructure/**", "src/Contracts/**", "src/Web/AutofacModules/BusModule.cs", "src/Web/AutofacModules/AuditingModule.cs", "src/Web/AutofacModules/CorrelationModule.cs", "src/WebAdmin/AutofacModules/BusModule.cs", "src/WebAdmin/AutofacModules/CorrelationModule.cs"]
verified-at: b5be8ea1b
---

# Messaging, contracts, auditing & logging helpers

`Contracts` defines the message types (`ICommand` → Service Bus queue, `IEvent` → Service Bus topic) and shared DTOs. `Infrastructure` provides the sending side (`IBusCommandSender`, `IBusEventPublisher`), the receive-side dispatchers used by workers, the `BaseAuditService` audit-record writer and a Serilog destructuring policy. Message **handlers** live in `src/Workers.Cli` (out of scope); this doc covers contracts and sending only.

## Key files
| File | Responsibility |
|---|---|
| [src/Web/AutofacModules/BusModule.cs](src/Web/AutofacModules/BusModule.cs) / [WebAdmin](src/WebAdmin/AutofacModules/BusModule.cs) | Host entry: registers `MessagingModule` with the `Contracts` assembly and the `ServiceBus` connection string (called from each host's `Program.cs`). |
| [src/Infrastructure/Messaging/MessagingModule.cs](src/Infrastructure/Messaging/MessagingModule.cs) | Autofac wiring: singleton client provider, sender, publisher, dispatchers. |
| [src/Infrastructure/Messaging/ServiceBusClientProvider.cs](src/Infrastructure/Messaging/ServiceBusClientProvider.cs) | At startup scans assemblies, creates/opens one queue per `ICommand` type and one topic (+ `parentportal` subscription) per `IEvent` type. |
| [src/Infrastructure/Messaging/BusCommandSender.cs](src/Infrastructure/Messaging/BusCommandSender.cs) | `SendAsync<T>` — fills `CorrelationId`, serialises, sends to queue `typeof(T).Name`. |
| [src/Infrastructure/Messaging/BusEventPublisher.cs](src/Infrastructure/Messaging/BusEventPublisher.cs) | `PublishAsync<T>` — same, to topic `typeof(T).Name`. |
| [src/Infrastructure/Messaging/MessageSerialiser.cs](src/Infrastructure/Messaging/MessageSerialiser.cs) | `DataContractSerializer` + binary XML body; copies correlation id onto the message. |
| [src/Infrastructure/Messaging/CommandDispatcher.cs](src/Infrastructure/Messaging/CommandDispatcher.cs) / [EventDispatcher.cs](src/Infrastructure/Messaging/EventDispatcher.cs) | Worker side: open a request-tagged lifetime scope with a `WorkerContextCorrelationIdSource`, run every `IBusCommandHandler<T>` / `IBusEventHandler<T>`. |
| [src/Infrastructure/Messaging/OldBindingExtensionConfigProvider.cs](src/Infrastructure/Messaging/OldBindingExtensionConfigProvider.cs) | Legacy Azure WebJobs converter so functions can bind binary-XML messages to `ICommand` types. Not used by Web/WebAdmin. |
| [src/Contracts/ICommand.cs](src/Contracts/ICommand.cs) / [IEvent.cs](src/Contracts/IEvent.cs) | Marker interfaces; both only require `string CorrelationId { get; set; }`. |
| [src/Contracts/ContractsAssembly.cs](src/Contracts/ContractsAssembly.cs) | Empty marker class used to locate the assembly for scanning. |
| [src/Contracts/Commands/SendEmail.cs](src/Contracts/Commands/SendEmail.cs) | Abstract base for the `Send*Email` commands (Qid, To, Subject, TemplateName, Attachments). |
| [src/Infrastructure/Auditing/BaseAuditService.cs](src/Infrastructure/Auditing/BaseAuditService.cs) | Writes `AuditRecord` rows via `IAuditRecordRepository`; subclasses supply `GetCurrentUserQId()`. |
| [src/Web/AutofacModules/AuditingModule.cs](src/Web/AutofacModules/AuditingModule.cs) | Registers `Web.Infrastructure.WebAuditService` (per lifetime scope). |
| [src/Web/AutofacModules/CorrelationModule.cs](src/Web/AutofacModules/CorrelationModule.cs) | Registers `HttpContextCorrelationIdSource` (WebCommon) as `ICorrelationIdSource`; WebAdmin has an identical module. |
| [src/Infrastructure/Logging/SerilogConfigurationExtensions.cs](src/Infrastructure/Logging/SerilogConfigurationExtensions.cs) | `.PreventLoggingOfBinaryData()` — destructuring policy that drops `byte[]` properties. |

## Flow
Sending a command from a host (e.g. `bus.SendAsync(new InviteDelegateViewer { ... })` in `Web/CommonControllerLogic/DelegateViewerCommonController.cs`):
1. `BusCommandSender` takes `typeof(T).Name` as the queue name.
2. If `CorrelationId` is blank it is taken from `ICorrelationIdSource` (HTTP request correlation id in hosts, message id in workers).
3. `ServiceBusClientProvider.QueueClientAsync(name)` returns the sender created at startup — throws `ArgumentException` if the type wasn't in the scanned assemblies.
4. `MessageSerialiser.CreateMessageAsync` builds a binary-XML `ServiceBusMessage`; it is sent.
5. A `Workers.Cli` handler (`IBusCommandHandler<InviteDelegateViewer>`) receives it via `CommandDispatcher`.

Events follow the same path through `BusEventPublisher` → topic → `parentportal` subscription → `EventDispatcher`.

## Invariants & gotchas
- **The class name is the wire contract.** Queue/topic names are `typeof(T).Name`; renaming a contract class creates a new queue/topic and orphans in-flight messages. Misspellings such as `AbsenceReasonSubmiting` are load-bearing — don't "fix" them.
- **Interface, not folder, decides queue vs topic.** `Contracts/Messages/` contains both commands (`InviteDelegateViewer : ICommand`) and events (`AbsenceReasonSubmiting : IEvent`); `Commands/` and `Events/` are mostly but not strictly consistent.
- **Contracts must stay `DataContractSerializer`-friendly**: public parameterless constructor (`new()` constraint on `SendAsync`/`PublishAsync`), public get/set properties. Changing property names/types breaks deserialisation of queued messages.
- **Startup creates infrastructure.** `ServiceBusClientProvider.Create` runs synchronously when the singleton is first resolved, calls the admin API for every contract type and auto-creates partitioned queues/topics. Failures are only logged as warnings, so a missing permission surfaces later as a send failure. The connection string therefore needs manage rights for first-time creation.
- Every topic gets exactly one subscription named `parentportal` (hard-coded constant in `ServiceBusClientProvider`).
- **Use an isolated Service Bus locally**: hosts and workers on a shared bus will consume each other's messages (see [README.md](README.md) §Running re `syncSchools`).
- `BusCommandSender`/`BusEventPublisher` have a second constructor without `ICorrelationIdSource`; with no source and no explicit `CorrelationId`, they throw. `EventDispatcher` registers the two-argument constructor explicitly for this reason.
- Dispatchers generate a new correlation id when an old message has none, and rethrow handler exceptions (Service Bus retry/dead-letter applies).
- **Two `IAuditService` interfaces.** `Infrastructure.Auditing.IAuditService` writes audit-trail records (implemented by `WebAuditService : BaseAuditService` in both hosts). `Domain.Services.IAuditService.SetAuditData(DbContext)` stamps EF audit columns — see [data-domain.md](data-domain.md). Web code disambiguates with `using IAuditService = Infrastructure.Auditing.IAuditService;`.
- `BaseAuditService` silently skips records when the QId is null or `Guid.Empty` (e.g. anonymous requests).
- Logging setup for the hosts is in `Web/LoggerSetup.cs` and `WebAdmin/Infrastructure/LoggerSetup.cs`; both chain `.PreventLoggingOfBinaryData()` — keep it when changing logger config, `byte[]` payloads (PDFs, photos) can cause `OutOfMemoryException`.
- The package actually used is `Azure.Messaging.ServiceBus` (`ServiceBusClient`/`ServiceBusSender`), not the legacy `Microsoft.Azure.ServiceBus`.
- `src/Infrastructure/Infrastructure - Backup.csproj` is a stray file next to `Infrastructure.csproj`; don't edit it.

## Recipes
### How to add a new command (or event)
1. Add a class to `src/Contracts/Commands/` (events: `src/Contracts/Events/`) implementing `ICommand` (`IEvent`) with a parameterless constructor and a `CorrelationId` property. For emails, derive from `SendEmail`.
2. No registration needed in Web/WebAdmin — `ServiceBusClientProvider` discovers it via `ContractsAssembly` at startup.
3. Send it: inject `IBusCommandSender` and call `SendAsync(new MyCommand { ... })` (events: `IBusEventPublisher.PublishAsync`). Leave `CorrelationId` unset in hosts.
4. Add the handler in `src/Workers.Cli/Handlers/` implementing `IBusCommandHandler<MyCommand>` (auto-registered by `Workers.Cli/AutofacModules/HandlersModule.cs`).

### How to write an audit record
Inject `Infrastructure.Auditing.IAuditService` and call `CreateAuditRecord(AuditAction.X, details)` (uses the current user) or `CreateAdminAuditRecord(...)` for staff actions. New `AuditAction` values belong to the Domain enum ([data-domain.md](data-domain.md)).

## Testing notes
- Integration tests swap the real bus for `src/TestCommon/Helpers/ServiceBus/InMemoryBus.cs` (registered by `TestCommon/AutofacModules/BusModule.cs`), which implements both `IBusCommandSender` and `IBusEventPublisher` and resolves handlers in-process.
- `src/Tests/Conventions/WorkerConventions.cs` checks handler conventions across contract types.

## Related
- [web-host.md](web-host.md) — host DI wiring and correlation-id middleware
- [data-domain.md](data-domain.md) — `AuditRecord`, `AuditAction`, `IAuditRecordRepository`, EF audit stamping
- [web-delegated-viewers.md](web-delegated-viewers.md), [web-onboarding.md](web-onboarding.md) — main senders of commands
- [../guides/build-config.md](../guides/build-config.md) — `ServiceBus` connection string and local environment
