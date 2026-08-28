---
name: cms13-migration
description: "Use this skill when moving an Optimizely CMS solution from CMS 12 to CMS 13, or when fixing the fallout of that upgrade. Covers planning and auditing the upgrade, retargeting an EPiServer/Optimizely solution to .NET 10, updating EPiServer.* packages, and resolving the resulting build errors, startup failures, and database migration problems. Reach for it whenever a CMS 12 API no longer compiles or resolves — SiteDefinition, ISiteDefinitionResolver, PageReference, DynamicProperty, ContentArea.FilteredItems, XhtmlString.ToHtmlString, IContentRouteEvents, PlugInAttribute, ServiceLocator/IServiceLocator, IContentTypeRepository<T> — or when a CMS 13 site fails at startup with an unregistered service or module. DO NOT USE FOR: CMS 11-to-12 or CMS 13-to-14 upgrades, greenfield CMS 13 projects, Optimizely Commerce, or Optimizely Graph query changes unrelated to a CMS upgrade."
compatibility: "Source: Optimizely CMS 12 (net6.0/net8.0). Target: CMS 13 (net10.0). Requires the .NET 10 SDK, Visual Studio 2026 (18.0+) or an equivalent IDE, and NuGet source https://api.nuget.optimizely.com/v3/index.json."
---

# Optimizely CMS 12 → CMS 13 Migration

## Gotchas

These are silent failures that won't produce an obvious error at the right moment — watch for them throughout the migration.

**Build-time traps**

- **`ServiceLocator.Current.GetInstance<T>()` no longer compiles anywhere.** The extension came from `ServiceLocatorExtensions`, which is removed. `ServiceLocator.Current` still works and now returns `IServiceProvider`, but you must switch to `.GetRequiredService<T>()` from `Microsoft.Extensions.DependencyInjection`. The fix varies by context — see Step 6.
- **`context.Locate.Advanced` inside `IConfigurableModule.Initialize()` fails.** `InitializationEngine.Locate` returns the removed `IServiceLocator`. Use `context.Services.GetRequiredService<T>()`.
- **The DI namespace change is a confusing build failure.** With `using Microsoft.Extensions.DependencyInjection;`, `AddCmsCore()` reports "no overload" rather than "not found". Change to `using EPiServer.DependencyInjection;`.
- **`IApplicationResolver` and `IRoutableApplication` live in `EPiServer.Applications`, not `EPiServer.Web`.** Missing this `using` causes a flood of "type or namespace not found" errors right after you migrate `SiteDefinition.Current`. In Razor views you need both `@using EPiServer.Applications` and a fully-qualified `@inject` (Step 7).
- **The start page replacement is `ContentReference.StartPage`.** The published API replacement map still shows `(_appResolver.GetByContext() as IRoutableApplication)?.EntryPoint` — that is superseded CMS 13 preview guidance, now reserved for cases needing an explicit application context.
- **`ContentArea.FilteredItems` is obsolete but still compiles.** It no longer respects rendering filters. Use `ContentArea.Items`.
- **`IContentSaveValidate<T>` gained a required `SkipOption` property.** Existing implementations stop compiling. Inherit `ContentValidatorBase<T>`.

**Startup traps**

- **Every referenced package must be registered or fully removed.** CMS 13 discovers packages by assembly scanning, so a `PackageReference` with no matching `Add*()` call crashes at startup with `No service for type 'X' has been registered`, `Unable to find a module by assembly 'X'`, or `No policy found` in the admin UI. No compile-time signal.
- **`AddContentGraph()` must be called before `AddContentManager()`.** Content Manager depends on Graph infrastructure; the reverse order fails at startup.
- **`IValidate<T>` validators are silently dropped.** They are no longer auto-discovered — each needs `services.AddCmsValidator<T>()` or it simply never runs.
- **Visitor Groups are not enabled by default.** Without `AddVisitorGroupsMvc()` and `AddVisitorGroupsUI()`, criteria and personalization silently disappear (Step 4).
- **`/lang` folder localization files are no longer auto-registered.** The provider that scanned `/lang` on startup is gone; XML language files must become embedded resources. See [`references/localization-and-importexport.md`](references/localization-and-importexport.md).

**Runtime and data traps**

