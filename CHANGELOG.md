# Changelog

All notable changes to **Fuji Recipe Bench (Windows)** are documented in this file.

## [2.3.0] — 2026-12-23

### Highlights
- **Cloudflare R2 Hosted Catalog & 3-Tier Offline Fallback:**
  - Instant `0ms` offline startup from local cache or bundled database (1,034 recipes, 632 color signatures, Featured Packs).
  - Silent background sync against Cloudflare R2 (`5s` timeout, SHA-256 verified before atomic replacement), plus manual sync button on the bottom telemetry bar.
  - Resilient sample photo loading: prioritizes fast R2 `640px` thumbnails (Library) and `1400px` full-res images (Viewfinder/Lightbox), automatically falls back to original author URLs, and caches downloaded photos locally (`%LOCALAPPDATA%\FujiRecipeBench\Photos`) for 100% offline repeat viewing.
- **Collections / Shop Mode (`.fujipack`):**
  - Create, edit, organize, import, and export cross-platform `.fujipack` collections (`Documents\FujiRecipeBench\Collections\`), 100% compatible with the macOS edition.
  - Dedicated **New Collection** modal, Shop/Author branding, Target Camera Body adaptation, and **R2 Featured Packs** starter templates.
  - **Clone-on-Add** independent slot editing (name, notes, and every Film/WB/Tone/Detail setting), visual **Add from Library** photo picker, **Camera Compatibility Notice** before loading to Workbench, and native Windows **Save As** dialog when exporting `.fujipack`.
- **Photo-to-Recipe Analyzer (`Ctrl+I`):**
  - Upload or drag-and-drop **JPEG, JPG, Fujifilm RAF, HIF/HEIC, PNG, WebP, or TIFF** photos with a live analysis loading overlay.
  - **Tier 1 (Exact Fujifilm MakerNotes EXIF):** Decodes Fujifilm MakerNote tags offline and matches against all 1,034 recipes with exact parameter diffs (`≥92%` Matched, `70–91%` Close Match, `<70%` Unique).
  - **Tier 2 (22-Float Offline Visual Color Matcher):** When EXIF is stripped (Instagram/web photos), computes an offline 22-float color/contrast/grain/hue signature, matches against 632 indexed recipes, and synthesizes an editable **`VISUAL ESTIMATE (NO FUJIFILM EXIF)`** recipe.
  - Save analyzed recipes directly to a Workbench slot (`C#`), **My Library**, or any **Collection**.

### UI, Polish & Security
- Moved **Library**, **Collections**, and **Photo → Recipe** tools to the top bar beside the camera selector.
- Added confirmation modals on every delete action (Collections, Pack slots, and My Library custom recipes).
- Expanded **Quick Manual (`Help`)** with full documentation for R2 Catalog, Collections/Shop Mode, and Photo-to-Recipe Analyzer.
- Fixed recipe slot text contrast, added 18×18 subtle grid lines to the WB Shift matrix, fixed Recipe Library card layout & tab scroll-to-top, and updated the Fujifilm NSIS installer artwork to `v2.3.0`.
- Hardened external link opening with direct Win32 `ShellExecuteW` + strict URL validation, tightened CSP, and bounded WPD USB read buffers.

---

## [2.2.0] — 2026-12-23

- Initial native Windows 10/11 x64 release (Rust + Tauri v2 + native Windows Portable Devices WPD USB-C PTP transport, zero third-party drivers, zero VC++ Redistributable DLLs).
- 21 Fujifilm camera profiles (`X-T6` → `X-Pro3`, `X-E5`, `GFX`, `Universal (Auto)`), 21 Film Simulations, 1,034 recipes (632 with real sample photos), automatic atomic JSON + `.DAT` backups, and custom Fujifilm-styled NSIS (`.exe`), MSI (`.msi`), and Portable `.exe` packages.
