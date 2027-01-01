# NeonLux Changelog

All notable updates, bug fixes, and stability improvements for **NeonLux** are documented here.
Beta testers: check the version shown in the top-left of NeonLux (or in Windows **Apps & Features**) against the latest release below before reporting an issue.

---

## [0.9.9] — 2027-01-01

### Added
- **NZXT `1E71:2010` (RGB & Fan Controller) & `1E71:2007` (Kraken X3 RGB) Support (Stage 1 — Awaiting Physical Isolation Verification):** Added both PIDs to the HUE 2 lighting-only driver (`src/rgb/nzxt_razer.rs`, never sends fan/pump speed commands) and upgraded NZXT discovery (`probe_all`) to open multiple NZXT USB controllers simultaneously keyed by device instance path rather than display name.
- **Per-Subsystem Rescan Tracking & Structured Hardware Discovery Log:** Clicking **Rescan Hardware** now tracks real per-engine completion (`RGB`, `LCD`, `Cooling`, `Display` with elapsed ms and explicit 10-second timeout reporting) instead of showing a permanent `"Rescanning..."` message. Added a collapsible **Hardware Discovery Log** in **Devices** (plus `--probe` and Diagnostic Bundle `.zip`) clearly distinguishing `[CONNECTED]`, `[YIELDED TO CAM]`, `[OPEN ERROR]`, and `[UNSUPPORTED PID]` across known RGB USB vendors.
- **Read-Only NZXT CAM Palette Importer & CAM Coexistence Yield:** Added an optional **Import NZXT CAM Palette (Read-Only)** drawer in **Themes** that parses CAM's `lightingController.json` (`activeProfileId`, `profiles[].channelSettings[]`, preserving `deviceUniqueId + channelName`) without ever editing CAM files or touching fan/pump settings, plus a **"Yield NZXT USB devices to NZXT CAM"** toggle so CAM can remain the sole NZXT writer while NeonLux mirrors those colors onto ASUS, Corsair, Gigabyte, or other devices.

### Fixed
- **System Tray Left-Click Window Flash:** Disabled `tray-icon`'s default `menu_on_left_click` (which previously fired the popup menu simultaneously with restoring the window), added a 250 ms click debounce, and used a Win32 `HWND_TOPMOST -> HWND_NOTOPMOST` foreground pulse so left-clicking the tray icon reliably opens and keeps NeonLux in front while right-clicking opens the tray menu.

### Reliability & External Beta Validation
- **18.9-Hour Continuous Soak (`v0.9.8`):** `1,127` samples, **`0` anomalies** — GUI Private `175.47 -> 149.19 MB` (max `181.76 MB`), Handles `730 -> 678`, Service Private `8.45 -> 8.69 MB`.
- **External Beta Tester Confirmation:** **ASUS Aura Gen 1** and **Corsair SMBus RGB RAM (4 DIMMs)** confirmed detected and active on an external Windows test system.

---

## [0.9.8] — 2026-12-30

### Fixed
- **System Tray "Open NeonLux" / Left-Click Not Restoring Window:** Fixed a Windows `eframe` issue where hiding the window to the System Tray paused repaint ticks so tray open/quit flags never woke the UI, and where rapid tray hover/move events could bury click events. The tray thread now drains all queued tray/menu events immediately, wakes the hidden NeonLux window natively via Win32 (`ShowWindow` / `BringWindowToTop` / `SetForegroundWindow`), and triggers an explicit `egui` repaint & focus so both **Open NeonLux**, left-click restore, and **Quit NeonLux** respond instantly from the tray.

---

## [0.9.7] — 2026-12-30