- **The database migration is irreversible.** A CMS 12 application cannot run against a CMS 13 database. The pre-upgrade backup is the only rollback path — take it before first startup.
- **Tab/group names with spaces compile fine but break the DB.** The upgrade auto-migrates invalid names (`"Meta Data"` → `G_MetaData`) while your code constants keep the old value. The tab silently stops rendering its properties.
- **`ScriptParserOptions.SavingMode` now defaults to `ThrowException`.** Content that previously saved with inline scripts or unsafe HTML now throws `InvalidPropertyValueException`. Test content editing after the upgrade.
- **References are now validated on save.** `ContentReference`, `ContentArea`, and Url properties pointing at deleted content throw. Migration and import code needs `SaveAction.SkipReferenceValidation`.
- **`IApprovalEngine` enforces the approval workflow before publishing.** Content under an approval definition throws `ValidationException` on `SaveAction.Publish`. Bypassing requires Administer rights plus `SaveAction.SkipApprovalValidation` — see [`references/security-and-access-control.md`](references/security-and-access-control.md).
- **`SiteDefinition.Current.StartPage` returns an empty reference rather than throwing.** Code guarding with `!ContentReference.IsNullOrEmpty(...)` falls through silently.
- **`IContentVersionRepository.List` returns `totalCount = -1`** unless you set `VersionFilter.IncludeTotalCount = true`.
- **`ContentService.Copy` and `ContentChangeManager.Copy` no longer publish the copy.** Code that expected a live copy now silently produces a draft.
- **`ScheduledJob.Name` is now the type name, not the attribute `DisplayName`.** Lookups by display name silently find nothing, and an unassigned `InitialTime` now randomizes the start time.
- **`LanguageLoaderOption.EvaluatePublishDates` now defaults to `true`.** Code that relied on loading unpublished or expired content gets nothing back.
- **Saving a non-culture-specific property in a non-master language now throws** `InvalidOperationException`, unless `ContentOptions.AllowModifiedMasterLanguageProperties` is set.
- **`ClientEditorAttribute.EditorConfiguration` JSON needs double-quoted property names.** It is parsed with `System.Text.Json`; single-quoted or unquoted keys deserialize to an empty configuration.

## Migration workflow

Work through the phases in order. Each phase ends with a validation gate — do not start the next phase until the gate passes.

Progress:

- [ ] **Phase 0 — Pre-upgrade audit** (step 0) — done on CMS 12, before any package change
- [ ] **Phase 1 — Foundation** (steps 1–5): target framework, incompatible packages, NuGet, service registration, Graph/Content Manager — **gate:** `dotnet restore` succeeds  
- [ ] **Phase 2 — API migration** (steps 6–17): service locator, Application model, `ContentReference`, content types, `ContentArea`, repositories, validation, `SaveAction`, routing, scheduled jobs — **gate:** `dotnet build` with zero errors  
- [ ] **Phase 3 — First run** (steps 18–20): database migration, application model, UI URLs — **gate:** the site starts and the admin UI loads
- [ ] **Phase 4 — Stabilize** (steps 21–24): Newtonsoft.Json, security review, obsolete warnings, end-to-end test

---

### Step 0 — Audit on CMS 12 before changing anything

Do all of this while the solution still builds and runs on CMS 12:

1. **Flush obsolete usages.** Set `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` and fix every `[Obsolete]` warning. CMS 13 removes APIs that CMS 12 only marked obsolete, so anything left here becomes a compile error later, mixed in with the real migration work.
2. **Inventory third-party packages** against Step 2. This is the single largest source of effort — identify it before you commit to a timeline.
3. **Document customizations**: custom scheduled jobs, content providers, initialization modules, editor descriptors, integration points.
4. **Back up the database.** The CMS 13 migration is irreversible and this backup is the only rollback path.
5. **Confirm prerequisites**: .NET 10 SDK installed, IDE with .NET 10 support.

ALWAYS complete this step before touching packages. Ask the user to confirm the database backup exists.

### Step 1 — Update .NET target framework

In every `.csproj` in the solution:

```xml
<TargetFramework>net10.0</TargetFramework>
```

Update Docker base images and CI/CD pipelines to use .NET 10 images.

The solution will not compile until Step 3 completes. That is expected — do not try to build yet.

### Step 2 — Remove or upgrade incompatible third-party packages

Several popular Optimizely ecosystem packages are incompatible with CMS 13. Act on each:

