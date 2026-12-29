# 2010 Volvo V50 1.6D (DV6TED4) — Bosch EDC16C34-2.30 (`SW 1037503149P403850_`) v3 3-Mode Switchable Multimap Package

[![ECU](https://img.shields.io/badge/ECU-Bosch_EDC16C34--2.30-0ea5e9?style=for-the-badge)](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)
[![SW](https://img.shields.io/badge/SW-1037503149P403850__-38bdf8?style=for-the-badge)](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)
[![Multimap](https://img.shields.io/badge/3--Mode_Multimap-v3_Mod3NoGearLim-22c55e?style=for-the-badge)](#3-mode-switchable-multimap-architecture--switching)
[![Popcorn](https://img.shields.io/badge/Synchro_Popcorn_%2F_HC-4500_RPM-f97316?style=for-the-badge)](#synchro-zero-fuel-popcorn--hardcut--launch-control)
[![Launch](https://img.shields.io/badge/Launch_Control-2500_RPM-eab308?style=for-the-badge)](#synchro-zero-fuel-popcorn--hardcut--launch-control)
[![Emissions](https://img.shields.io/badge/EGR_%2F_DPF_%2F_ADM-OFF-ef4444?style=for-the-badge)](#clean-base-emissions--dtc-restoration)
[![Checksum](https://img.shields.io/badge/Checksum-12%2F12_0xCAFEAFFE_Verified-10b981?style=for-the-badge)](#included-binary--checksums)
[![License: GPL v3](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)](LICENSE)
[![YouTube Demo](https://img.shields.io/badge/YouTube-Live_Demo_Short-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/cxCl6TjuGJo)

Complete **v3 3-Mode Switchable Multimap** calibration package for the **2010 Volvo V50 1.6D (DV6TED4)** equipped with **Bosch EDC16C34-2.30** — featuring atomic `r15` calibration switching via **Brake Pedal + Cruise `+`/`-`**, live **tachometer & glow-plug mode indication**, **Mod 3 unrestricted 1st/2nd gear torque (`340 Nm`)**, **4500 RPM Synchro Popcorn / Hardcut**, **2500 RPM Launch Control**, **EGR / DPF / ADM (Eolys) Delete**, **260 km/h Vmax**, and **105 restored critical safety DTCs**.

---

## Live Mode-Switching Demo Video

[![Watch the v3 3-Mode Multimap live demo on YouTube Shorts](assets/multimap_demo_preview.jpg)](https://youtube.com/shorts/cxCl6TjuGJo)

> Click the preview banner above to watch the full **1080×1920 HD** demo on **YouTube Shorts** (`15.7 s`, audio included) — live **Brake + Cruise `+`/`-`** switching across **Mod 1 (`1000 RPM`)**, **Mod 2 (`2000 RPM`)**, and **Mod 3 (`3000 RPM`)** with glow-plug confirmation.
>
> **[▶ Watch on YouTube Shorts](https://youtube.com/shorts/cxCl6TjuGJo)** · **[▶ Watch in GitHub Player](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34/blob/main/assets/Volvo-V50-EDC16C34-Multimap-Short-HD.mp4)** · **[⬇ Download Raw MP4 (15.2 MB)](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34/raw/main/assets/Volvo-V50-EDC16C34-Multimap-Short-HD.mp4)**

---

## Vehicle & ECU Specifications

| Parameter | Value |
| :--- | :--- |
| **Vehicle / Engine** | 2010 Volvo V50 1.6D (`DV6TED4` / `D4164T`, 1.6L 16V Common-Rail Diesel, 5-Speed Manual, Non-Start-Stop) |
| **Hardware Setup** | Stock `GT1544V` VNT Turbocharger, Stock Injectors / CP3 Pump, Empty Downpipe |
| **Stock Output** | `109 PS` (`80 kW`) / `240 Nm` (`265 Nm` factory overboost peak) |
| **v3 Multimap Output** | **Mod 1:** EcoPlus Comfort · **Mod 2:** Stage 1+ Clean (`306–312 Nm`) · **Mod 3:** Stage 1+ Smoke Hardcut (`322–328 Nm`, no 1st/2nd gear torque limit) |
| **ECU Hardware** | Bosch **EDC16C34-2.30** · `0 281 011 775` / `4N51-12A650-BB` / `31211076` |
| **Software / Boot ID** | `1037503149P403850_` (Bootloader: `1037375523P403820_`) |
| **Flash Size & Format** | `2,097,152` bytes (`2 MB`, Big-Endian Motorola / PowerPC) |
| **Flashing Method** | **K-TAG `P66` BDM** (External Flash `.FLS`) — always archive your original full backup |

---

## Included Binary & Checksums

All **12 Bosch EDC16C34 `FADECAFE / CAFEAFFE`** Flash checksum blocks (`BOOT`, `CBOOT`, `CODE` `0x040000..0x0FFFFF`, runtime sub-blocks, and `CAL` `0x1C0000..0x1FDFFF`) are pre-computed and verified. Factory bootloader/CBOOT (`0x000000..0x03FFFF`) and RSA trailers remain 100% untouched.

| File | Role | Size | `0x0FFF7C` (Code CS) | `0x1FDF78` (Cal CS) | SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Volvo_V50_1.6D_MULTIMAP_v3_Mod3NoGearLim_HC4500.FLS`** | **Recommended — v3 3-Mode Switchable Multimap** (`Mod3NoGearLim`, `HC4500`, `Launch 2500`, EGR/DPF/ADM/SS Off, Vmax 260, 105 DTCs) | `2,097,152 B` | `0x56188A97` | `0xCF931143` | `92a20029a565092eef2438483ba965f266cd6b140b9cdb5d8687d1dfa5846167` |

---

## 3-Mode Switchable Multimap Architecture & Switching

Mode switching runs directly inside the MPC562 PowerPC code sector using **atomic `r15` calibration table pointer swaps** — zero reboot, zero limp mode, zero CAN traffic interruption:

- **How to Switch Modes:** Hold the **Brake Pedal** and press **Cruise `+`** (`1 → 2 → 3`) or **Cruise `-`** (`3 → 2 → 1`).
- **Cold Boot Default:** Always starts safely in **Mod 1** (`EcoPlus Comfort`, `r15 = 0x04A5A4`).
- **Live Dashboard Feedback (`3 s` confirmation):**
  - **Stationary:** Tachometer jumps to `1000 RPM` (Mod 1) · `2000 RPM` (Mod 2) · `3000 RPM` (Mod 3) **and** glow-plug lamp blinks `1×` / `2×` / `3×`.
  - **While driving:** Tachometer continues showing live engine RPM; glow-plug lamp blinks `1×` (Mod 1) · `2×` (Mod 2) · `3×` (Mod 3).

### Mode Comparison

| Mode | `r15` Base | Character | Torque (`2000–2750 RPM`) | Gear Torque Table (`r15[0x2AC]`) | Limiter / Launch |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **Mod 1** | `0x04A5A4` | **EcoPlus Comfort** (smooth daily / wet weather) | Mild / OEM+ | `0x1CD7AC` (`1st: 255`, `2nd: 275–300`, `3rd–6th: 340`, `Rev: 240`, `N: 350 Nm`) | Factory smooth |
| **Mod 2** | `0x1EC400` | **Stage 1+ Clean Popcorn** (smoke-free daily sport) | `306–312 Nm` | `0x1CD7AC` (`1st: 255`, `2nd: 275–300`, `3rd–6th: 340`, `Rev: 240`, `N: 350 Nm`) | Synchro Popcorn **`4500 / 4420 RPM`** + Launch **`2500 / 2440 RPM`** |
| **Mod 3** | `0x1ECA00` | **Stage 1+ Smoke Hardcut** (unrestricted traction) | `322–328 Nm` | **`0x1F93C0`** (`1st–6th: 340.0 Nm`, **`1st & 2nd gear limit removed`**, `Rev: 240`, `N: 350 Nm`) | Synchro Hardcut **`4500 / 4485 RPM`** + Launch **`2500 / 2440 RPM`** |

---

## v3 Calibration Improvements (Road-Log Tuned)

Developed and validated from live road logs to eliminate silent mid-range torque cuts and top-end boost/fuel taper found in `v2`:

1. **Hidden Gear Clutch Torque Limiters (`TOC[171]` & Mod 3 `0x1F93C0`):**
   - **Mod 1 & Mod 2 (`0x1CD7AC`):** 1st gear `250 → 255 Nm`, 2nd gear `265 → 275–300 Nm`, 3rd–6th gears `265 → 340 Nm` (removes the silent `~285 Nm` cut while keeping controlled 1st/2nd traction).
   - **Mod 3 (`0x1F93C0`, dedicated cloned 444 B table):** 1st & 2nd gears raised all the way to **`340.0 Nm`** (`1st–6th = 340 Nm`), delivering full torque from 1st gear while preserving **`240 Nm` Reverse** and all core `EngPrt` / turbo / rail safety limiters.
2. **Alternate `Nm → IQ` Maps (`TOC[155]`):** `0x1CC2C2` and `0x1CC506` axes extended `300 → 350 Nm` (factory main `0x1CC07E` kept intact for accurate torque model & trip computer).
3. **Axis Alignment & Rail Stability:** WOT-aligned Rail / SOI / Boost / VNT axes (`52–56 mg/hub` real fueling range) matching the factory `1600 bar` injector duration axis — `1600 bar` sustained ceiling (`RailLim = 1620 bar` in Mod 2/3, `1600 bar` factory in Mod 1).
4. **High-RPM VNT / Boost Retention (`0x1E445C` & twin `0x1E3D90`):** Reverted excessive vane opening above `2400 RPM` and added `+2.4%..+4.4%` vane control across `3500–4500 RPM` for flat top-end boost.
5. **Verified `v2 → v3` Comparison (4th Gear, `80 °C`, WOT Simulation):**

| Parameter | v2 Mod 2 → **v3 Mod 2** | v2 Mod 3 → **v3 Mod 3** |
| :--- | :--- | :--- |
| **Internal Torque (`2000–2750 RPM`)** | `285–287 → 306–312 Nm` | `285–287 → 322–328 Nm` |
| **IQ @ `3750 RPM`** | `42.83 → 48.00 mg` (`+5.17`) | `53.36 → 52.85 mg` (balanced) |
| **IQ @ `4000 RPM`** | `39.87 → 45.60 mg` (`+5.73`) | `50.61 → 50.13 mg` (balanced) |
| **IQ @ `4250 RPM`** | `36.60 → 43.70 mg` (`+7.10`) | `47.16 → 48.00 mg` (`+0.84`) |
| **Rail Pressure (`3750–4250 RPM`)** | `1392–1484 → 1600 bar` (`+116..208`) | `1570–1626 → 1600 bar` (stable) |
| **Boost @ `4000 RPM`** | `2162 → 2226 mbar` (`+64`) | `2239 → 2260 mbar` (`+21`) |
| **Boost @ `4250 RPM`** | `2091 → 2182 mbar` (`+91`) | `2164 → 2206 mbar` (`+42`) |
| **VNT Duty (`3500–4000 RPM`)** | `29.7–30.9% → 32.4–33.4%` | `28.9% → 32.8–33.8%` |

*PowerPC machine-code emulation verified atomic `r15` transitions (zero stray writes across 100 cruise ticks), Mod 1 cold-boot default, Mod 2/3 limiter hysteresis, and `12/12` Bosch checksums.*

---

## Synchro Zero-Fuel Popcorn / Hardcut & Launch Control

Both limiters operate cycle-synchronously on every cylinder TDC (`Synchro`) directly via `FuelCutBits` (`0x03`), cutting all injection quantities and durations to zero instantly without dropping rail pressure or depending on coolant-temperature torque ramps:

- **Mod 2 Popcorn (`4500 / 4420 RPM`):** Instant zero-fuel cut at `>= 4500 RPM`, recovery at `<= 4420 RPM` (`80 RPM` crisp hysteresis).
- **Mod 3 Hardcut (`4500 / 4485 RPM`):** Tight `15 RPM` rapid-fire hysteresis for hard cut limiter sound.
- **Launch Control (`2500 / 2440 RPM`, Mod 2 & Mod 3):** Active **only** when the clutch pedal switch is valid & pressed and vehicle speed is `< 5.00 km/h`. Full fuel returns on the very next TDC as soon as the clutch is released or speed reaches `>= 5.00 km/h`.

---

## Stage 1+ Base Map Addresses (Shared Reference)

| Map / Scalar | Address | Size / Unit | Notes |
| :--- | :--- | :--- | :--- |
| **`AccPed1` / `AccPed2`** | `0x1C1FF0` / `0x1C2234` | `16x16` (`0.1 Nm`) | Smooth OEM low-pedal response, expanded peak request |
| **`EngPrt_trqLim_CUR` / `trqNLim_CUR`** | `0x1CAA84` / `0x1CAB4C` | `19x1` / `16x1` (`0.1 Nm`) | Peak torque limiters with `4551 RPM -> 0 Nm` safety wall |
| **`EngPrt_trqAPSLim_MAP`** | `0x1CA6C4` | `8x12` (`0.1 Nm`) | Atmospheric protection preserved below `850 mbar` |
| **`FlMng_rLmbdSmk_MAP`** | `0x1CB690` | `16x16` (`0.001 lambda`) | Smoke-controlled lambda shaping |
| **`Nm2IQ` Alternates (`TOC[155]`)** | `0x1CC2C2` / `0x1CC506` | `16x16` | Extended `300 -> 350 Nm` (`0x1CC07E` kept factory) |
| **`Gear Torque Limiters` (`TOC[171]`)** | `0x1CD7AC` / `0x1F93C0` | `444 B` | Shared Mod 1/2 (`0x1CD7AC`) & dedicated Mod 3 (`0x1F93C0`) |
| **`InjCrv_phiMI1Bas1` / `Bas2`** | `0x1CEBF4` / `0x1CEE38` | `16x16` | Main injection timing (SOI) aligned to real WOT range |
| **`PCR_rCtlBas_MAP` (VNT) & Twin** | `0x1E445C` / `0x1E3D90` | `16x16` (`%`) | High-RPM boost retention & overshoot control |
| **`PCR_pDesBas_MAP` / `pDesMaxAP_MAP`** | `0x1E6094` / `0x1E62D8` | `16x16` (`mbar` abs.) | Target boost & altitude-protected limit |
| **`PCR_pDesMax_C` (`SVBL`)** | `0x1E6760` | `s16` (`mbar`) | `2400 -> 2500 mbar` |
| **`RailP_pSet1` / `pSet2` / `pLim`** | `0x1EAB28` / `0x1EAD78` / `0x1EB0EE` | `16x16` / `12x8` | Stabilized `1600 bar` target / `1620 bar` Mod 2–3 limit |

---

## Clean Base, Emissions & DTC Restoration

- **EGR / DPF / ADM (Eolys) Delete:** EGR hysteresis curves (`0x1C4C34`, `0x1C4C66`), DPF/Eolys switches (`0x1E91A0..0x1E91B7`, `0x1E91C9..0x1E91CA`), and flatlined differential-pressure / EGT constants (`0x1E97C4..0x1E983F`) configured for an empty downpipe.
- **Speed Limiter Removal (`Vmax`):** `0x1E9E60..0x1E9E64` (`250.0 / 190.0 / 210.0 -> 260.0 km/h`, keeping `0x1E9E5E = 85.0 km/h` emergency limp) and `VSSCD_vMax_C` (`0x1EC266`: `220.0 -> 265.0 km/h`).
- **Rail Overpressure Threshold:** `Rail_pOvrMeUnThresLow_C` (`0x1EA28C`: `1650.0 -> 1690.0 bar`, keeping `1720 / 1750 bar` upper protections untouched).
- **DTC Table Audit (`DSM_Cla @ 0x1C7F49`, 205 paths):**
  - **105 Active Critical DTCs:** Preserved all 22 factory-active paths and restored **83 critical motor/safety fault paths** (Turbo/Boost/VNT, Rail pressure & MeUn, Injectors 1–4 & misfire, Crank/Cam sync, Coolant/Oil/Fuel/IAT temps, 5V supply, Pedals, MAF electrical `P0100/0102/0103`, Glow plugs, VSS, ABS/CAN).
  - **100 Masked DTCs (`0x00`):** EGR / Cooler / TVA / `P0101` airflow plausibility, DPF / Diff-P / EGT / doser, ADM Eolys module, non-fitted Start-Stop hardware paths (`DFC 185` / `P0616` starter relay and `DFC 187` / `P2530` T15 feedback), unused AT/TCM paths, unused Cyl 5–6 paths, torque-monitoring anti-limp paths (`P061B/P061C/P1145`), and factory-empty slots.

---

## Flashing Instructions

1. Always perform and archive a full BDM backup (`backup`, `.FLS`, `.EPR`) before writing.
2. Flash **`Volvo_V50_1.6D_MULTIMAP_v3_Mod3NoGearLim_HC4500.FLS`** via **K-TAG `P66` (`BOSCH EDC16+ FORD/PSA`)** BDM (or an equivalent MPC562 RAM-SBL / BDM tool).
3. If K-TAG prompts *"Select original file"* during checksum verification, point it to your original factory `.FLS` backup (all 12 Flash checksum blocks are already pre-calculated in this file).
4. After first startup, verify cold boot defaults to **Mod 1**, test **Brake + Cruise `+`/`-`** switching (`1000 / 2000 / 3000 RPM` + `1× / 2× / 3×` glow-plug blinks), scan for DTCs, and inspect live boost / rail pressure logs under full load.

---

## Contact

For custom calibrations, logging analysis, or related Volvo P1 tooling:

- **Email:** `kaanyildirim6000@gmail.com`
- **Website:** https://kaanyildirim.com/
- **GitHub:** https://github.com/AyemKaan
- **YouTube:** https://www.youtube.com/@ayemkaanyildirim

---

## License

This project is released as open source under the **GNU General Public License v3.0 (GPL-3.0)** — see the [LICENSE](LICENSE) file for details.

---

## Disclaimer

This calibration is provided strictly for **off-road / closed-course / motorsport** use and ECU reverse-engineering research. Verify the mechanical health of your engine, `GT1544V` turbocharger, oil feed / sump strainer, injectors, intercooler piping, and clutch/flywheel before flashing tuned software. You assume full responsibility for compliance with local emissions and road regulations.

---

## License & Mandatory Attribution (GNU GPL-3.0 Section 7(b))

- **Author:** [Kaan Yıldırım (Ayem Kaan Yildirim)](https://kaanyildirim.com/) · [GitHub](https://github.com/AyemKaan) · [Repository](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)
- **License:** Copyright (C) 2026 [Kaan Yıldırım](https://kaanyildirim.com/) — Licensed under the **GNU General Public License v3.0 (GPL-3.0)** (`SPDX-License-Identifier: GPL-3.0-or-later`). See [LICENSE](LICENSE).
- **Mandatory Attribution Notice (GNU GPL-3.0 Section 7(b)):** Any copy, fork, redistribution, or derivative work must visibly retain **`Kaan Yıldırım`**, **`https://kaanyildirim.com/`**, and **`https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34`** in source headers, documentation, exported reports, console banners, and interactive user interfaces (*Appropriate Legal Notices*). Removing attribution or closing the source terminates license rights. See [NOTICE](NOTICE).