### Fixed
- **SMBus RGB RAM Not Updating With Theme Swaps (`ServiceRamDriver` Startup Race):** Stopped the cooling thread from firing an unnecessary `HwRequest::Rescan` on initial GUI launch (which cleared `NeonLuxHwSvc`'s RAM drivers and raced against `ServiceRamDriver::probe()`, causing the GUI to drop RAM RGB until a manual rescan).
- **Automatic RAM Driver Re-Attach & Full-Palette Sync:** Added 5-second background auto-attach for `ServiceRamDriver` in the RGB engine if `NeonLuxHwSvc` starts or restarts after the GUI, evenly downsampled the full active LED strip across all RAM LEDs so DIMMs display the entire theme gradient (not just the first slice), aligned SMBus frame pacing (`45 ms` internal guard vs `65 ms` client rate) to prevent dropped frames, and surfaced SMBus write errors cleanly instead of swallowing them.

---

## [0.9.6] — 2026-12-30

### Fixed
- **RGB Color Accuracy (Perceptual LED Gamma 2.2 Correction):** Added sRGB-to-linear LED gamma (`γ = 2.2`) conversion on hardware output while keeping the in-app strip preview in sRGB. Physical ARGB/RAM LEDs now render deep true reds, fiery oranges, vivid hot pinks, and crisp seafoam-turquoise instead of washing out into pink, yellow, or pastel white.
- **Eliminated White/Off-Color Washout from Drifting Objects:** Replaced additive clipping (`add_clamped`) in the Stars/Comets/Fireflies/Sparks/Rain overlay with clean alpha-over blending (`blend_overlay`) and tighter footprints so drifting effects accent your palette instead of blending opposite hues into white, pink, or random extra colors.
- **Cleaner Palette Color Fidelity Across All Themes:** Added pure-stop dwell + cubic smoothstep easing to `sample_palette()`, fixed `Aurora` and `CyberPulse` so they animate strictly within the chosen palette stops without muddying opposite colors together, and retuned **Solar Flare** (vibrant crimson/orange/gold flames with golden comets instead of dim breathing + white comets), **Miami Vice** (distinct seafoam-turquoise `[0, 235, 195]` + electric hot pink `[255, 16, 130]` bands), **Night City Pulse**, and **Magma** so hardware output matches the in-app swatches.

---

## [0.9.5] — 2026-12-30

### Fixed
- **Built-In RGB Themes No Longer Override App UI Mode (e.g. Arctic Frost -> Light Mode):** Cleared forced `app_theme` overrides from all built-in lighting themes (including **Arctic Frost**, which previously forced NeonLux into Light Mode) and defaulted the **Themes** tab's `App UI Theme` apply scope to unchecked so switching RGB themes always preserves your chosen app appearance (`Light / Dark / System / NeonLux`) unless you explicitly opt in for a custom `.nlux` pack.

---

## [0.9.4] — 2026-12-30

### Fixed
- **GUI Memory & Handle Spike During File Browsing:** Fixed an issue caught during long-running soak testing where opening file or folder pickers could cause `NeonLux.exe` private memory and handle counts to spike permanently (`124 MB -> 709 MB`, `658 -> 2,424` handles). All native file/folder dialogs now execute in an isolated short-lived helper process (`--pick-dialog`) so Windows Explorer Shell extensions, OneDrive overlays, and media thumbnailers unload 100% the instant a dialog closes.
- **Unbounded LCD Video/GIF Memory Growth:** Capped decoded LCD frame caching strictly to **48 MB** per resolution (e.g., max 52 RGBA frames at `640×480`, down from 180 frames / `166 MB`), switched GIF loading to frame-by-frame streaming instead of buffering every full-resolution frame simultaneously, reclaimed freed buffer capacity on media switch (`shrink_to_fit`), and released `mfplat`/`mfreadwrite` handles cleanly after Media Foundation decoding.
- **Version Tracking Drift:** Unified all version surfaces (`Cargo.toml` -> Windows PE `FileVersion`/`ProductVersion`, UI header, `Apps & Features`, `--probe`, `NeonLuxHwSvc`, and installer filename `NeonLux-Setup-<version>-x64.exe`) from a single source of truth so testers can immediately tell when a newer build is available.

### Performance
- Active GUI private memory measured at **`175.0 MB`** (down from `188.9 MB` baseline); `NeonLuxHwSvc` steady at **`8.5 MB`** private memory and `0.83 ms` P50 IPC telemetry latency.

---

## [0.9.3] — 2026-12-30

### Added
- **5 New Built-In RGB Themes:**
  - **Miami Vice** (electric turquoise, hot pink, and dark contrast)
  - **Magma** (layered molten reds and deep obsidian veining)
  - **Deep Space Nebula**
  - **Event Horizon**
  - **Supernova**

### Fixed
- **CPU Load Stuck at 100%:** Replaced broken single-sample CPU calculation with native Win32 `GetSystemTimes` delta sampling so CPU utilization updates accurately in the top bar and LCD HUD.
- **RAM Readout Format:** Switched the RAM display from raw MB to system memory percentage (`RAM XX%`) via native `GlobalMemoryStatusEx`.
- **Themes Tab vs. Lighting Tab Priority:** Applying a theme from the **Themes** tab now automatically takes lighting priority without needing to manually trigger Blackout in the **Lighting** tab first; editing controls in **Lighting** cleanly hands priority back. Built-in themes also preserve your active LCD video/GIF while updating the HUD accent color.
- **Fan Curves & AIO Pump Safety:**
  - Protected dedicated AIO **`Pump / OPT`** headers on BIOS Auto during normal fan curves so curves never throttle liquid cooler pumps while case/radiator fans ramp responsively.
  - Added Windows `PERFBOOSTMODE = 0` management to the **Thermal Guard** power controller to smooth processor boost heat spikes cleanly without killing overall responsiveness.

---

## [0.9.2] — 2026-12-30

### Fixed
- **Periodic Monitor Blinking / 1-Second Blackout:** Eliminated the 4-second background `dxva2.dll` DDC/CI I2C probe loop (which could trigger brief signal blanking on some display/receiver pairs) by switching display hot-plug detection to a pure in-memory topology signature and making gamma/DDC restores strictly idempotent.
- **Rounded Tab Selection & Hover Highlights:** Upgraded the top navigation pills (`Devices`, `Themes`, `Lighting`, `LCD Studio`, etc.) to a true convex rounded-pill GPU mesh so active gradients and hover highlights match the rounded button corners cleanly.
- **Legacy Beta Upgrade Cleanup:** Installer now automatically removes older Inno Setup beta entries (`unins000.exe`) when upgrading so **Apps & Features** never shows duplicate NeonLux entries.

---

## [0.9.1] — 2026-12-30

### Changed
- **Commercial-Free Standalone Installer (NSIS 3.13):** Migrated packaging to a compact `~6.0 MB` self-contained NSIS installer under **Art of Style Marketing LLC** with automatic silent Microsoft-signed PawnIO installation, external LGPL-2.1 `modules\`, `sc.exe failure` service crash recovery, unelevated launch, and clean uninstallation.
- **UI Modularization:** Split the interface cleanly into dedicated per-tab modules (`src/ui/tabs/*.rs`) for long-term maintainability with zero behavioral regressions.

---

## [0.9.0] — 2026-12-30 (Initial Public Beta)

### Added
- **Privilege-Separated Architecture:** Unelevated GUI (`NeonLux.exe`, zero UAC prompts, native Windows Explorer drag-and-drop) paired with narrow local-only `NeonLuxHwSvc` Windows Service (`\\.\pipe\NeonLuxHwSvc_v1`, SDDL interactive-user-only, `PIPE_REJECT_REMOTE_CLIENTS`, overlapped multi-worker IPC).
- **Hardware Safety Watchdog:** Independent 2-second service watchdog with 15-second GUI heartbeat expiration -> automatic BIOS Auto fan restoration (physically verified on `ITE IT8689E`), plus unit-tested 88°C emergency override and 3-miss sensor-failure fallback.
- **Cross-Vendor RGB & LCD Engine:** Gigabyte RGB Fusion, ASUS Aura USB, MSI Mystic Light USB, ASRock Polychrome USB, Cooler Master ARGB, ENE & Corsair SMBus RAM, Corsair/Lian Li/NZXT/Razer/Logitech G/SteelSeries controllers, WLED UDP, Thermalright Vision AIO/Case LCDs, NZXT Kraken LCD, and Turing Smart Screen (see `HARDWARE_COMPATIBILITY.md` for exact 6-stage physical validation status per device).
- **Native Video Playback:** Windows Media Foundation (`MFSourceReader`) for H.264/HEVC MP4 playback with automatic FFmpeg fallback for VP9 WebM and native GIF/image/folder playlists.
- **Individual Monitor Control, Eye Care & Color Vision Assistance:** Per-monitor brightness, color temperature (`1900K–6500K`), NOAA solar/scheduled Eye Care (OFF by default), and 3-axis × 4-strength Daltonization color-vision correction (`Protanopia`, `Deuteranopia`, `Tritanopia`).
- **Cooling, System Tray Badges & Game-Aware Profiles:** SuperIO fan curves, toggleable `°C`/`°F` numeric System Tray temp badges, Steam library auto-discovery, `.nlux` shareable theme packs, and 1-click Diagnostic Bundle (`.zip`) export in Settings.

---

## Known Limitations (Current Beta)
- **Unsigned Beta Installer:** Beta builds are currently `NotSigned` (`Art of Style Marketing LLC` Azure Artifact Signing will be provisioned prior to full public launch), so Windows SmartScreen may show an "Unknown Publisher" prompt (`More info -> Run anyway`).
- **Hardware Validation Scope:** Protocol implementations outside our test bench are tracked honestly at Stage 1 in `HARDWARE_COMPATIBILITY.md` until physically verified by testers.
- **WebM / VP9 Playback:** Stock Windows environments without the Microsoft VP9 Video Extension automatically fall back to `ffmpeg.exe` for `.webm` files; `.mp4` (H.264/HEVC), `.gif`, `.png`, and `.jpg` work natively.