| Package | Action |
|---|---|
| `EPiServer.Find.Cms` | Remove — no CMS 13 release. Takes `Newtonsoft.Json` with it (Step 21) plus companions like `Geta.Optimizely.Categories.Find`. |
| `EPiServer.Forms` | Upgrade to 6.0.0+ |
| `EPiServer.Cms.WelcomeIntegration.UI` | Replace with `EPiServer.Cms.DamIntegration.UI` |
| `Gulla.Episerver.SqlStudio` | Upgrade to 3.0.2+ |
| `Geta.Optimizely.Categories` | Remove — **leaves orphaned `CategoryRoot`/`CategoryData` content types** causing "could not create instance" errors at startup |
| `Advanced.CMS.AdvancedReviews`, `Geta.NotFoundHandler.Optimizely`, `Geta.Optimizely.Sitemaps`, `Geta.Optimizely.GenericLinks`, `Geta.Optimizely.ContentTypeIcons`, `Stott.Optimizely.RobotsHandler` | Remove — incompatible; await an updated release |

This table reflects compatibility at the CMS 13 release; verify current status at <https://nuget.optimizely.com/> and the [upstream package list](https://docs.developers.optimizely.com/content-management-system/v13.0.0-CMS/docs/optimizely-third-party-packages-breaking-changes).

Two things that are bigger than they look:

- **Search & Navigation has no CMS 13 path.** Removing it means replacing content indexing, preview, and delivery with Optimizely Graph (Step 5) or your own provider — that is its own workstream, not a line item.
- **Do not migrate DAM assets during this upgrade.** The asset migration tooling ships after 13.0.0; the rest of the upgrade proceeds without it.

Read [`references/third-party-package-compatibility.md`](references/third-party-package-compatibility.md) for per-package removal steps and how to clean up orphaned content types and scheduled jobs.

ALWAYS ask the user whether to remove each incompatible package or wait for an update. If they want to wait, stop the migration — there is no partial path. If they want to remove, warn about the specific consequences and offer to find replacements or write custom code for the gap.

### Step 3 — Update NuGet packages

Bump every `EPiServer.*` and `Optimizely.*` package to the same CMS 13 version. Mismatched versions produce `NU1608`. After updating, add explicit `<PackageReference>` entries for any previously-transitive packages you use:

```xml
<!-- Add if you use these namespaces -->
<PackageReference Include="EPiServer.CMS.UI.AspNetIdentity" Version="13.x.x" />
<PackageReference Include="EPiServer.Cms.UI.VisitorGroups" Version="13.x.x" />
<PackageReference Include="EPiServer.Geolocation" Version="13.x.x" />       <!-- EPiServer.Personalization -->
<PackageReference Include="EPiServer.Blobs" Version="13.x.x" />             <!-- EPiServer.Framework.Blobs -->
<PackageReference Include="EPiServer.Cache" Version="13.x.x" />             <!-- EPiServer.Framework.Cache -->
<PackageReference Include="EPiServer.Events.ChangeNotification" Version="13.x.x" />
<PackageReference Include="EPiServer.Logging" Version="13.x.x" />
<PackageReference Include="EPiServer.HtmlParsing" Version="13.x.x" />
```

Call the matching registration methods in `Startup.cs` / `Program.cs` — `AddCmsBlobs()`, `AddCmsCache()`, `AddCmsGeolocation()`, `AddCmsChangeNotification()`, `AddCmsLinkAnalyzer()` — using the namespace from Step 4. Read [`references/framework-and-platform.md`](references/framework-and-platform.md) for the full extracted-package table.

### Step 4 — Fix service registration

The CMS registration extension methods moved namespace:

```csharp
// Before
using Microsoft.Extensions.DependencyInjection;

// After
using EPiServer.DependencyInjection;
```

Affected: `AddCms()`, `AddCmsCore()`, `AddCmsData()`, `AddCmsFramework()`, `AddTinyMce()`, `AddAdmin()`, `AddCmsUI()`, `AddCmsShell()`, `AddCmsShellUI()`, `AddCmsLinkAnalyzer()`, and the extracted-package methods in Step 3.

`AddCms()` remains the recommended entry point — it still composes the host, core, helpers, UI, admin, TinyMce, image library, and OAuth registrations. Two packages left that composition and now need both an explicit `PackageReference` and their own registration:

