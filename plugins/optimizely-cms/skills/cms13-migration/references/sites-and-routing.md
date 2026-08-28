# Sites, Applications, and Routing Breaking Changes (CMS 12 → CMS 13)

Load this file when `SiteDefinition`, `UriSupport`, routing events, URL generation, or CMS UI paths fail to compile or resolve after the upgrade.

## `SiteDefinition` → `Application` model

`SiteDefinition` is replaced by `Application`. `ISiteDefinitionResolver` is replaced by `IApplicationResolver`. A shim layer supports gradual migration.

```csharp
// Before
private readonly ISiteDefinitionResolver _siteResolver;
var site = _siteResolver.GetByContent(contentRef, false);

// After
private readonly IApplicationResolver _appResolver;
var app = _appResolver.GetByContent(contentRef, false);
```

**Obsoleted types:**
- `EPiServer.Web.SiteDefinition` → `Application`
- `EPiServer.Web.SiteDefinitionEventArgs` → `ApplicationEvent`
- `EPiServer.Web.SiteDefinitionUpdatedEventArgs` → `ApplicationUpdatedEvent`
- `EPiServer.Web.ISiteDefinitionRepository` → `IApplicationRepository`
- `EPiServer.Web.ISiteDefinitionResolver` → `IApplicationResolver`
- `EPiServer.DataAbstraction.ISiteConfigurationRepository` — removed, no replacement

**Wildcard host:** The `*` wildcard host definition is replaced with `Application.IsDefault = true`. Check Admin > Config > Manage Applications after upgrade.

---

## `SiteDefinition.Current.StartPage` — static singleton removed

The static properties have direct `ContentReference` replacements. They no longer need a resolver, and they now return `ContentReference` rather than `PageReference`.

```csharp
// Before
var startPageRef = SiteDefinition.Current.StartPage;

// After
var startPageRef = ContentReference.StartPage;
```

| Before | After |
|---|---|
| `SiteDefinition.Current.StartPage` | `ContentReference.StartPage` |
| `SiteDefinition.Current.RootPage` | `ContentReference.RootPage` |
| `SiteDefinition.Current.WasteBasket` | `ContentReference.WasteBasket` |

The setter on `ContentReference.StartPage` is obsoleted.

**Advanced scenarios only.** When you need the entry point of a specific resolved application rather than the current request's start page, go through the resolver:

```csharp
private readonly IApplicationResolver _appResolver;
var entryPoint = (_appResolver.GetByContext() as IRoutableApplication)?.EntryPoint;
```

The published API replacement map still lists this resolver form as the replacement for `StartPage`. That is superseded CMS 13 preview guidance — prefer `ContentReference.StartPage`.

---

## `ContentSearchProviderBase` constructor change

```csharp
// Before
public MySearchProvider(ISiteDefinitionResolver siteDefinitionResolver, ...)

// After
public MySearchProvider(IApplicationResolver applicationResolver, ...)
```

---

## `UriSupport` → dedicated replacements

`EPiServer.UriSupport` is obsolete. Resolve `IUriSupport` from DI, or use the static replacement classes:

| Removed member | Replacement |
|---|---|
| `UriSupport.UIUrl` | `EPiServer.Web.UIPathResolver` (inject) |
| `UriSupport.UtilUrl` | `EPiServer.Web.UIPathResolver` |
| `UriSupport.InternalUIUrl` | `EPiServer.Web.UIOption` |
| `UriSupport.InternalUtilUrl` | `EPiServer.Web.UIOption` |
| `UriSupport.IsStringWellFormedUri`, `Combine`, `BuildQueryString`, `AddQueryString`, etc. | `EPiServer.Web.UriUtil` |
| `UriSupport.EscapeUriSegments` | `EPiServer.UrlEncode` |
| `UriSupport.SiteUrl` | `EPiServer.Web.SiteDefinition.SiteUrl` |

`UIPathResolver.Instance` is obsoleted — inject `UIPathResolver` instead:

```csharp
// Before
var uiUrl = EPiServer.UriSupport.UIUrl;

// After
private readonly UIPathResolver _uiPathResolver;
var uiUrl = _uiPathResolver.UIUrl;
```

`HttpRequestSupport.IsSystemDirectory` removed → use `UIPathResolver.IsSystemPath`.

---

## UI URL path change: `/EPiServer/` → `/Optimizely/`

The default UI segment changed. The admin entry point additionally depends on the authentication setup:

| Hosting | Admin path |
|---|---|
| DXP-hosted with Opti ID | `/ui/CMS` |
| Self-hosted without Opti ID | `/Optimizely/CMS` |

Module paths dropped the EPiServer branding. Update any bookmarks, integrations, health checks, or hard-coded references:

