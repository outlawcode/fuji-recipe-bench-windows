# Changelog

All notable changes to **Fuji Recipe Bench (Windows)** are documented in this file.

## [2.6.1] — 2027-01-01

### Fixed
- **Zero-`cmd` Native Win32 In-App Update Handoff:**
  - Eliminated the helper `.cmd` batch script and `tasklist | find /I "<PID>"` pipeline launched with `CREATE_NO_WINDOW | DETACHED_PROCESS`, which could cause `find.exe` to hang indefinitely in Task Manager when hitting **Update & Relaunch**.
  - Replaced update handoff with a native GUI-subsystem helper (`--fuji-apply-update`) using Win32 kernel `OpenProcess(SYNCHRONIZE)` + `WaitForSingleObject` synchronization and direct `ShellExecuteW` launching (`Setup.exe` / `.msi`), cross-drive-safe atomic Portable `.exe` swap + rollback, and guaranteed process teardown fallback.

### Testing
- Expanded Rust unit test suite to **41/41 passing tests** (`0 warnings`), adding tests for native updater helper CLI parsing (including paths with spaces), atomic Portable file swap & `.old` backup creation, and automatic `.old` rollback when replacement fails.

---

## [2.6.0] — 2026-12-31

### Added
- **Persistent, Resizable & Expandable Darkroom Workspace:**
  - Removed outside-backdrop click dismissal and Escape-close on Darkroom so an accidental click outside the panel never closes Darkroom or wipes your loaded shoot folder.
  - Darkroom stays alive in memory when hidden (`Close` / `Ctrl+E`) and remembers your last opened folder on disk for one-click **Reopen "<Folder>"** across app restarts.
  - Added drag-to-resize edges/corner (`1020×660` up to full window, persisted across launches) plus a one-click **Expand / Maximize (`⛶`)** button in the Darkroom toolbar.
- **Contact Sheet Gallery / Grid View (`G`):**
  - Switch between **Loupe + Collapsible Filmstrip** and a responsive multi-column **Grid View** (`S / M / L` thumbnail density, parallel chunked thumbnail loading) — double-click any photo (or press `Enter`) to jump straight into Loupe.
- **Photo Zoom & Pan (`100%–400%`):**
  - Double-click, `Ctrl + Mouse Wheel`, or use the floating `- / 100% / + / Fit` controls to zoom up to `400%` and drag-to-pan across both single-image and **Before / After** split views.
- **Photo Picks (`★`), Persistent Export Checkmarks & Selective Multi-Export:**
  - Flag keeper shots with `★ Pick` (`P` shortcut or thumbnail star) and filter by **★ Picks** and/or **Unexported**.
  - Persistent **`✓ JPG` / `✓ TIF` / `✓ JPG·TIF`** badges stored in `Documents\FujiRecipeBench\Darkroom\photo_history.json` across sessions (with recipe & timestamp tooltips).
  - Multi-select specific shots (`Ctrl`-click, `Shift`-click range, or thumbnail checkboxes / `X` shortcut) for **`Export Selected (N)…`**, **`Apply Current Look to N Selected`**, or **`Export ★ Picks…`**.
- **Favorite Recipes (`♥ Favorites`):**
  - Pin favorite recipes with `♥` across the Recipe Library, Collections picker, and Darkroom's new **`♥ Favs`** Quick Apply tab (persisted in `Documents\FujiRecipeBench\favorite_recipes.json`).

### Testing
- Expanded Rust unit test suite to **38/38 passing tests** (`0 warnings`), adding tests for cross-session `DarkroomHistoryStore` Picks & combined `JPG`/`TIFF16` export badges, Pick-preserving LRU eviction, and `FavoriteRecipesStore`.

---

## [2.5.0] — 2026-12-26