```csharp
services
    .AddCmsAspNetIdentity<ApplicationUser>()   // EPiServer.CMS.UI.AspNetIdentity
    .AddCms()
    .AddVisitorGroupsMvc()                     // EPiServer.Cms.UI.VisitorGroups
    .AddVisitorGroupsUI();
```

**The register-or-remove rule:** CMS 13 discovers referenced packages by assembly scanning. Every NuGet package the project references must either have its services registered or be removed entirely. A referenced-but-unregistered package fails at startup, not at build time. Match the symptom to the cause:

| Symptom | Cause |
|---|---|
| `'IServiceCollection' does not contain a definition for 'AddCmsCore'` | Missing `using EPiServer.DependencyInjection;` |
| Startup: `No service for type 'X' has been registered` | A referenced package is missing its `Add*()` call |
| Startup: `Unable to find a module by assembly 'X'` | A removed package still has references somewhere in the project |
| Admin UI: `No policy found` | A removed package was registering authorization policies that menu items depend on |

### Step 5 — Enable Optimizely Graph and Content Manager (opt-in)

Neither is enabled by default, and Graph is required for the full CMS 13 feature set (Content Manager, Opal, external content, content binding). Skip only if the solution deliberately goes without them. The Graph service must be enabled in the PaaS portal first.

```xml
<PackageReference Include="Optimizely.Graph.Cms" Version="13.x.x" />
<PackageReference Include="EPiServer.Cms.UI.ContentManager" Version="13.x.x" />
```

```csharp
services.AddContentGraph();     // must come first
services.AddContentManager();
```

ALWAYS warn the user if they already use Graph on CMS 12: the Graph schema has breaking changes between CMS 12 and CMS 13, so frontend queries need updating, DXP deployments need a parallel CMS 13 project rather than an in-place upgrade, and Conventions API indexing customizations need their own migration.

---

**Gate:** run `dotnet restore`. It must complete with no errors before continuing.

| Restore error | Resolution |
|---|---|
| `NU1202: Package X is not compatible with net10.0` | Third-party package has no .NET 10 build — remove it (Step 2) |
| `NU1608: Detected package version outside of dependency constraint` | Pin all `EPiServer.*` and `Optimizely.*` packages to the same CMS 13 version |
| Missing types after removing a package | A transitive dependency went with it — add it explicitly (commonly `Newtonsoft.Json`) |

### Step 6 — Remove service locator usages

`IServiceLocator`, `ServiceLocationHelper`, `ServiceLocatorExtensions`, `IInterceptorRegister`, `IRegisteredService`, and `IServiceConfigurationProvider` are all removed. `ServiceLocator.Current` survives and now returns `IServiceProvider`, but `GetInstance<T>()` is gone — use `GetRequiredService<T>()` from `Microsoft.Extensions.DependencyInjection`.

For anything the container constructs, switch to plain constructor injection:

```csharp
// Before
public class MyService
{
    public MyService() { _repo = ServiceLocator.Current.GetInstance<IContentRepository>(); }
}

// After
public class MyService
{
    public MyService(IContentRepository repo) { _repo = repo; }
}
```

Four contexts cannot use constructor injection and each has a different escape hatch:

| Context | Resolve with |
|---|---|
| `IConfigurableModule.Initialize` (`context.Locate.Advanced` is gone) | `context.Services.GetRequiredService<T>()` |
| Razor page base class (`RazorPage<TModel>`) | `Context.RequestServices.GetRequiredService<T>()` |
| Static extension method taking `IHtmlHelper` | `helper.ViewContext.HttpContext.RequestServices.GetRequiredService<T>()` |
| `ContentData` override such as `SetDefaultValues` | `ServiceLocator.Current.GetRequiredService<T>()` |

Read [`references/framework-and-platform.md`](references/framework-and-platform.md) for worked before/after examples of each, and for removed framework types not listed here.

### Step 7 — Migrate `SiteDefinition` → `Application`

Start with the two mechanical renames: `ISiteDefinitionResolver` → `IApplicationResolver`, `ISiteDefinitionRepository` → `IApplicationRepository`. Both live in `EPiServer.Applications`.

```csharp
// Before
using EPiServer.Web;
private readonly ISiteDefinitionResolver _siteResolver;

// After
using EPiServer.Applications;
private readonly IApplicationResolver _appResolver;
```