| CMS 12 path | CMS 13 path |
|---|---|
| `/EPiServer/EPiServer.Cms.UI.Admin/` | `/Optimizely/Settings/` |
| `/EPiServer/EPiServer.Cms.UI.Settings/` | `/Optimizely/Profile/` |
| `/EPiServer/EPiServer.Cms.UI.VisitorGroups/` | `/Optimizely/VisitorGroups/` |
| `/EPiServer/EPiServer.Cms.UI.ContentManager/` | `/Optimizely/ContentManager/` |
| `/EPiServer/EPiServer.Cms.Forms.UI/` | `/Optimizely/Forms/` |
| `/EPiServer/EPiServer.Cms.UI.Webhooks/` | `/Optimizely/Webhooks/` |
| `/EPiServer/EPiServer.Cms.UI.Credentials/` | `/Optimizely/Credentials/` |
| `/EPiServer/Optimizely.Graph.Cms/` | `/Optimizely/GraphQL/` |
| `/EPiServer/Optimizely.Cms.OpalChat/` | `/Optimizely/OpalChat/` |
| `/EPiServer/EPiServer.Cms.TinyMce/` | `/Optimizely/TinyMce/` |
| `/EPiServer/EPiServer.Cms.UI.Extensibility/` | `/Optimizely/Extensibility/` |
| `/EPiServer/EPiServer.Cms.DamIntegration.UI/` | `/Optimizely/DamIntegration/` |

---

## Routing events: `IContentRouteEvents` removed

```csharp
// Before
private readonly IContentRouteEvents _routeEvents;
_routeEvents.CreatingVirtualPath += ...;
_routeEvents.RoutingContent += ...;

// After
private readonly IContentUrlGeneratorEvents _generatorEvents;
private readonly IContentUrlResolverEvents _resolverEvents;
_generatorEvents.GeneratingUrl += ...;
_resolverEvents.ResolvingUrl += ...;
```

| CMS 12 event | CMS 13 event |
|---|---|
| `IContentRouteEvents.CreatingVirtualPath` | `IContentUrlGeneratorEvents.GeneratingUrl` |
| `IContentRouteEvents.CreatedVirtualPath` | `IContentUrlGeneratorEvents.GeneratedUrl` |
| `IContentRouteEvents.RoutingContent` | `IContentUrlResolverEvents.ResolvingUrl` |
| `IContentRouteEvents.RoutedContent` | `IContentUrlResolverEvents.ResolvedUrl` |

---

## `UrlResolverContext` / `UrlGeneratorContext` changes

- `UrlResolverContext.HostDefinition` → `ApplicationHost`
- `UrlResolverContext.RemainingPath` → `RemainingSegments`
- `UrlResolverContextExtensions.GetNextRemainingSegment` → `GetNextSegment`
- `UrlGeneratorContext.Host` → `ApplicationHost`
- `UrlGeneratorContext.CurrentHost` → `CurrentApplicationHost`

---

## `RoutingOptions` changes

- `UsePrimaryHostForOutgoingUrls` obsoleted — system always prefers primary hosts
- `UseEditHostForOutgoingMediaUrls` obsoleted — configure with application host type `Media` instead
- `RoutingOptions.ConfigureForExternalTemplates` removed → use `TemplateOptions.ConfigureForExternalTemplates`

---

## `EditUrlResolver` overload changes

Methods accepting `SiteDefinition` obsoleted in favor of overloads accepting `Application`.

---

## `SimpleAddressResolveContext` changes

- `SiteId` property → `ApplicationName`

---

## Language fallback behavior change

When a page has two language versions and one uses the other as fallback: if the primary language version expires, CMS 13 shows the fallback language instead of a 404.

---

## `IUpdateCurrentLanguage` changes

Methods `UpdateLanguage` and `UpdateReplacementLanguage` removed → use `SetRoutedContent`.

---

## `Html.CreatePlatformNavigationMenu()` removed

```cshtml
{{!-- Before --}}
@Html.CreatePlatformNavigationMenu()

{{!-- After --}}
<platform-navigation />
```

To adjust page content height alongside the navigation bar, wrap page content in the companion tag helper:

```cshtml
<platform-navigation-wrapper>CONTENT</platform-navigation-wrapper>
```

---

## Miscellaneous routing changes

- `EPiServer.Web.PermanentLinkUtility.TryParseGuid` removed → use `System.Guid.TryParse`
- `EPiServer.Web.Routing.AncestorReferencesLoader` constructor parameter `contentEvents` removed
- `EPiServer.Web.Routing.RoutingConstants.NodeKey` removed
- `RouteArguments.MatchWildcardHost` obsoleted → use `MatchHost` instead
- `ControllerActionEndpointSelectorPolicy` behavioral change: when no action name constraint exists in the route, the "Index" method is now selected first (if available) instead of the first valid endpoint by method sorting
```