### Added
- **Perceptual OKLab Reference Look Engine (`ReferenceLookProfile`):**
  - Extracts a compact cross-platform profile from any photograph (`160×160` sRGB → OKLab): 17 lightness quantiles (`lQuantiles`, trimming 1% endpoints), `meanL`/`stdL`, global `(a, b)`, 3 percentile-weighted luminance zone chromaticity stats (`shadows` `p < 0.48`, `midtones`, `highlights` `p > 0.52`), `meanSaturation`, and `recommendedEV` (`[-2.0, +2.0]`, rounded to 1/3 stops).
  - Builds a 33×33×33 3D LUT transferring monotonic smoothed luminance (`matchTone`) and damped per-zone OKLab `(a, b)` chromaticity with constant-lightness soft gamut compression and continuous `strength` (`0..1`) blending.
- **Upgraded Photo → Recipe Analyzer:**
  - Calibrates `DR`, `Highlight`, `Shadow`, full-range `WB / Kelvin / R / B (-9..+9)`, `Color`, and `recommendedEV` directly from OKLab perceptual statistics.
  - Added an editable **Camera EV** control (`-2.0` to `+2.0` in 1/3-stop steps), inline **Kelvin** control when `White Balance = Kelvin`, and a **`REF LOOK SAVED FOR DARKROOM`** badge.
  - User-saved `CuratedRecipe` entries in **My Library** now store optional `recommendedEV` + `referenceLook` (displayed with a gold `REF LOOK` chip and thumbnail in Recipe Library).
- **Darkroom `MATCH REFERENCE LOOK` Panel:**
  - Added **`Pick Ref…`** / **`Clear`**, reference thumbnail preview with `Rec EV` indicator, **`Ref Look (Exact)`** vs **`Fuji Recipe Only`** mode switcher, **`Match Strength (0–100%)`** slider, and **`Match Darkness / Exposure & Contrast`** checkbox (`matchTone`).
  - Automatically loads and activates **`Ref Look (Exact)`** when applying any saved recipe that carries a `referenceLook` profile.
  - Consistently applies the OKLab Reference Look 3D LUT across live preview, EXIF-preserving JPEG export, lossless 16-bit RGB TIFF export, and Batch Export.

### Changed
- Updated Quick Manual (`Help`) sections `06` & `07`, About modal (`VERSION 2.5.0`), and Fujifilm NSIS installer artwork (`v2.5.0`).

### Testing
- Expanded Rust unit test suite to **35/35 passing tests** (`0 warnings`), adding tests for OKLab roundtrip & soft gamut compression, 17-quantile / 3-zone / 1/3-stop EV profile extraction, monotonic 33×33×33 3D LUT tone & chromaticity transfer, OKLab visual recipe calibration, and Darkroom Reference Look pipeline + `CuratedRecipe` JSON serialization (`recommendedEV` & `referenceLook`).

---

## [2.4.3] — 2026-12-26

### Fixed
- **Recipe Library Import & Dynamic Range Preservation:**
  - Manually applying any recipe from the **Recipe Library** now always invokes `materialize_library_recipe` (`clean_sharp_no_lag = false`), preserving 100% of the recipe's original settings (`DR400`/`DR200`/`Auto`, Grain, Clarity, Sharpness, High ISO NR) and only clamping settings unsupported by the selected camera profile.
  - Verified **Clean / No-Lag Random** (`materialize` with `clean_sharp_no_lag = true`) never overrides `dynamic_range` (since `DR200`/`DR400` does not cause shutter lag; only Clarity does).
  - Changed the default value of `clean_sharp_no_lag_filter` from `true` to `false` (and default initial slots to `clean_sharp_no_lag = false`).

### Testing
- Expanded Rust unit test suite to **30/30 passing tests** (`0 warnings`), adding `dr400_is_preserved_in_manual_import_and_no_lag_random_modes` to verify `DR400` preservation in both manual import and no-lag random modes.

---

## [2.4.2] — 2026-12-26