The static singleton properties have direct replacements that need no resolver at all:

| Before | After |
|---|---|
| `SiteDefinition.Current.StartPage` | `ContentReference.StartPage` |
| `SiteDefinition.Current.RootPage` | `ContentReference.RootPage` |
| `SiteDefinition.Current.WasteBasket` | `ContentReference.WasteBasket` |

These are now `ContentReference` rather than `PageReference`, which folds into Step 8.

Only reach for `(_appResolver.GetByContext() as IRoutableApplication)?.EntryPoint` when you need the entry point of a specific resolved application rather than the current request's start page.

#### Razor views

`ContentReference.StartPage` works directly in `.cshtml` with no injection:

```cshtml
@Html.MenuList(ContentReference.StartPage, ItemTemplate)
```

If a view does need the resolver, both `@using EPiServer.Applications` **and** a fully-qualified `@inject` are required, because Razor view compilation resolves namespaces differently than C# files:

```cshtml
@using EPiServer.Applications
@inject EPiServer.Applications.IApplicationResolver AppResolver
```

Read [`references/sites-and-routing.md`](references/sites-and-routing.md) for the full obsoleted-type list, host configuration changes, and `UriSupport` replacements.

### Step 8 — Replace `PageReference` with `ContentReference`

`PageReference` is obsolete everywhere. This is mostly a global find-and-replace to `ContentReference`, with one judgement call.

On page and block **properties**, the replacement loses the implicit page-only constraint. Where a `PageReference` property was meant to accept pages only, restore the validation explicitly:

```csharp
// Before
public virtual PageReference ContactPageLink { get; set; }

// After
[AllowedTypes(typeof(PageData))]
public virtual ContentReference ContactPageLink { get; set; }
```

Everywhere else, replace the type without adding `[AllowedTypes]`, and drop the now-redundant casts:

```csharp
// Before
PageReference pageRef = page.ContentLink as PageReference;
new SelectItem { Value = page.PageLink }

// After
ContentReference pageRef = page.ContentLink;
new SelectItem { Value = page.ContentLink }
```

The `PageData` properties `ContentLink`, `ParentLink`, and `ArchiveLink` now return `ContentReference`, and the instance property `page.PageLink` is obsolete — replace it with `page.ContentLink` in `.cshtml` views too.

### Step 9 — Fix content type / tab naming

CMS 13 enforces a strict naming rule on content types, property definitions, property definition types, and tab definitions: 2–255 characters matching `^[A-Za-z][_0-9A-Za-z]+`. Spaces and special characters are rejected. The database auto-migrates invalid names on upgrade, but your code constants do not — fix both.

Check all `[GroupDefinitions]` classes and `[ContentType]` / `[TabDefinition]` attributes:

```csharp
// Before
[Display(Name = "Meta Data")]
public const string MetaData = "Meta Data";  // space — invalid

// After
[Display(Name = "Meta Data")]
public const string MetaData = "MetaData";   // no space
```

When you need the prefix table for auto-migrated names (`CT_`, `PD_`, `PDT_`, `G_`) or the complete Dynamic Property removal list, read [`references/content-types-and-properties.md`](references/content-types-and-properties.md).

### Step 10 — Remove Dynamic Properties

Delete all usages of `DynamicProperty`, `DynamicPropertyCollection`, `DynamicPropertyBag`, and related types. No replacement exists — migrate data to regular content properties.

Read [`references/content-types-and-properties.md`](references/content-types-and-properties.md) if you need the complete list of removed types.

### Step 11 — Fix `ContentArea` and `XhtmlString` usages

```csharp
// Before
var items = contentArea.FilteredItems;
var html = xhtmlString.ToHtmlString(User);

// After
var items = contentArea.Items; // or use IContentAreaItemsRenderingFilter
// For XhtmlString: use @Html.PropertyFor() / Tag Helpers in views
```

Replace `IContentAreaLoader.Get()` → `.LoadContent()`.
Replace `ContentAreaItemExtensions.GetContent()` → `.LoadContent()`.

Read [`references/content-management-and-repository.md`](references/content-management-and-repository.md) if you encounter other `ContentArea`, `XhtmlString`, `PropertyString`, or `PropertyLongString` members that don't compile.

### Step 12 — Fix `IContentTypeRepository` generic usages

Drop the generic parameter and cast the result of `Load()` instead:

