# NeonLux — PC Hardware & Display Control Suite

**Publisher:** Art of Style Marketing LLC  
**Platform:** Windows 10 / 11 (x64, zero Visual C++ Redistributable required)

NeonLux is a lightweight, native Rust Windows utility combining:
- Cross-vendor **RGB Lighting** & shareable .nlux Theme Packs
- **AIO & USB LCD** GIF / native Media Foundation MP4 / Folder Playlist & Adaptive Telemetry HUD
- **SuperIO Fan Control**, Thermal Guard & live **System Tray** °C/°F temperature badges
- **Per-Monitor Display & Eye Care** (independent Blue Light Filter, NOAA Solar Auto, DDC/CI backlight, and 3-axis × 4-level Color Vision Assistance — off by default)
- **Game-Aware Profiles** with local Steam library discovery

## Latest Download
- **Releases Page:** https://github.com/donaldjeanlay85-cmyk/neonlux-releases/releases/latest
- **Direct Installer:** https://github.com/donaldjeanlay85-cmyk/neonlux-releases/releases/latest/download/NeonLux-Setup-0.9.0-x64.exe

## Beta Testing Notes
- The current beta installer is unsigned while public Authenticode signing (Azure Artifact Signing) is being provisioned — if Windows SmartScreen appears, click **More info -> Run anyway**.
- Required hardware drivers (unmodified Microsoft-signed **PawnIO v2.2.0**) and NeonLuxHwSvc install automatically.
- To report hardware compatibility or any bug, open **NeonLux -> Settings -> Export Diagnostic Bundle (.zip)**.

## Documentation & Licenses
- [Hardware Compatibility Matrix (6-Stage Validation)](HARDWARE_COMPATIBILITY.md)
- [Third-Party Dependencies & Licenses (incl. LGPL-2.1 PawnIO.Modules)](LICENSES.md)