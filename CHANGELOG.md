# Changelog

All notable changes to Q-Capture are documented in this file.
The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [Semantic Versioning](https://semver.org/).

## [1.3.2] — 2026-12-25

### Added
- Mouse-wheel editor zoom from 10% to 800%, anchored around the pointer.
- Auto Detect OCR using bundled English, Vietnamese and Korean models, with manual override.
- Visible Open action label in Q-Editor.

## [1.3.3] — 2026-12-26

### Added
- Sharp vector branding, direct Open Image and drag-and-drop workflows.
- Dynamic localized hotkey tooltips and compact editor image information controls.
- Native-resolution capture with mouse-wheel zoom, Fit and explicit 100% controls.
- Editor-first capture workflow with explicit save.

### Security
- Existing offline OCR, solid redaction, native DLL loading controls and privacy guarantees preserved.

## [1.3.3-hf.1] — 2026-12-26

### Fixed
- Removed the duplicate Q-Editor title bar, duplicate controls and decorative header text.
- Refined Smart Quick Capture and Q-Editor toolbar spacing while preserving native window
  management and all capture, OCR, editing, redaction, export and security behavior.

## [1.3.4] — 2026-12-26

### Changed
- Consolidated the verified v1.3.3 HF1 UI refinement into the stable 1.3.4 release.
- Updated application and MSIX metadata to 1.3.4.0 without adding new functionality.

## [Unreleased] — 2026-12-16

### Security
- Hardened native DLL resolution, single-instance IPC, image preflight, privacy-safe logging and
  metadata-free atomic exports without changing the 1.3.0 feature set.
- Enforced locked deterministic Release restore and added validated x64 packaging, SPDX SBOM,
  release manifest, private provenance and optional verified Authenticode signing.
- Expanded release security regressions and documented remaining licensing, signing and external
  environment gates for official global distribution.

## [1.3.0] — 2026-12-15

### Added
- Fully offline Tesseract 5.2 OCR with pinned `tessdata_fast` English, Vietnamese and Korean
  models, including combined-language recognition from a selected screen region or Q-Editor image.
- Compact OCR results window with source preview, language selection, editable output, progress,
  cancellation, retry, Clipboard copy and UTF-8 text export.
- Extract Text commands on the floating toolbar, tray menu and Q-Editor; editor recognition uses
  the flattened visible image so solid redactions remain concealed.
- Localized Guide commands in the main, tray and editor menus. The fixed HTTPS documentation URL
  opens in the default browser only after a user click.
- Third-party notices, full applicable license texts, pinned model hashes and per-file release
  checksums for the OCR-enabled portable package.

### Changed
- Rectangular region capture now completes on left-button release. Escape still cancels; tiny or
  invalid drags are ignored, and the capture coordinator prevents duplicate completion.
- OCR runs asynchronously, serializes native engine work, limits oversized images, validates every
  model/native asset before use and loads the native engine from the application-owned x64 folder.
- Product/file/assembly version advanced to 1.3.0; automated coverage expanded to 36 tests.

### Security
- OCR processing is in memory and offline, never auto-saves recognized text, and adds no telemetry,
  runtime download or automatic network request. Bundled native binaries and model files are
  integrity-pinned with SHA-256.

## [1.2.0] — 2026-12-09

### Added
- Korean localization alongside English and Vietnamese, with live switching and automated
  resource-key parity validation.
- Global Image Customization settings for optional watermark, capture date/time and border
  decorations, organized as three Settings tabs with independent enable/reset controls, persistent
  defaults, live preview, imported-image policy and editable Q-Editor annotations.
- `Ctrl+O` and an Open command in Q-Editor for supported local image formats.

### Changed
- Refined Image Customization with compact per-tab previews, installed-font and date-format
  dropdowns, numeric steppers, percentage opacity sliders and visual 3×3 position selectors.
- Replaced customization HEX fields with the shared visual color picker, adding preset/recent
  swatches, hue and saturation/brightness controls, optional transparency and advanced HEX/RGB.
- Tray left-click now restores and activates the floating toolbar; the right-click menu exposes
  every capture mode plus Open Image, Settings, About and Exit through existing commands.
- Settings is a single owned modal window. Save commits changes; Cancel, Escape and close discard
  the preview and restore owner focus.
- Open, paste, drag/drop and replacement workflows now protect unsaved editor changes.
- Removed the legacy Watermark, Date & Time and Border configuration buttons from Q-Editor;
  automatically applied decorations remain selectable, movable and removable.
- Product branding and metadata now use “Smart Quick Capture”, dynamic version information,
  author and product website details.
- Product/file/assembly version advanced to 1.2.0; automated suite expanded to 30 tests, including
  compiled Settings UI, restart persistence and duplicate-free automatic customization checks.

### Security
- Customizations are rendered locally through the existing flattened export path without network
  access or new dependencies. Solid redactions remain opaque and cover underlying image pixels.

## [1.1.0] — 2026-12-08

### Added
- Freehand and circle/ellipse capture with frozen-desktop previews, anti-aliased alpha masks,
  Shift-constrained circles, automatic editor opening, tray/toolbar entries and configurable
  `Ctrl+Shift+6` / `Ctrl+Shift+7` global hotkeys.
- Editable text/image watermarks with opacity, rotation and position presets; editable date/time
  annotations using the original capture timestamp or current local time.
- Image border decoration with solid/dashed strokes, rounded corners, padding/background,
  drop shadow, removal and Undo/Redo.
- Reusable advanced color dialog with standard/extended colors, HEX/RGB entry, opacity,
  recent colors and session favorites.

### Changed
- Q-Editor now supports minimize/maximize/restore, title-bar double-click, resizing and persisted
  monitor-safe window placement.
- About metadata is read dynamically and identifies HVH Digi, freeware licensing and offline privacy.
- PNG export preserves masked transparency; JPEG export flattens alpha against configurable
  `JpegBackgroundColor` (white by default).
- Product/file/assembly version advanced to 1.1.0; automated suite expanded to 25 tests.

### Security
- All new processing remains local and dependency-free. Watermarks, borders and timestamps use the
  existing flattened export pipeline; solid redaction remains opaque and destructive in output.

## [1.0.0] — 2026-12-08

First portable production release for internal deployment (Windows 10/11 x64).

### Application
- Capture modes: region (frozen-desktop overlay, crosshair, live dimensions, resize
  handles), window picker, active window, full screen (monitor under the pointer) and all
  monitors.
- Optional mouse-cursor compositing; automatic save (PNG / JPEG / BMP) and clipboard copy.
- Q-Editor: select/move/delete, pen, highlighter, line, rectangle, ellipse, arrow, text,
  numbered step markers, blur, pixelate, solid redaction, crop and resize; undo/redo
  (25 steps, 256 MB budget), zoom and fit.
- Customizable global hotkeys (defaults `Ctrl+Shift+1` … `Ctrl+Shift+5`).
- System tray integration, single-instance activation, remembered toolbar position and an
  always-on-top pin.
- Light / Dark / Follow-Windows themes, English and Vietnamese UI, JSON settings.
- Open existing images (button, drag-and-drop, toolbar/tray menus) and clipboard paste.

### Packaging
- Self-contained, single-file `QCapture.exe` for win-x64; no .NET runtime installation and
  no administrator rights are required to run it.
- Portable ZIP containing the executable, README and CHANGELOG, plus SHA256 checksums
  (`SHA256SUMS.txt` and `<zip>.sha256`).
- Reusable `build.ps1` (build/test/run) and `release.ps1` (test → publish → package →
  checksum) scripts.
- Dependency-free automated test runner (`tests/QCapture.Tests`, 23 tests).

### Security
- Fully offline: no network APIs, no telemetry, no external API calls and no background
  network services; the only IPC is a local named pipe used for single-instance activation.
- `asInvoker` manifest; only per-user `HKCU` state is written.
- Export file names are sanitized (no path traversal via settings), image decoding is
  bounded by file size and pixel count, and redactions are pixel-aligned and flattened into
  the exported bitmap.
- Logs never contain pixel data, clipboard content or full file paths.

### Changed
- Product version reset to 1.0.0 for the first portable release.
- Removed unused icon geometries, design tokens and dead code.
- `build.ps1 -Publish` now delegates to `release.ps1`.
- Corrected the Windows 10 target framework so .NET 10 builds and publishes successfully.
- Blur and pixelate creation now runs off the UI thread with visible progress feedback.
- Window capture fails clearly when Windows cannot provide reliable target pixels instead
  of silently exporting occluding desktop content; shell surfaces are excluded from picking.
- Hotkey settings reject invalid or duplicate enabled shortcuts before saving.
- Replaced suppressible legacy balloon feedback with non-activating in-app notifications.
- Restricted single-instance IPC to the current user and added accessible names for
  icon-only controls.
- Added corrupt-settings backup, 14-day log retention, export extension validation, and
  keyboard improvements for Settings and text annotations.

### Known limitations
- Release binaries are unsigned; Windows SmartScreen may warn until signed.
- Blur and pixelate are visual obfuscation; only solid redaction is destructive.
- Existing effects are recomputed synchronously after moving, cropping, or resizing them;
  unusually large documents may briefly pause during that recomputation.
- WebP/HEIC loading depends on the codecs installed with Windows.
- The portable package targets win-x64 only.
