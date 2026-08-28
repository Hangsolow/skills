# UI, Editors, and Shell Breaking Changes (CMS 12 → CMS 13)

Load this file when a custom editor descriptor, shell module, menu provider, search provider, TinyMce customization, HtmlHelper, or admin-UI extension fails to compile or stops appearing after the upgrade.

## Platform navigation

HtmlHelper-based platform navigation became a TagHelper.

```cshtml
@* Before *@
@Html.CreatePlatformNavigationMenu()

@* After *@
<platform-navigation />
<platform-navigation-wrapper>CONTENT</platform-navigation-wrapper>
```

The wrapper is required — it adjusts page content height.

`MenuHelper` lost `LocalMenu`, `ShellMenu`, `EnsureValidMenuPath`, `CalculatePathDepth`, `CreatePlatformNavigationMenu`, `ApplyPlatformNavigation`, and `CreateLocalMenu`. Use `PlatformNavigationTagHelper`. The `GlobalHeaderOptions` field is gone — configure through the service container.

---

## Editor descriptors

Most built-in editor descriptors changed constructor shape in the same way:

- Overloaded constructors removed.
- `IEnumerable<IContentRepositoryDescriptor>` → `IContentRepositoryDescriptorRegistry`.
- New parameters `IApplicationResolver` and `ServiceAccessor<SystemDefinition>`.

Affected: `ContentReferenceEditorDescriptor`, `ContentReferenceListEditorDescriptor`, `UrlEditorDescriptor`, `ImageUrlEditorDescriptor`, `MediaUrlEditorDescriptor`, `VideoUrlEditorDescriptor`, `LinkCollectionEditorDescriptor`, `LinkItemEditorDescriptor`, `PageReferenceListEditorDescriptor`, `ContentAreaEditorDescriptor`, `ItemCollectionEditorDescriptor`.

Subclasses of these must update their `base(...)` calls. This is also why `Geta.Optimizely.Categories` breaks on CMS 13.

### Selection factories

- `PageTypeSelectionFactory` — new `LocalizationService` parameter.
- `PropertySelectionFactory` — new `IContentTypeRepository` and `LocalizationService` parameters.

### `ClientEditorAttribute.EditorConfiguration`

Now parsed with `System.Text.Json`, so JSON property names must be double-quoted strings per RFC 8259. Single-quoted or unquoted keys — common in C# string literals — deserialize to nothing, silently producing an empty editor configuration.

```csharp
// Broken in CMS 13 — parses to nothing
[ClientEditor(EditorConfiguration = "{ selectionFactoryType: 'MyFactory' }")]

// Correct
[ClientEditor(EditorConfiguration = """{ "selectionFactoryType": "MyFactory" }""")]
```

### Removed editor types

- `TextareaEditorDescriptor` — removed.
- `ExtendedMetadata.DefaultValue` — removed.
- `PropertyValueListEditorDescriptor<T>` and all concrete implementations (`PropertyDateTimeListEditorDescriptor`, `PropertyDoubleListEditorDescriptor`, `PropertyIntListEditorDescriptor`, `PropertyStringListEditorDescriptor`) — removed; logic moved to `PropertyCollectionMetadataExtender`.
- `ImageReferenceEditorDescriptor` — parameterless constructor removed; use the one taking `FileExtensionsResolver`.
- `PageInfoHelper` — removed.
- `UiWrapperType.Inline` — removed; use `ContentEditable`.

---

## Shell modules

- `ShellInitialization` — no longer `IConfigurableModule`; register with `AddCmsShell()`.
- `Shell.UI.InitializationModule` — no longer `IConfigurableModule`; register with `AddCmsShellUI()`. `Preload` removed.
- `ShellModule` — only the default constructor remains. `Name`, `RouteBasePath`, `ResourceBasePath`, and other dependencies are set by property injection from `IModuleFinder`, so subclasses **cannot use them in their constructor**. Inject service dependencies instead. `ResolveClientPath` removed.
- `ShellModuleItem.Dependencies` and `AssemblyItem.Dependencies` — fields became `IList<AssemblyItem>` properties.
- `ModuleRouteConstants.RouteController` — static field became a `const`.

---

## Menu and navigation

- `MenuAssembler` — now internal. Register custom menu items via `IMenuProvider` or `IAsyncMenuProvider`.
- `MenuBuilder` — removed (WebForms leftover).
- `MenuItem.Render` — removed; the menu is a React component now.
- `ShellMenuProvider`, `SettingsMenuProvider`, `FallbackModuleController` — removed.

---

## Search providers

- `ContentSearchProviderBase<TContentData, TContentType>` — `templateResolver` parameter removed; `ContentTypeRepository`, `LanguageResolver`, and `EditPath` fields became properties; `ISiteDefinitionResolver` constructor argument became `IApplicationResolver`.
- `SearchProvidersManager` — now internal, and takes `ISearchProviderSource` instead of `ISearchProvider`. Use `ISearchProvidersManager`.
- `SearchResultStore` — now internal.

---

## TinyMce

- `AddSettingsTransform` throws when `name` is null or empty. A new overload takes only a delegate and generates the name.
- `AddTinyMce()`, `DisableEditorValidation()`, and `AddTinyMceSpellChecker()` moved to the `EPiServer.DependencyInjection` namespace.

---

## REST and context services

