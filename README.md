<p>
  <img src="AppIcon.png" width="76" alt="Fuji Recipe Bench Icon" />
</p>

# Fuji Recipe Bench (Windows)

Direct USB-C custom film recipe workbench for Fujifilm X-Series & GFX cameras on Windows 10/11.

[![Downloads](https://img.shields.io/github/downloads/outlawcode/fuji-recipe-bench-windows/total?style=flat-square&color=D42E25&label=Downloads)](https://github.com/outlawcode/fuji-recipe-bench-windows/releases)
[![Latest Release](https://img.shields.io/github/v/release/outlawcode/fuji-recipe-bench-windows?style=flat-square&color=222428&label=Version)](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest)
![Platform](https://img.shields.io/badge/Windows-10%2F11%20x64%20(Native%20WPD)-595C63?style=flat-square&logo=windows&logoColor=white)
[![macOS Edition](https://img.shields.io/badge/macOS-14%2B%20Universal%20Edition-222428?style=flat-square&logo=apple&logoColor=white)](https://github.com/outlawcode/fuji-recipe-bench)

**[Download Fuji Recipe Bench v2.6.1 Installer (.exe)](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest/download/Fuji-Recipe-Bench-2.6.1-Windows-x64-Setup.exe)** — 2.2 MB Native Windows Installer (No Admin Required, Zero USB Drivers)

*Other formats:* [Windows MSI Installer (.msi)](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest/download/Fuji-Recipe-Bench-2.6.1-Windows-x64.msi) (3.0 MB) • [Portable Executable (.exe)](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest/download/Fuji-Recipe-Bench-2.6.1-Windows-x64-Portable.exe) (6.5 MB) • [SHA-256 Checksums](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest/download/SHA256SUMS.txt) • [Changelog](CHANGELOG.md)

> **Looking for macOS?** Download the native macOS 14+ Universal edition (Apple Silicon & Intel): **[outlawcode/fuji-recipe-bench](https://github.com/outlawcode/fuji-recipe-bench)**

![Fuji Recipe Bench Windows Preview](Fuji-Recipe-Bench-Windows-Preview.png)

---

## Features

- **Direct USB-C Sync (`C1–CN`) — Zero Drivers Needed:** Read, compare, back up, and send custom recipe banks directly to your Fujifilm camera over USB PTP using Windows' built-in **Windows Portable Devices (`WPD`)** stack with 100% readback verification. No Zadig, no WinUSB driver replacement required.
- **Perceptual OKLab Reference Look Engine & Darkroom `MATCH REFERENCE LOOK` *(New in v2.5.0)*:**
  - Extracts a compact perceptual OKLab profile (`ReferenceLookProfile`, `160×160` sRGB → OKLab) with 17 lightness quantiles, 3 percentile-weighted luminance zones (shadows, midtones, highlights), chromaticity stats, and 1/3-stop `recommendedEV` (`[-2.0, +2.0]`).
  - Pick any reference photo in Darkroom (`Pick Ref…`) or apply a saved **My Library** recipe carrying a `referenceLook` to auto-activate **`Ref Look (Exact)`** — switch cleanly between **`Ref Look (Exact)`** and **`Fuji Recipe Only`**, tune **Match Strength (0–100%)**, and toggle **Match Darkness / Exposure & Contrast** across live preview, JPEG, 16-bit TIFF, and Batch Export.
- **Darkroom Studio (`Ctrl+E`) — Dual-Engine RAW & JPEG Culling Workbench *(Upgraded in v2.6.0)*:**
  - **Persistent, Resizable & Expandable Workspace:** Never closes or wipes your loaded folder on accidental outside clicks; drag edges/corner to resize or click **Expand (`⛶`)** to fill the window, with one-click **Reopen Last Folder** across restarts.
  - **Contact Sheet Grid View (`G`) & 400% Zoom / Pan:** Switch between **Loupe + Collapsible Filmstrip** and a responsive multi-column **Grid View** (`S / M / L` density), and zoom/pan up to 400% across both single photos and **Before / After** split comparisons.
  - **Photo Picks (`★`), Persistent Export Badges & Selective Multi-Export:** Flag keepers (`P`), filter by **★ Picks** or **Unexported**, see persistent **`✓ JPG` / `✓ TIF` / `✓ JPG·TIF`** badges across sessions, and select specific shots (`Ctrl` / `Shift`-click) for **Export Selected (N)…** or **Export ★ Picks…** — plus a **`♥ Favs`** Quick Apply tab for your pinned favorite recipes.
  - **Studio 3D LUT Engine (Offline):** 33×33×33 3D LUT + 9-stage Fujifilm color science pipeline (highlight-protected White Balance & R/B Shift, 7-axis hue-selective color sculpting & film curves for all **21 Film Simulations**, Color Chrome, FX Blue, Highlight/Shadow tone curve, Clarity, Sharpness, and organic soft-light Grain) — works instantly offline on both `.RAF` and `.JPG`.
  - **Camera Native RAW Engine (USB-C WPD COM):** Connect your Fujifilm body in `USB RAW CONV. / BACKUP RESTORE` mode and switch to **Camera RAW** to upload `.RAF` files directly to the camera's own X-Processor (`0x900C`/`0x900D`/`0xD185`/`0xD183`) for 100% authentic in-camera JPEGs.
  - Apply recipes from `C1–CN`, Collections, or the 1,034-recipe Library, send tuned looks back to `C1–CN` or My Library, and export full-resolution photos (single **Export…** or **Batch Export**) as either EXIF-preserving **JPEG** or lossless **16-bit RGB TIFF (`JPG | TIFF 16b`, LZW compressed)** (locked to JPEG in Camera RAW USB mode).
- **Built-In In-App Auto-Updater *(Upgraded in v2.6.1)*:** Automatically checks for new stable releases ~2 seconds after launch via the zero-rate-limit feed (`releases.json`) with GitHub API fallback, enforces HTTPS `github.com` / `*.githubusercontent.com` host allowlisting + mandatory **SHA-256 verification** before running, and uses a native zero-console Win32 GUI helper (`WaitForSingleObject` + `ShellExecuteW`) for both Installed (`Setup.exe`) and Portable (`Portable.exe` atomic swap & relaunch) upgrades — plus manual **Updates / Check for Updates…**.
- **Self-Hosted Cloudflare R2 Catalog & 3-Tier Offline Fallback:** Instant `0ms` offline startup from local cache or bundled snapshot, silent background sync with **SHA-256 verification**, and disk-cached R2 sample photos (`640px` thumbnails / `1400px` full-res) with automatic fallback to original author URLs.
- **Collections / Shop Mode (`.fujipack`):** Build, organize, import, and export cross-platform `.fujipack` recipe bundles (100% interchangeable with macOS) in `Documents\FujiRecipeBench\Collections\`. Includes **Clone-on-Add** independent slot editing, visual Recipe Library picker, **R2 Featured Packs** templates, **Camera Compatibility Notice** before loading, and native Windows **Save As** export dialog.
- **Photo-to-Recipe Analyzer (`Ctrl+I`):** Drop any **JPEG, JPG, Fujifilm RAF, HIF/HEIC, PNG, WebP, or TIFF** photo to reverse-engineer its recipe offline:
  - **Tier 1 (Native Fujifilm EXIF MakerNotes):** Decodes exact Fujifilm MakerNote recipe parameters and matches against all 1,034 catalog recipes (`≥92%` Matched, `70–91%` Close Match, `<70%` Unique).
  - **Tier 2 (Perceptual OKLab Calibration + 22-Float Offline Visual Matcher) *(Upgraded in v2.5.0)*:** For EXIF-stripped web/Instagram photos, calibrates `DR`, `Highlight`, `Shadow`, full-range `WB/Kelvin/R/B (-9..+9)`, `Color`, and editable 1/3-stop **Camera EV** from OKLab perceptual statistics, displays **`REF LOOK SAVED FOR DARKROOM`**, and embeds `recommendedEV` + `referenceLook` on saved **My Library** recipes for one-click exact matching in Darkroom.
- **Universal Fujifilm Support:** Supports X-Trans IV, V, VI & GFX cameras (from X-Pro3 & X100V up to X100VI, X-T5, X-T6, X-S20, X-M5, and GFX bodies), automatically adapting slot counts (`C1–C4`, `C1–C6`, `C1–C7`, or higher) and supported Film Simulations.
- **1,000+ Community Recipes & Real Sample Photos:** Browse 1,034 recipes (plus your own **My Library** saved recipes) including 630+ entries with real photographs shot on Fujifilm cameras. Swipe horizontally on trackpad/mouse (or `Shift + Scroll`) to flip multiple sample shots, or zoom in with double-click, `Ctrl + Scroll`, or the high-res Lightbox.
- **Zero-Lag Filter (`Clean / No-Lag Random`):** Optional filter (off by default) keeps Grain Off and Clarity at `0` during randomization to prevent the ~1-second *"STORING…"* pause on X-Trans IV/V bodies while preserving `DR200`/`DR400`. Manually applying recipes from the Library always preserves 100% of their original settings.
- **Tactile Hardware Controls:** Rotary Custom Bank & Highlight/Shadow dials, 18×18 White Balance Shift matrix with 8-way Focus Lever joystick (`R / B`), and knurled command thumbwheels.
- **Automatic Backups & Load Any Backup File (`Ctrl+Shift+O`) *(New in v2.4.2)*:** Automatically archives your existing `C1–CN` banks (`.json`) and full camera settings (`.DAT`) atomically to `Documents\FujiRecipeBench\Backups\` before sending changes — and restore any saved `CameraBackupBundle` `.json` into the Workbench anytime via **`Load backup file…`** (`Ctrl+Shift+O`, Custom Banks `•••` menu, or top menu).
- **Lightweight Native Rust + Tauri v2 App:** ~2.17 MB installer, zero third-party DLL or Visual C++ Redistributable dependencies, uses Windows 10/11 built-in Edge WebView2.

---

## Supported Cameras

Works with Fujifilm X-Series & GFX bodies that support `USB RAW CONV. / BACKUP RESTORE` over USB-C (custom bank slots `C1–CN` are auto-detected on connection):

| Series / Sensor | Supported Models | Custom Slots | Film Sims |
| :--- | :--- | :---: | :---: |
| **X-Trans VI** | X-T6 | `C1–C7` | 21 |
| **X-Trans V** | X-E5, X-T50, X100VI, X-T5, X-H2, X-H2S | `C1–C7` | 20 |
| **X-Trans IV** | X-T30 III | `C1–C7` | 20 |
| **X-Trans IV** | X-M5 | `C1–C4` | 20 |
| **X-Trans IV** | X-S20 | `C1–C4` | 19 |
| **X-Trans IV** | X-T30 II, X-E4, X-T4 | `C1–C7` | 18 |
| **X-Trans IV** | X-S10 | `C1–C4` | 18 |
| **X-Trans IV** | **X100V** *(hardware-verified)*, X-Pro3 | `C1–C7` | 17 |
| **GFX** | GFX100RF, GFX100S II, GFX100 II | `C1–C7` | 20 |
| **GFX** | GFX50S II, GFX100S | `C1–C6` | 19 |

**Notes:**
- **Film Simulation Dial cameras (X-E5, X-T50, X-M5, X-T30 III, GFX100RF):** Recipes are sent to the camera's `C1–CN` Custom Settings banks (not the dedicated `FS1–FS3` dial positions). Set the physical Film Simulation dial to **`C`** when shooting with your `C1–CN` recipes.
- **Unlisted newer models:** Any Fujifilm camera supporting `USB RAW CONV. / BACKUP RESTORE` is handled via **Universal (Auto)** mode, which probes exact slot counts automatically (`C1–C16`).
- **Older bodies (X-Trans I / II / III such as X-T1, X-T2, X-T3, X100F, X-E3):** Not supported for direct USB recipe writing, though you can still browse all 1,000+ recipes, manage Collections, and run the Photo-to-Recipe Analyzer in the app.
- **Community testing:** Core PTP protocol hardware-verified on **X100V**; other X-Trans IV/V/VI & GFX models use the shared Fujifilm USB PTP custom-bank protocol. If you test on another body and notice any field quirk, please open an [Issue](https://github.com/outlawcode/fuji-recipe-bench-windows/issues).

---

## Installation

1. Download **`Fuji-Recipe-Bench-2.6.1-Windows-x64-Setup.exe`** from the [Latest Release](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest) *(or use the `.msi` installer / standalone `-Portable.exe` if you prefer not to install)*.
2. Run the setup wizard — installs for your current user with **no Administrator rights required** and **no extra runtimes to install** (Windows 10/11 includes WebView2; older Windows 10 systems will automatically fetch it during setup).
3. **First launch on Windows (SmartScreen):** Because this independent release is not signed with a commercial Authenticode certificate yet, Windows Defender SmartScreen may display *"Windows protected your PC"* on the first run:
   - Click **More info** → **Run anyway**.
   - You can verify the integrity of your download against [`SHA256SUMS.txt`](https://github.com/outlawcode/fuji-recipe-bench-windows/releases/latest/download/SHA256SUMS.txt) in PowerShell:
     ```powershell
     Get-FileHash .\Fuji-Recipe-Bench-2.6.1-Windows-x64-Setup.exe -Algorithm SHA256
     ```

---

## Camera USB Setup

Before connecting your Fujifilm camera via USB-C:

1. On your camera, open:
   `MENU/OK → SET UP → CONNECTION SETTING → PC CONNECTION MODE`
   *(or `Network/USB → CONNECTION MODE` on newer bodies)*
2. Select **`USB RAW CONV. / BACKUP RESTORE`**.
3. Power off the camera, plug in a USB-C data cable directly to your Windows PC, and power it back on. Close **Fujifilm X RAW Studio** or **Windows Photos** if they open automatically.
4. Click **Scan** (`Ctrl+R`) in Fuji Recipe Bench.

---

## Safety & Privacy

- **Hardware-safe:** Only sends standard PTP `SetDevicePropValue` writes to the 17 custom recipe bank registers (`0xD18C–0xD1A4`). Never modifies firmware, shutter count, or system NVRAM, and refuses writes if the camera is not in a valid USB mode (`0xD16E` safety guard).
- **Local-first & Private:** Zero analytics, zero telemetry, zero cookies. Photo-to-Recipe analysis runs 100% locally on your PC — your photos are never uploaded to any server. The only network requests are optional SHA-256-verified R2 catalog updates and HTTPS sample photo fetches (`no-referrer`, cached locally).
- **Hardened Desktop Runtime:** Built with strict Content Security Policy (CSP), minimal Tauri permissions (`core:default`), bounded USB transfer buffers, delete confirmation modals, and direct Win32 `ShellExecuteW` URL handling (zero shell invocation).

---

## Recipe & Photography Credits

All film simulation recipes and sample photographs remain the copyright of their respective creators and photographers, including:

- [Fuji X Weekly](https://fujixweekly.com) (Ritchie Roesch)
- [Film.Recipes](https://film.recipes) Community Archive
- OpenFuji & Fujifilm community contributors (Reggie Ballesteros, Mike Chudley, Ant Studio, and photographers worldwide)

Sample photographs are loaded on demand via HTTPS from Cloudflare R2 / original public hosts and are not bundled inside the application binary. For attribution updates or removal requests, please email `outlawcode@gmail.com`.

---

## Author & Copyright

Created by **outlawcode** (`outlawcode@gmail.com`).
Copyright © 2026 outlawcode. All rights reserved.

*Independent utility for Fujifilm X-Series & GFX photographers. Not affiliated with or endorsed by FUJIFILM Corporation.*