```csharp
// Before
private readonly IContentTypeRepository<PageType> _repo;
var pageType = _repo.Load(name);

// After
private readonly IContentTypeRepository _repo;
var pageType = _repo.Load(name) as PageType;
```

Both the lookup and the cast can produce `null`, so make the surrounding method's return type nullable and add null checks — the generic version hid this.

`Save` also changed: it now saves the type's `PropertyDefinitions` too, and **deletes property definitions not present in the collection** even when they hold data. Pass `ContentTypeSaveOptions.KeepUndefinedPropertyDefinitions` if that is not what you want.

### Step 13 — Fix `PropertyString` / `PropertyLongString` accessors

```csharp
// Before: prop.PublicString, prop.PublicLongString
// After:  prop.String,       prop.LongString
```

### Step 14 — Fix validation

Validators are no longer auto-discovered, and the interface gained a required member:

```csharp
// Every IValidate<T> implementation needs an explicit registration
services.AddCmsValidator<MyContentValidator>();
```

`IContentSaveValidate<T>` now requires a `SkipOption` property of type `ContentValidationSkipOption`. Inherit `ContentValidatorBase<T>` rather than implementing it by hand.

CMS 13 also validates that referenced content actually exists when saving `ContentReference`, `ContentArea`, and Url properties, and enforces `RequiredForPublish` / `MinElements` when a block is created from a content area, not only on publish. Read [`references/content-management-and-repository.md`](references/content-management-and-repository.md) when a save that used to succeed now throws `ValidationException`.

### Step 15 — Update `SaveAction` values

| Before | After |
|---|---|
| `SaveAction.None` | `SaveAction.Default` |
| `SaveAction.DelayedPublish` | `SaveAction.Schedule` |

Three new skip flags exist for programmatic saves that must bypass the new validation: `SkipReferenceValidation`, `SkipApprovalValidation` (requires Administer rights), and `SkipDataValidation`, plus the composite `SkipValidation`. Use the narrowest flag that unblocks the scenario.

### Step 16 — Fix routing events

```csharp
// Before
private readonly IContentRouteEvents _routeEvents;
_routeEvents.CreatingVirtualPath += OnCreatingVirtualPath;

// After
private readonly IContentUrlGeneratorEvents _generatorEvents;
_generatorEvents.GeneratingUrl += OnGeneratingUrl;
```

When you need the full event member mapping (`UrlResolverContext`, `UrlGeneratorContext` property renames) or other routing context changes, read [`references/sites-and-routing.md`](references/sites-and-routing.md).

### Step 17 — Replace `PlugInAttribute` / scheduled jobs

```csharp
// Before
[ScheduledPlugIn(DisplayName = "My Job")]
public class MyJob : JobBase { }

// After
[ScheduledJob(DisplayName = "My Job")]
public class MyJob : ScheduledJobBase { }
```

Every job must now inherit `ScheduledJobBase` — jobs registered via custom methods are no longer supported. The wider `EPiServer.PlugIn` system is gone entirely, along with its stored procedures and tables. Read [`references/scheduling-plugins-and-events.md`](references/scheduling-plugins-and-events.md) when you hit plugin descriptor, event system, or caching APIs that no longer resolve.

---

**Gate:** run `dotnet build`. It must complete with **zero errors** before first startup. Remaining `[Obsolete]` warnings are non-blocking and are handled in Step 23.

If an error isn't covered by the steps above, look it up in [`references/api-replacement-map.md`](references/api-replacement-map.md) first, then the topic reference for that area.

### Step 18 — Run the database migration

The migration runs automatically on first startup and is **irreversible**. Confirm the backup from Step 0 exists before starting the app.

CMS 13 requires SQL Server database compatibility level 140 or higher. For older on-premises databases, opt into automatic upgrade:

```csharp
services.Configure<DataAccessOptions>(options =>
{
    options.UpdateDatabaseCompatibilityLevel = true;
});
```

If the schema migration fails with SQL `Error 1913` (conflicting indexes), drop the indexes named in the error and restart the application so the migration can continue. If it fails partway for any other reason, do NOT re-run it against the partially migrated database — restore the backup, fix the root cause, and retry from a clean state.

### Step 19 — Configure the application model

CMS 13 replaces sites with applications. The migration converts each existing site into an **In process** application. After first startup, go to **Settings > Applications** in the admin UI and verify the start page and hostname of each migrated application.