- `ContextStore.Get` → `GetAsync`, returning `Task<RestResultBase>`.
- `IUriContextResolver.TryResolveUri` → `Task<ContextResolutionResult> TryResolveUriAsync(Uri, CancellationToken)`.
- `IUrlContextResolver.TryResolveUrl` → `Task<ContextResolutionResult> TryResolveUrlAsync(Uri, CancellationToken)`.
- `ContentQuery` — constructors without `UserInterfaceOptions`, `ContentTypeResolver`, and `IHasChildrenEvaluator` removed.
- `GetPagedChildrenQuery` — new `IEnumerable<IHasChildrenEvaluator>` argument.
- `PatchContentDataModel` — `ForceCurrent` and `PublishChanges` removed; use `Action`.
- `AcceptAntiforgeryTokenFromQueryAttribute` — removed. Rewrite decorated controllers to accept the token via header.
- `ValidateAntiForgeryReleaseToken` — removed; use `Microsoft.AspNetCore.Mvc.ValidateAntiForgeryTokenAttribute`.
- `UIOptions.InlineBlocksInContentAreaEnabled` now defaults to `true`.

Controllers inheriting `BaseController` or `RestControllerBase` inside `Internal` namespaces changed from `public` to `internal`, as did `ContentDataStoreModel` and related models. Code referencing them directly must move to supported public APIs.

---

## HtmlHelpers and templating

- `PageHtmlHelperExtensions` — three `PageLink` overloads taking `IContentRepository` removed; use `Html.ContentLink`.
- `PropertyExtensions.CustomSettingsAttributeWriter` — removed; use `PropertyRenderer.CustomSettingsAttributeWriter`.
- `ContentAreaRenderer` — `ResolveTemplate(IHtmlHelper, ...)` removed (use `ResolveContentTemplate`); `IsInEditMode(IHtmlHelper)` removed (use the parameterless overload).
- `PartialRequest` — removed; use `IContentRenderer`, or `Html.RenderPartial`/`RenderPartialAsync`.
- `PageEditing.PageIsInEditMode` and `DataEPiUseMvc` — removed.
- `TemplateDescriptorAttribute.Default` — removed; templates can no longer be registered as default.
- `RenderSettings.CustomTag` / `ChildrenCustomTag` → `CustomTagName` / `ChildrenCustomTagName`.
- `TemplateResolverExtensions` — all 8 obsolete extensions removed. `ResolveMvcTemplate` → `ResolveTemplate()`, `ResolvePageTemplate` → `ResolveRequestTemplates()`.
- `TemplateTypeCategories` — WebForms values `WebFormsPage`, `ServerControl`, `WebFormsPartial` removed.
- `EditContainer` — `useMvc` constructor parameter removed.
- `BlockController`, `ContentAreaContext`, `ContentContext`, `PartialContentController` — removed.

---

## Admin UI and CMS Shell

- `AdminModule` — new `IContentIndexerProvider` constructor parameter.
- `AddAdmin()`, `AddCmsUI()`, `AddAdminUserRegistration()` moved to `EPiServer.DependencyInjection`.
- `SiteConfigurationRepositoryExtensions`, `SettingsExtensions` — removed.
- `LinkableTypesAssembler` — `IEnumerable<IContentRepositoryDescriptor>` → `IContentRepositoryDescriptorRegistry`.
- `EPiServer.Shell.Telemetry` and `TelemetryOptions` — removed entirely.

---

## DAM integration

- `PropertyAttributeTagHelper` renders DAM assets with ordinary `<img>`, `<video>`, and `<a>` tags when the value holds a DAM asset `ContentReference`. The CMS 12 `<dam-asset>` tag helper and the `DamHtmlHelpers` port are obsolete.
- **Namespace moved**: `EPiServer.Cms.DamIntegration` → `Optimizely.Cms.DamIntegration`. Update `using` statements and package references.

---

## UI culture behavior

`CurrentUiCulture` — when `UICultureLanguageCode=auto` or `UseBrowserLanguagePreferences=true`, CMS 13 now actually reads the browser's language preference instead of defaulting to English, falling back to English only if no valid browser language is found. Sites that relied on the old always-English behavior need their globalization configuration updated.

---

## Removed shared views and JavaScript

- `/CmsUIViews/Views/Shared/_Sleek.cshtml` — merged into `Bootstrapper.cshtml`.
- `epi.resources` JavaScript object — load resources via `"epi/i18n!epi/shell/ui/nls/episerver.shared"` in the `define` dependency list.

---

## Other removed types

`IUIDescriptorInitializer`, `Shell.Composition.IContainer`, `BootstrapperViewModel.GlobalNavigationMenuType`/`UseContainers`, `DojoResourceResult` constructor, `JsonDataResult` constructors/`Serializer`/`WriteDataToResponse`, `JsonExtensions`, `WrappedJsonDataResults` constructor, `UIDescriptor.ContainerTypeIdentifier`/`MainWidgetType`, `GlobalNavigationMenuType`, `ICustomGlobalNavigationMenuBehavior`, `QuickNavigatorHtmlHelperExtensions.RenderEPiServerQuickNavigator`, and the synchronous methods on `UIRoleProvider`, `UISignInManager`, `UIUserManager`, and `UIUserProvider`.

`DojoWidgetAttribute` (visitor group criteria) — removed; Dojo is no longer supported for the Audiences UI. Use `CriterionPropertyEditor`.
