# NeonLux — Six-Stage Hardware Compatibility & Validation Matrix

**Strict Honesty Policy:** This document strictly separates **code-implemented protocols** (`Stage 1`) from **physically validated hardware** (`Stage 2`–`Stage 6`). An entire vendor ecosystem is **never** labeled compatible because one model works, and no device reaches `Stage 6` without a verified 24–72 hour soak run with zero unexpected restarts or leaks.

## Six-Stage Validation Scale

| Stage | Label | Required Evidence |
|---|---|---|
| **Stage 1** | **Protocol implemented** | Driver written to documented USB HID / WinUSB / SMBus / SuperIO / DLL spec; compiles cleanly; **NOT tested on physical hardware**. |
| **Stage 2** | **Device detected** | Physical hardware enumerates and matches expected VID:PID / SMBus signature / SuperIO chip ID / EDID. |
| **Stage 3** | **Communication confirmed** | Live handshake, firmware read, or telemetry packet succeeds without bus or transport error. |
| **Stage 4** | **Basic operation validated** | Core control verified live on physical hardware (e.g., color write, LCD frame upload, fan PWM response, gamma/backlight change). |
| **Stage 5** | **Full functionality validated** | All channels/modes, edge cases, clean state restoration (e.g., BIOS Auto, original gamma), and crash/service recovery verified on physical hardware. |
| **Stage 6** | **Long-duration stability validated** | Verified across 24–72h continuous operation (`Soak-NeonLux.ps1`), zero unexpected process/service restarts, bounded memory/handles, sleep/resume, and disconnect/reconnect recovery. |

---

## Carried-Forward Safety & Platform Qualifications (Must Remain Visible in Release Docs)

- **GUI Crash Recovery (15s Heartbeat Expiration):** `[VERIFIED]` physically on `ITE IT8689E @ 0x0A40` (force-killed unelevated GUI; `NeonLuxHwSvc` autonomously restored BIOS Auto within 15s with zero IPC traffic and logged event to `%ProgramData%\NeonLux\hw_service.log`).
- **IPC Concurrency (RAM SMBus + Cooling Telemetry + Heartbeat):** `[VERIFIED]` under 10s 3-client concurrent stress (`833/833 OK`, `0` failures; `0.83 ms` P50 telemetry alongside `18.65 ms` P50 SMBus RAM writes).
- **Service Restart Recovery:** `[VERIFIED]` (`Stop-Service` restored BIOS Auto in `282.9 ms`; unelevated GUI survived restart, automatically reconnected, and re-applied active fan profile).
- **88°C Emergency Thermal Override:** `[VERIFIED — UNIT-TESTED ONLY]` via `evaluate_watchdog()` (`watchdog_forces_emergency_max_at_88c`); **NOT physically demonstrated** by overheating a live CPU.
- **Sensor-Failure Abort (3 Consecutive Misses):** `[VERIFIED — UNIT-TESTED ONLY]` via `evaluate_watchdog()` (`watchdog_aborts_manual_pwm_after_3_consecutive_sensor_failures`); **NOT physically induced** on live hardware.
- **Windows Sleep / Resume (`PBT_APMRESUMESUSPEND`):** `[LIKELY]` — `RegisterServiceCtrlHandlerExW` power-event handler, hardware rescan, and `service_epoch` GUI curve resync are implemented (and the identical `service_epoch` resync path is verified across service restarts), but a **real physical Windows suspend/resume cycle is still pending**.
- **SuperIO PWM Polarity:** `[VERIFIED]` on **`ITE IT8689E` (`0x0A40`) ONLY** (active-high `0xFF = 100%`, physically confirmed on `SYS Fan 2`). `Nuvoton NCT679x` manual PWM and `Fintek F718xx` remain **Stage 1** and unverified for polarity across board revisions.
- **Native Media Foundation Codecs:** `[VERIFIED]` H.264 `.mp4` decodes natively without `ffmpeg`; VP9 `.webm` fails on stock Windows without WebM MF extensions and automatically falls back to `ffmpeg.exe`.

---

## Physically Validated Hardware (Stage 5 — Pending 24–72h Stage 6 Soak)