### Added
- **Darkroom Lossless 16-bit RGB TIFF Export (`JPG | TIFF 16b`):**
  - Added an export format toggle (`JPG` vs `TIFF 16b`, defaulting to `JPG`) right in the Darkroom Studio toolbar.
  - Enabled in **Studio LUT** mode; automatically locked to **JPG** in **Camera RAW** USB mode (since Fujifilm bodies output JPEG directly from the X-Processor).
  - Full `f32` 9-stage Studio LUT pipeline outputs directly into 16-bit unsigned RGB (`colortype::RGB16`) encoded as lossless LZW-compressed `.tiff` (with Horizontal predictor) for both single **`Export…`** and **`Batch Export`**.
- **Load Any Backup File (`Ctrl+Shift+O`):**
  - Added **`Load backup file…`** to both the **Custom Banks `•••` menu** (left Custom Dial rail) and the **top deck `•••` menu**, plus global keyboard shortcut **`Ctrl+Shift+O`**.
  - Opens a native Windows `.json` file picker (`GetOpenFileNameW`) defaulting to `Documents\FujiRecipeBench\Backups\`, parses `CameraBackupBundle`, loads all backed-up custom slots into the Workbench, persists state, and displays a confirmation toast notification.

### Changed
- Updated Quick Manual (`Help`) sections `07` (Darkroom Studio) and `09` (Automatic Backups & Safety), About modal (`VERSION 2.4.2`), and Fujifilm NSIS installer artwork (`v2.4.2`).

### Testing
- Expanded Rust unit test suite to **29/29 passing tests** (`0 warnings`), adding roundtrip lossless verification for 16-bit LZW RGB TIFF encoding (`tiff16_lossless_lzw_encodes_and_roundtrips_16bit_rgb`) and `CameraBackupBundle` restore parsing (`parse_backup_bundle_restores_all_slots_and_profile`).

---

## [2.4.0] — 2026-12-23

### Added
- **Darkroom Studio (`Ctrl+E`) — Dual-Engine RAW & JPEG Photo Workbench:**
  - **Folder & Photo Ingestion:** Open an entire photo folder or single/multiple photos (`.RAF`, `.JPG`, `.JPEG`, `.HIF`, `.HEIC`, `.PNG`) via native Windows COM `IFileOpenDialog` or drag-and-drop. Includes smart **`RAW+JPG` pairing**, `.RAF` camera model header parsing (bytes `28..59`), automatic **EXIF Orientation** handling, and a bottom **Filmstrip** (`All / RAW / JPG` filters, `RAW+JPG`/`RAW`/`JPG` badges, edited dot indicator, and `←`/`→` keyboard browsing).
  - **Phase 1 — Studio 3D LUT Engine (Offline):** Works on both `.RAF` RAW and `.JPG`/`.PNG` with no camera connected. Built around a cached 33×33×33 3D LUT + 9-stage Fujifilm color science pipeline: linear Exposure Bias (`-2..+2 EV`), Dynamic Range (`DR100/200/400`) & D-Range Priority highlight compression/shadow lift, **Highlight-Protected White Balance & R/B Shift**, 7-axis hue-selective color sculpting & sensitometric H&D film curves across all **21 Fujifilm Film Simulations**, Color Chrome & Color Chrome FX Blue, 5-point cubic-spline Highlight/Shadow tone curve, vibrance-weighted Color, Clarity, Sharpness, and organic soft-light Film Grain.
  - **Phase 2 — Camera Native RAW Engine (USB-C WPD COM):** When a Fujifilm camera is connected in `USB RAW CONV. / BACKUP RESTORE` mode and a compatible `.RAF` is selected, switches to **Camera RAW** to upload `.RAF` bytes via `0x900C`/`0x900D` (cached by path for fast re-renders), patch the 632-byte `0xD185` profile (`WBShootCond = 2`), trigger `0xD183`, poll & download the authentic Fujifilm X-Processor JPEG (`0x1007`/`0x1008`/`0x1009`), and perform mandatory `DeleteObject` (`0x100B`) buffer cleanup.
  - **Interactive Controls & Export:** Image-locked **Before / After** split slider, Quick Apply from `C1–CN` Workbench slots, Collections (`.fujipack`), or the full 3-column visual **Recipe Library** picker, **Send to C#** / **Save Recipe**, single **Export…** (native Save As dialog preserving EXIF), and **Batch Export** (native folder picker + live progress bar).
- **Built-In In-App Auto-Updater:**
  - Automatically checks for new stable Windows releases ~2 seconds after launch (silent when up-to-date or offline), plus manual **`Updates`** / **`Check for Updates…`** in the bottom telemetry bar and About modal.
  - Primary zero-rate-limit feed at `https://outlawcode.github.io/fuji-recipe-bench/releases.json` (`win` object) with automatic fallback to `https://api.github.com/repos/outlawcode/fuji-recipe-bench-windows/releases/latest` (including `SHA256SUMS.txt` / digest lookup).
  - Strict SemVer comparison (strips `v` prefix, multi-digit numeric ordering, skips drafts & prereleases), HTTPS-only host allowlist (`github.com` & `*.githubusercontent.com`, enforced across redirects), streaming download to `%TEMP%` with real-time progress, and mandatory **SHA-256 checksum verification** before execution (mismatched files are deleted immediately).
  - Automatically detects **Installed** (`Setup.exe` / `.msi`) vs **Portable** (`Portable.exe`) runtime: launches the verified `Setup.exe` installer for installed builds, or atomically swaps and relaunches the new `Portable.exe` (with `.old` backup and cleanup on next launch).
  - Fujifilm-styled gold **`UPDATE vX.Y`** bottom-bar pill (respecting persisted **Skip vX.Y** preference) and full **Software Update** modal (`vCurrent → vLatest`, file size, release notes, download progress bar, `Update & Relaunch`, `Release Page`, `Skip`, `Later`).

