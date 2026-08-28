# Localization and Import/Export Breaking Changes (CMS 12 → CMS 13)

Load this file when localization strings stop resolving, a custom `LocalizationProvider` no longer compiles, or import/export and transfer APIs fail after the upgrade.

## `/lang` folder provider removed

CMS no longer registers a localization provider for the `/lang` folder automatically. XML language files there are silently ignored — no error, just missing strings.

Move them to embedded resources in the assembly instead.

---

## `LocalizationService`

The key-handling APIs switched from `string[]` to `ReadOnlyMemory<char>[]` to cut allocations. Custom providers and services must follow.

- Abstract `LoadString` and `GetAllStringsByCulture` now take `ReadOnlyMemory<char>[]`.
- `NormalizeKey` returns `ReadOnlyMemory<char>[]` and replaces `NormalizeKeyAsMemory`.
- The two protected virtual `TryGetStringByCulture` overloads taking `string[]` were removed.
- `MissingMessageFormat` field removed — use the `GetMissingMessage` method.
- The invariant culture is now checked when it is configured as `FallbackCulture`. Set `FallbackBehavior` to skip fallback checking entirely.

## `LocalizationProvider`

Abstract `GetString` and `GetAllStrings` taking `string[]` were replaced by `ReadOnlyMemory<char>[]` equivalents.

## Other localization changes

- `ProviderBasedLocalizationService` — no longer implements `IConfigurableModule` and no longer registers as an `InitializableModule`.
- `ResourceKeyNormalizedEventArgs.NormalizedKey` — type changed from `string[]` to `ReadOnlyMemory<char>[]`.
- `CultureInfoExtensions` — class removed.
- `ResourceKeyHandler.NormalizeKey` (returning `string[]`) removed — use `NormalizeKeyIntoMemory`.

---

## Export

- `ExportEventArgs.ExportContext` removed; only one export type exists now. The constructor taking a `Type` for it was removed.
- `ExportEventArgs.ContextOfExport` enum removed (mirroring is gone).
- `ContentExportingEventArgs` — constructor taking a `Type` removed.

## Import

`IImportStatus` gained `Content`, `Blueprints`, and `DisplayTemplates`. `DynamicPropertyDefinitions` was removed.

## Transfer context

`ITransferContext`:
- New `DisplayTemplates` property.
- `DeleteContent`, `DeleteContentLanguages`, `DeleteChildrenGuids`, and `MoveContent` removed — mirroring is no longer supported.
- `DynamicPropertyDefinitions` removed.

`TypeOfTransfer` — `MirroringImporting` and `MirroringExporting` removed.

`DynamicDataTransferHandler` — no longer implements `IConfigurableModule`.

## Dynamic Properties in export/import

- `IDataExplorer.AddDynamicProperty` — removed.
- `IExportStatus.DynamicPropertyDefinitionsCount` — removed.

---

## LinkAnalyzer

`LinkAnalyzerInitialization` no longer implements `IConfigurableModule`. Register with `AddCmsLinkAnalyzer()`.