| Vendor & Model | Hardware Revision / FW | Device Identifiers | Detection | Comm | Basic Op | Full Op | 24–72h Stability | Current Stage | Known Limitations | Validation Date | Physical Test Availability |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **Gigabyte** B650 GAMING X AX V2 (`IT5702`) | FW `0.76.83.0` | USB HID `048D:5702` | Pass | Pass | Pass | Pass | Pending | **Stage 5** | 5V ARGB H1/H2 + 12V RGB verified; 24–72h soak & USB replug pending | 2026-12-30 | Available (Operator rig) |
| **TeamGroup** T-Force Delta RGB DDR5 (`ENE`) | `AUDA0-E6K5-0101` | AMD PIIX4 SMBus `0x71`, `0x73` (8 LEDs/DIMM) | Pass | Pass | Pass | Pass | Pending | **Stage 5** | RBG byte order; verified direct & via `NeonLuxHwSvc` IPC under 153-req concurrent load; 24–72h soak pending | 2026-12-30 | Available (Operator rig) |
| **Thermalright** Stream Vision AIO LCD | Model `0x07` (`640×480` JPEG) | WinUSB `87AD:70DB` (`EP 0x01`/`0x81`) | Pass | Pass | Pass | Pass | Pending | **Stage 5** | GIF, native MF H.264 MP4, FFmpeg WebM, folder chains, adaptive HUD verified; WinUSB interface 0 is exclusive while GUI streams (`--probe` sees `os error 5` when GUI is open); 24–72h soak pending | 2026-12-30 | Available (Operator rig) |
| **AMD** Ryzen 9 9900X CPU Thermal | Zen 5 (Family `1Ah`) | PawnIO `AMDFamily17.bin` SMN `0x00059800` | Pass | Pass | Pass | Pass | Pending | **Stage 5** | Live Tctl (`47.0–56.3°C`) verified via `NeonLuxHwSvc` IPC; 88°C emergency & sensor-drop unit-tested only | 2026-12-30 | Available (Operator rig) |
| **ITE / Gigabyte** `IT8689E` SuperIO Fan & Temp | B650 GAMING X AX V2 | PawnIO `LpcIO.bin` @ `0x0A40` | Pass | Pass | Pass | Pass | Pending | **Stage 5** | 4 fan channels, 6 board temps, active-high PWM (`58% -> 31%` / `38%`), crash-recovery BIOS Auto & stop-service BIOS Auto physically verified; sleep/wake & 24–72h soak pending | 2026-12-30 | Available (Operator rig) |
| **Dell** `AW2720HF` Display | `2560×1440`, Primary | Win32 EDID `DELA14A` (`UID516`) | Pass | Pass | Pass | Pass | Pending | **Stage 5** | `DDC/CI: true`, `HDR: false`; stable `monitor_device_path`, Gamma LUT, DDC/CI & Color Vision verified; HDR/fullscreen edge cases pending | 2026-12-30 | Available (Operator rig) |
| **Sony** `SONY AVSYSTEM` Display | `1440×2560`, Secondary | Win32 EDID `SNY045B` (`UID524`) | Pass | Pass | Pass | Pass | Pending | **Stage 5** | `DDC/CI: false` (gracefully handled), `HDR: false`; independent per-monitor Gamma LUT & `stable_id` verified | 2026-12-30 | Available (Operator rig) |

---

## Protocol-Implemented Hardware (Stage 1 — NOT Physically Validated)

> **Warning:** Every row below is **Stage 1 (Protocol implemented in code only)**. Do **not** advertise these devices as verified or supported until physical unit testing advances them to Stage 4/5/6.