### Changed
- Updated Quick Manual (`Help`) with dedicated sections for **Darkroom Studio** (`07`) and **Built-In In-App Auto-Updater** (`08`).
- Updated About modal with **`Check for Updates…`** button and version `2.4`.
- Updated Fujifilm-styled NSIS installer banners (`nsis-sidebar.bmp`, `nsis-header.bmp`) to `v2.4.0`.
- Added startup React `ErrorBoundary`, Vite dependency pre-bundling, and explicit loading/error fallback UI for resilient WebView2 startup.

### Testing
- Expanded Rust unit test suite to **27/27 passing tests** (adding tests for Darkroom 3D LUT & EXIF preservation, `0x900C`/`0xD185` Camera RAW profile encoding, SemVer comparison, HTTPS host allowlist, `SHA256SUMS.txt` parser, and Installed/Portable asset selection).

---

## [2.3.0] — 2026-12-23

### Added
- **Self-Hosted Cloudflare R2 Catalog & 3-Tier Offline Fallback:**
  - Instant `0ms` offline startup from local cache (`%LOCALAPPDATA%\FujiRecipeBench\CatalogCache`) or bundled offline snapshot (`recipes_db.json`, `color_index.json`, `featured_packs.json`).
  - Silent background sync against `manifest.json` (5-second timeout) with strict **SHA-256 verification** before atomic cache replacement, plus manual R2 sync control in the bottom telemetry bar.
  - Resilient `ResilientImage` loader prioritizing R2 `640px` thumbnails (Library grid) and `1400px` full-res images (Viewfinder & Lightbox) with automatic fallback to original author URLs and local disk caching (`%LOCALAPPDATA%\FujiRecipeBench\Photos`).