The `*` wildcard host is replaced by `Application.IsDefault`, so a default host may need to be set manually.

Switching to the **Headless** application type (content rendered by a separate Next.js/React/Vue app, delivered via Graph, with preview token support) means deleting the migrated In process application, creating a Headless one, setting the start page as its entry point, and adding the hostname as default host.

### Step 20 — Update UI and admin URL references

The CMS UI base path changed from `/EPiServer/` to `/Optimizely/`, and the admin entry point now depends on authentication:

| Hosting | Admin path |
|---|---|
| DXP-hosted with Opti ID | `/ui/CMS` |
| Self-hosted without Opti ID | `/Optimizely/CMS` |

Update bookmarks, health checks, scripts, webhooks, and hard-coded URLs. See [`references/sites-and-routing.md`](references/sites-and-routing.md) for the full per-module path mapping.

---

**Gate:** the application starts, and the admin UI loads at the path above.

### Step 21 — Verify Newtonsoft.Json

If your project (or a removed package like `EPiServer.Find.Cms`) used Newtonsoft.Json transitively, add an explicit reference:

```xml
<PackageReference Include="Newtonsoft.Json" Version="13.0.3" />
```

CMS 13 itself uses `System.Text.Json` throughout. Where you own the serialization code, prefer migrating rather than re-adding the dependency. Read [`references/framework-and-platform.md`](references/framework-and-platform.md) for the removed Newtonsoft formatters and converters.

### Step 22 — Review security and access control changes

- `IApprovalEngine` now enforces approval definitions on publish — programmatic saves may need `SaveAction.SkipApprovalValidation` with Administer rights
- `PermissionRepository` sync methods removed — use async equivalents
- `IContentSecurityRepository` events moved to `IContentSecurityEvents`
- Preview tokens are no longer issued per content item — `ContentReference` arguments removed, `TryGetPreviewToken` now takes an `IPrincipal`

When implementing programmatic publish flows, customizing `AccessControlEntry`, or using preview tokens, read [`references/security-and-access-control.md`](references/security-and-access-control.md).

### Step 23 — Clear obsolete warnings and track CMS 14 deprecations

Build and work through the `[Obsolete]` warnings; most have direct replacements in [`references/api-replacement-map.md`](references/api-replacement-map.md).

Two deprecations have no replacement yet and are slated for removal in CMS 14 — suppress and track them rather than fixing them now: `PropertyDefinitionTypePlugInAttribute` (later `PropertyDefinitionTypeAttribute`) and `IPageRouteHelper` (later `IContentRouteHelper`).

Also worth handling here: `Html.CreatePlatformNavigationMenu()` is now the `<platform-navigation />` tag helper (with `<platform-navigation-wrapper>` for height), and `InitializationEngine.Assemblies` is now `AppDomain.CurrentDomain.GetAssemblies()` filtered for dynamic assemblies. Read [`references/ui-editors-and-shell.md`](references/ui-editors-and-shell.md) for editor descriptor, shell module, TinyMce, and DAM changes.

### Step 24 — Test and stabilize

1. Start the application and check console output for startup exceptions.
2. Confirm the admin UI loads.
3. Create, edit, preview, and publish content end to end — this exercises the new validation and `ScriptParserOptions` behavior.
4. Verify pages render, including content areas, blocks, and media.
5. Delete orphaned scheduled jobs left by removed packages under **Settings > Scheduled Jobs** (non-blocking warnings otherwise).
6. If localization broke, check that `/lang` XML files were converted to embedded resources — read [`references/localization-and-importexport.md`](references/localization-and-importexport.md).

---

## Rollback and recovery

The rollback path depends on whether first startup has happened, because that is when the database migration runs.

- **Before first startup** (code and packages only): revert source control, `dotnet restore`, build, and run against the original database.
- **After first startup**: the database is already migrated and CMS 12 cannot run against it. Stop the app, restore the backup, revert source control, restore, build, and verify against the restored database.
- **Partial migration**: never re-run the migration against a partially migrated database. Restore the backup, fix the root cause, retry from clean.

When the build fails and no step above addresses it, look the symbol up in [`references/api-replacement-map.md`](references/api-replacement-map.md) — it holds the complete CMS 12 → 13 type, method, event, and namespace mapping plus a common compile-error lookup table.
