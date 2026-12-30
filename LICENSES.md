# NeonLux — Third-Party Dependencies & Licensing

NeonLux is built primarily on native Windows APIs (`user32`, `gdi32`, `dxva2`, `powrprof`, `pdh`, `mfplat`, `mfreadwrite`, `Magnification.dll`) and permissively licensed Rust crates, compiled with a static Windows C Runtime (`+crt-static`) so no external Visual C++ Redistributable is required.

## Rust Crates (Cargo.toml)

| Crate | License | Purpose |
|---|---|---|
| `eframe` / `egui` | MIT OR Apache-2.0 | Hardware-accelerated native GUI |
| `hidapi` | MIT | Cross-platform USB HID access (Windows native backend) |
| `nusb` | MIT OR Apache-2.0 | Pure-Rust WinUSB bulk transfers for AIO LCDs |
| `image` | MIT OR Apache-2.0 | Native PNG, JPEG, GIF, and WebP decoding/encoding |
| `sysinfo` | MIT | CPU, RAM, and process detection for Game-Aware profiles |
| `serde` / `serde_json` | MIT OR Apache-2.0 | Configuration and `.nlux` theme manifest serialization |
| `rfd` | MIT | Native OS file and folder dialogs |
| `tray-icon` | MIT OR Apache-2.0 | System Tray icon and live temperature badges |
| `directories` | MIT OR Apache-2.0 | Standard OS config and theme paths |
| `futures-lite` | MIT | Minimal async executor for USB bulk completion |
| `flate2` | MIT OR Apache-2.0 | Pure-Rust ZIP Deflate/CRC32 for `.nlux` Theme Packs & Diagnostic Bundles |

## Runtime Hardware Interfaces (Windows OS / Vendor DLLs)

- **Windows Built-in DLLs** (`user32.dll`, `gdi32.dll`, `dxva2.dll`, `powrprof.dll`, `pdh.dll`, `mfplat.dll`, `mfreadwrite.dll`, `Magnification.dll`): OS-provided APIs, dynamically linked at runtime.
- **Native Media Playback:** GIF, PNG, JPG, WebP, and H.264/HEVC MP4 decode natively via Windows Media Foundation (`MFSourceReader`).
- **FFmpeg (`ffmpeg.exe`):** Optional external subprocess used only as a fallback for codecs without an installed Media Foundation decoder (such as VP9 WebM on stock Windows). Not bundled or required.
- **NVIDIA NVML (`nvml.dll`)**: Loaded dynamically at runtime only if installed by the user's NVIDIA display driver.
- **AMD ADL2 (`atiadlxx.dll`)**: Loaded dynamically at runtime only if installed by the user's AMD display driver.

## Low-Level Hardware Driver Layer (PawnIO & PawnIO.Modules)

NeonLux distinguishes between the two separately licensed components by **namazso**:

1. **PawnIO Kernel Driver & Library (`PawnIO`, `PawnIOLib.dll`)**
   - **Author / Homepage:** namazso (`https://pawnio.eu/`)
   - **License:** **Proprietary (Freeware)** — redistributed strictly via the unmodified, Microsoft-signed official `PawnIO_setup.exe` installer (executed silently during setup if PawnIO is not already installed; never repackaged or modified).
   - **Linkage:** Loaded dynamically at runtime via `LoadLibraryW` inside the privileged `NeonLuxHwSvc` service. On systems where PawnIO is not installed or not applicable (e.g., laptops/tablets using Display, Eye Care, Thermal Guard, and USB peripherals only), NeonLux operates cleanly without SMBus/SuperIO features.

2. **PawnIO.Modules (`SmbusPIIX4.bin`, `SmbusI801.bin`, `LpcIO.bin`, `AMDFamily17.bin`, `IntelMSR.bin`)**
   - **Author / Source Code:** namazso (`https://github.com/namazso/PawnIO.Modules`)
   - **License:** **GNU Lesser General Public License v2.1 (LGPL-2.1)** — full license text included at `modules\COPYING`.
   - **Compliance Architecture:**
     - Zero LGPL `.bin` modules are statically embedded in `NeonLux.exe` (`include_bytes!` was removed in v0.9).
     - All modules are distributed as separate files in `<install_dir>\modules\` alongside `modules\COPYING` and `LICENSES.md`, and loaded dynamically at runtime via `src/pawnio_modules.rs`, allowing users to inspect, audit, or replace any LGPL module freely.
     - Attribution, LGPL-2.1 notice, and upstream source URL are displayed in the installer notices screen and in NeonLux's **Settings -> About & Third-Party Licenses** panel.