| Vendor & Target Family | Hardware Revision | Device Identifiers | Driver Module | Detection | Comm | Basic Op | Full Op | 24–72h Stability | Current Stage | Known Limitations / Verification Gaps | Validation Date | Physical Test Availability |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| **ASUS** Aura USB Motherboards & Controllers | Gen 1 observed (external beta) | USB HID `0B05`: `18F3`, `1939`, `19AF`, `1A52`, `1A53`, `1AA6`, `1ACE`, `1B11`, `1867`, `18A3`, `18A5` | `src/rgb/asus_aura.rs` | Pass (beta) | Pass (beta) | Pending | Pending | Untested | **Stage 3** | Detected & listed active as ASUS Aura Gen 1 on external beta rig (2026-12-31); full color/header isolation & AM5/Z790/Z890 validation pending | 2026-12-31 | External beta tester |
| **MSI** Mystic Light USB Motherboards | Unverified | USB HID `1462` (185B volatile RAM report `0x52`) | `src/rgb/msi_mystic.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Strictly volatile RAM-only (`save=0x00`); per-board header maps vary | — | Not available |
| **ASRock** Polychrome USB Motherboards | Unverified | USB HID `26CE:01A2` | `src/rgb/asrock_cm.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Needs physical board verification | — | Not available |
| **Cooler Master** MasterPlus ARGB Controllers | Unverified | USB HID `2516`: `1011`, `0173`, `0051`, `00B1` | `src/rgb/asrock_cm.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Needs physical controller capture/verification | — | Not available |
| **Corsair** Lighting Node PRO/CORE, Commander PRO/CORE/XT, iCUE LINK | Unverified | USB HID `1B1C:0C0B..0C3F` | `src/rgb/corsair_hub.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | iCUE LINK (`0C3F`) newer multiplexed framing requires physical capture | — | Not available |
| **Corsair** Vengeance PRO/SL & Dominator DDR4/DDR5 RAM | 4 DIMMs observed (external beta) | SMBus `0x58..0x5F` (CRC-8) via PawnIO | `src/rgb/corsair_ram.rs` | Pass (beta) | Pass (beta) | Pending | Pending | Untested | **Stage 3** | 4 Corsair DIMMs detected & active via `NeonLuxHwSvc` on external beta rig (2026-12-31); full color accuracy & DDR4/DDR5 matrix pending | 2026-12-31 | External beta tester |
| **Lian Li** UNI HUB SL / AL / SL-Infinity / SL v2 / AL v2 | Unverified | USB HID `0CF2`: `7750`, `A100..A105` | `src/rgb/lianli_hub.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Needs validation across v1 & v2 hub firmware | — | Not available |
| **NZXT** RGB & Fan Controller / Hue 2 / Smart Device V2 / Kraken X3 RGB | `2010` (FW `1.13`), `2007` (FW `2.1`) added in `v0.9.9` | USB HID `1E71`: `2001`, `2006`, `2007`, `2009`, `200B`, `2010`, `2011`, `2019`, `201F` | `src/rgb/nzxt_razer.rs` | Pending | Pending | Untested | Untested | Untested | **Stage 1** | Lighting-only `0x22` HUE 2 protocol (never writes fan/pump); multi-device `probe_all` added in `v0.9.9` + optional `yield_nzxt_to_cam` & read-only CAM palette mirror; physical blue/green channel isolation test pending on beta rig | — | External beta tester |
| **Razer** Chroma ARGB Controller | Unverified | USB HID `1532:0F1F` (90B CRC) | `src/rgb/nzxt_razer.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Additional Razer peripherals not yet mapped | — | Not available |
| **Logitech G** Lightsync Peripherals | Unverified | USB HID++ 2.0 `046D:C08B..C53F`, `0A78` | `src/rgb/peripherals.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Dynamic `0x8070`/`0x8071` feature lookup untested on live mouse/KB | — | Not available |
| **SteelSeries** Prism Peripherals | Unverified | USB HID `1038:1610..1836` | `src/rgb/peripherals.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Needs physical device verification | — | Not available |
| **WLED** Network LED Strips | Unverified | UDP DRGB `:21324` | `src/rgb/wled.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Standard DRGB spec; untested against live ESP32/ESP8266 node | — | Not available |
| **NZXT** Kraken Z3 & Kraken Elite AIO LCD | Unverified | WinUSB `1E71`: `3008`, `300C`, `300E` | `src/lcd/nzxt_kraken.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | 2024+ Kraken Elite v2 (`3012`) not yet captured | — | Not available |
| **Turing / TURZX** 3.5" Smart Screen | Unverified | USB-CDC Serial `1A86:5722` (`COMx`) | `src/lcd/turing.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Rev-A protocol implemented; Rev-B & 5" models untested | — | Not available |
| **Intel** SMBus (`I801`) & Core CPU Thermal (`MSR`) | 10th–15th Gen | PawnIO `SmbusI801.bin`, `IntelMSR.bin` (`0x1B1`/`0x19C`) | `src/rgb/pawnio.rs`, `src/cooling/sensors.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Needs physical Intel Z690/Z790/Z890 rig | — | Not available |
| **NVIDIA** GeForce GPU Telemetry (`NVML`) | RTX / GTX | Runtime `nvml.dll` | `src/cooling/sensors.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Pending Operator's incoming RTX 5090 | — | Pending (RTX 5090) |
| **AMD** Discrete Radeon GPU Telemetry (`ADL2`) | RX 6000/7000/9000 | Runtime `atiadlxx.dll` (PMLog/ODN/OD5) | `src/cooling/sensors.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Host currently on iGPU (`No dGPU/ADL Sensor` reported cleanly) | — | Not available |
| **Nuvoton** `NCT679x` SuperIO Fans & PWM | Unverified | PawnIO `LpcIO.bin` | `src/cooling/superio.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Manual PWM & polarity NOT physically verified | — | Not available |
| **Fintek** `F718xx` SuperIO Fans & Temps | Unverified | PawnIO `LpcIO.bin` | `src/cooling/superio.rs` | Untested | Untested | Untested | Untested | Untested | **Stage 1** | Sensor-only implementation; untested on physical board | — | Not available |

---

## Unimplemented Investigation Queue (Stage 0)
- **ASUS ROG Ryujin II / III AIO LCD** (`0B05:1988` / `0B05:1AA2` — requires USB packet capture or physical unit).
- **Corsair iCUE LINK LCD Cap** (requires iCUE LINK endpoint capture).
- **NZXT Kraken Elite 2024+ (`1E71:3012`)** (updated firmware bulk protocol).
