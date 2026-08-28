# Scheduling, Plugins, and Events Breaking Changes (CMS 12 → CMS 13)

Load this file when scheduled job, `EPiServer.PlugIn`, event system, or cache APIs fail to compile or behave differently after the upgrade.

## Plugin system removed

`EPiServer.PlugIn` is no longer supported. Its stored procedures and database tables are gone too. Obsoleted types:

`AssemblyTypeInfo`, `ICustomPlugInDataLoader`, `ICustomPlugInLoader`, `IPlugInDescriptorRepository`, `PlugInDescriptor`, `PlugInDescritorChangedEventArgs`, `PlugInDescriptorRepositoryExtensions`, `PlugInException`, `PlugInLocator`.

Fully removed (WebForms-era):
- `PagePlugInAttribute`
- `PlugInPropertyAttribute`
- `PlugInSettings` — storing plugin settings is no longer supported; use your own storage

`PlugInDescriptor` lost `Save`, `Load`, `LoadAll`, and the `PlugInDescriptorSaved` event. `PlugInLocator` lost `FindPlugInTypes` and `Search`. Both moved to `IPlugInDescriptorRepository`, which is itself obsolete.

### `PropertyDefinitionTypePlugInAttribute`

Now inherits `EPiServer.DataAnnotations.PropertyDefinitionTypeAttribute` instead of `PlugInAttribute`, and several properties were dropped. Use `PropertyDefinitionTypeAttribute` directly.

Set the `DataType` property when the type inherits `PropertyData` directly. Registering a property definition type for `IPropertyBlock` types is not supported.

This attribute is slated for removal in CMS 14 — suppress the warning and plan the move.

---

## Scheduled jobs

### All jobs must inherit `ScheduledJobBase`

Jobs registered through custom methods are no longer supported. `EPiServer.DataAbstraction.ScheduledMethod` is gone.

```csharp
// Before
[ScheduledPlugIn(DisplayName = "My Job")]
public class MyJob : JobBase { }

// After
[ScheduledJob(DisplayName = "My Job")]
public class MyJob : ScheduledJobBase { }
```

### `ScheduledPlugInAttribute` changes

- Now inherits `EPiServer.Scheduler.ScheduledJobAttribute`, not `PlugInAttribute`. Only the properties relevant to scheduled jobs survive.
- **Unassigned `InitialTime` now produces a randomized start time** so jobs don't all fire simultaneously. Code or ops runbooks that assumed a deterministic start time will drift.
- `IntervalLength` now defaults to `1`.

### `ScheduledJob` class changes

- Custom constructors removed — use the default constructor.
- `InstanceData` removed; binary-serialized state is no longer persisted.
- `PingTime` removed in favor of `EPiServer.Scheduler.SchedulerOptions.PingTime`.
- **`Name` is now the job's type name, not the attribute's display name.** Lookups by display name silently return nothing.

### `IScheduledJobRepository`

`Get(string, string, string)` ignores the `method` argument. Additional `Get` overloads were added.

### Orphaned job registrations

Removing third-party packages (Search & Navigation, Forms, NotFoundHandler, Sitemaps) leaves orphaned job rows in the database. They produce non-blocking startup warnings. Delete them in the admin UI under **Settings > Scheduled Jobs**.

---

## Event system

### Security model changed

The event provider is now responsible for message security and integrity. CMS accepts any message the provider accepts. The old checksum plus site-identifier verification — which existed for unsecured shared providers like WCF over UDP — is gone. If you run a custom provider on an unsecured transport, implement integrity checking inside the provider.

- `EventMessage` — `VerificationData` and `SiteId` removed.
- `IEventMessageFactory.Create` — no longer takes a checksum parameter.
- `EventProvider.ValidateMessageIntegrity` — no longer used by the event system.

### Known types

Register known parameter types with `services.TryAddCmsEventsParameterType<T>()` instead of `EventsServiceKnownTypeAttribute`. `EventsServiceKnownTypesLookup` is replaced by `EventProviderOptions.ParameterTypes`.

### ChangeNotification

`EPiServer.Events.ChangeNotification` moved to its own package. Add the `EPiServer.Events.ChangeNotification` `PackageReference` and call `AddCmsChangeNotification()`.

---

## Caching

- `EPiServer.CacheManager` is obsolete. Use `ISynchronizedObjectInstanceCache` from the container directly.
- `ISynchronizedObjectInstanceCache` — the `SynchronizationFailedStrategy` setting is no longer applied.

Older versions of `Gulla.Episerver.SqlStudio` reference `ISynchronizedObjectInstanceCache` in a way that breaks on CMS 13. Upgrade to 3.0.2 or later.