- **Collections / Shop Mode (`.fujipack`):**
  - Cross-platform `.fujipack` (`schemaVersion: 1`) storage in `%USERPROFILE%\Documents\FujiRecipeBench\Collections\`, 100% interchangeable with the macOS edition.
  - Dedicated **New Collection** modal, Shop/Author metadata, Target Camera Body selector (auto-adapting slot counts 4/6/7 and clamping unsupported Film Simulations), and synced **R2 Featured Packs** templates.
  - **Clone-on-Add** independent slot editing (name, notes, and every Film/WB/Tone/Detail parameter), reorder Up/Down, full visual **Recipe Library** picker modal with photos, and **Camera Compatibility Notice** before loading to Workbench.
  - Native Windows **Save As** file dialog (`GetSaveFileNameW`) for exporting `.fujipack` files and seamless cross-platform `.fujipack` import.
- **Photo-to-Recipe Analyzer (`Ctrl+I`):**
  - Supports **JPEG, JPG, Fujifilm RAF** (reads embedded JPEG preview at RAF byte offset 84), **HIF/HEIC, PNG, WebP, and TIFF** with full loading progress overlay.
  - **Tier 1 — Native Fujifilm MakerNotes EXIF Parser:** Offline decoding of Fujifilm MakerNote tags (`0x1401` FilmMode, `0x1003` Saturation/Mono/Acros, `0x1001` Sharpness, `0x100E` High ISO NR, `0x1041`/`0x1040` Highlight/Shadow, `0x100F` Clarity, `0x1047`/`0x104C` Grain, `0x1048`/`0x104E` Color Chrome & FX Blue, `0x1400`/`0x1402`/`0x1403` DR, `0x1443`/`0x1444` DRP, `0x1002`/`0x1005` WB/Kelvin, `0x100A` WB Shift) with 0–100 weighted parameter scoring (`≥92%` Matched, `70–91%` Close Match, `<70%` Unique).
  - **Tier 2 — Offline 22-Float Visual Color Matcher:** Matches EXIF-stripped web/Instagram photos against 632 indexed recipe color signatures and synthesizes an editable **`VISUAL ESTIMATE (NO FUJIFILM EXIF)`** recipe.
  - 1-click **Apply to Slot C#**, **Save to My Library** (browsable/deletable in Recipe Library), or **Add to Collection**.
- **Safety Confirmations:** Reusable confirmation modal (`ConfirmModal`) on every delete action (deleting a Collection, removing a Pack slot, or deleting a custom recipe from My Library).

### Changed
- Moved **Library**, **Collections**, and **Photo → Recipe** buttons to the top machined deck right next to the camera selector for instant single-click access.
- Expanded Quick Manual (`Help`) with dedicated sections covering R2 Catalog, Collections/Shop Mode, and Photo-to-Recipe Analyzer.
- Updated Fujifilm-styled NSIS installer banners (`nsis-sidebar.bmp`, `nsis-header.bmp`) to `v2.3.0`.

### Fixed
- Fixed dark/unreadable recipe slot text on Windows WebView2 dark theme (`color-scheme: dark`, button color inheritance).
- Added crisp 18×18 subtle grid lines (`-9..+9` with ±3/±6 major ticks) to the WB Shift color matrix.
- Fixed Recipe Library 3-column grid card collapse inside scrollable modal containers and added automatic scroll-to-top when switching category tabs or filters.

### Security
- Replaced `cmd /C start` in `open_external_url` with direct Win32 **`ShellExecuteW`** + strict URL validation (eliminating shell command injection).
- Tightened Content Security Policy (`object-src 'none'; base-uri 'none'; frame-ancestors 'none'; form-action 'none'`).
- Added null-pointer guard and 16 MB read buffer cap in WPD USB transport and path-traversal sanitization on `.fujipack` IDs.

---

## [2.2.0] — 2026-12-23

### Added
- Initial native Windows 10/11 release built with **Rust + Tauri v2** and native **Windows Portable Devices (`WPD`)** COM USB-C PTP transport (zero Zadig/WinUSB drivers).
- 21 Fujifilm camera profiles (`X-T6` through `X-Pro3`, `X-E5`, `GFX`, `Universal (Auto)`) and 21 Film Simulations.
- Direct `C1–CN` bank read/write with `0xD16E` USB mode safety guard, strict firmware write order, 100% readback verification, and automatic atomic JSON + `.DAT` backups.
- 1,034 bundled community recipes (632 with real sample photos), tactile rotary dials, Focus Lever joystick, and Lightbox zoom.
- Custom Fujifilm hardware-styled NSIS (`.exe`), MSI (`.msi`), and standalone portable `.exe` builds with zero third-party DLL dependencies.
