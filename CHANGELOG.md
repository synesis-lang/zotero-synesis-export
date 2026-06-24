# Changelog

All notable changes to this project will be documented in this file.

The format is based on Keep a Changelog and this project aims to follow Semantic Versioning.

## [0.2.0]
### Added
- Zotero 9 compatibility: `strict_min_version` set to `7.0`, `strict_max_version` set to `9.*`; `update_url` preserved in manifest for correct installation validation.
- Native Zotero preferences pane restored from v0.1.5 (`content/preferences.xhtml`) via `Zotero.PreferencePanes.register`.

### Fixed
- Plugin rejected by Zotero 9 on install ("cannot be installed / may be incompatible") caused by three compounding issues:
  1. `strict_max_version: "9.0.*"` only covers `9.0.x` — corrected to `9.*` to cover the full Zotero 9 series.
  2. `update_url` was missing from `manifest.json` — Zotero requires it for installation validation even when installing manually.
  3. `Zotero.MenuManager.registerMenu` + `Zotero.l10n.registerLocalizationFiles` API introduced in the attempted v0.2.0 is not stable across Zotero 8/9 versions — reverted to XUL injection (`addToAllWindows` / window listener) which works reliably on Zotero 7, 8 and 9.

### Removed
- `Zotero.MenuManager` menu registration strategy (unstable across Zotero versions).
- Fluent localization file (`_locales/en-US/synesis-export.ftl`) — not needed without MenuManager.

## [0.1.5]
### Added
- Native Zotero preferences pane for configuring Quotation, Memo, and Code field names.

### Changed
- Replaced custom preference prompts/dialogs with configuration inside Zotero Preferences.

## [0.1.4]
### Added
- Export options for a single item and a selected collection (context menu and Tools menu).
- Separate prompts for Quotation, Memo, and Code field names.

### Changed
- Field formatting now uses `FIELD:` (no space before the colon).
- File picker handling to prefer absolute paths and work across Zotero 7/8.

### Fixed
- Startup compatibility for Zotero 8 (ES module import and window listener fallback).
- Windows XPI build now preserves forward slashes in ZIP entries.

## [0.1.0]
### Added
- Initial release: export PDF highlights, comments, and tags to Synesis format.
- Tools menu entries for export and preferences.
