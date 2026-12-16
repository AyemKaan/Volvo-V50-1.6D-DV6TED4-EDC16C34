# 2010 Volvo V50 1.6D (DV6TED4) — Bosch EDC16C34-2.30 (`SW 1037503149P403850_`) Stage 1+ Tuning Package (v2)

[![ECU](https://img.shields.io/badge/ECU-Bosch_EDC16C34--2.30-0ea5e9?style=for-the-badge)](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)
[![SW](https://img.shields.io/badge/SW-1037503149P403850__-38bdf8?style=for-the-badge)](https://github.com/AyemKaan/Volvo-V50-1.6D-DV6TED4-EDC16C34)
[![Stage 1+](https://img.shields.io/badge/Stage_1+-~135--140_HP_%2F_~300--310_Nm-22c55e?style=for-the-badge)](#stage-1-calibration--map-addresses)
[![Popcorn](https://img.shields.io/badge/Synchro_Popcorn-4500_RPM-f97316?style=for-the-badge)](#synchro-zero-fuel-popcorn--launch-control)
[![Launch](https://img.shields.io/badge/Launch_Control-2500_RPM-eab308?style=for-the-badge)](#synchro-zero-fuel-popcorn--launch-control)
[![Emissions](https://img.shields.io/badge/EGR_%2F_DPF_%2F_ADM-OFF-ef4444?style=for-the-badge)](#clean-base-emissions--dtc-restoration)
[![Checksum](https://img.shields.io/badge/Checksum-12%2F12_0xCAFEAFFE_Verified-10b981?style=for-the-badge)](#included-binary--checksums)

Standalone **v2** **Stage 1+ (~135–140 HP / ~300–310 Nm)** calibration package with **4500 RPM Synchro Popcorn Hardcut**, **2500 RPM Launch Control**, **EGR / DPF / ADM (Eolys) Delete**, **260 km/h Vmax**, and **105 restored critical safety DTCs** for the **2010 Volvo V50 1.6D (DV6TED4)** equipped with **Bosch EDC16C34-2.30**.

> [!IMPORTANT]
> **Multimap Version & Custom Calibrations — Please Get In Touch:**
> This repository contains **only** the standalone **Stage 1+ Popcorn** binary (`Volvo_V50_1.6D_Mod2_Stage1Plus_Popcorn4500_Launch2500.FLS`).
> The **3-Mode Switchable Multimap** (steering-wheel switchable **Stock / Stage 1+ Clean Popcorn / Stage 1+ Smoke Hard Cut** with live tachometer & glow-plug mode indication) is **not uploaded here** — please contact me for inquiries:
> - **Email:** `kaanyildirim6000@gmail.com`
> - **Website:** https://kaanyildirim.com/
> - **GitHub:** https://github.com/AyemKaan

---

## Vehicle & ECU Specifications

| Parameter | Value |
| :--- | :--- |
| **Vehicle / Engine** | 2010 Volvo V50 1.6D (`DV6TED4` / `D4164T`, 1.6L 16V Common-Rail Diesel, 5-Speed Manual, Non-Start-Stop) |
| **Hardware Setup** | Stock `GT1544V` VNT Turbocharger, Stock Injectors / CP3 Pump, Empty Downpipe |
| **Stock Output** | `109 PS` (`80 kW`) / `240 Nm` (`265 Nm` factory overboost peak) |
| **Stage 1+ Target** | `~135–140 HP` / `~300–310 Nm` (`310.0 Nm` indicated peak @ `2250 RPM`, smoke-free `lambda >= 1.09`) |
| **ECU Hardware** | Bosch **EDC16C34-2.30** · `0 281 011 775` / `4N51-12A650-BB` / `31211076` |
| **Software / Boot ID** | `1037503149P403850_` (Bootloader: `1037375523P403820_`) |
| **Flash Size & Format** | `2,097,152` bytes (`2 MB`, Big-Endian Motorola / PowerPC) |
| **Flashing Method** | **K-TAG `P66` BDM** (External Flash `.FLS`) — keep your original full backup safe |

---

## Included Binary & Checksums

All 12 Bosch EDC16C34 `FADECAFE / CAFEAFFE` Flash checksum blocks (`BOOT`, `CBOOT`, `CODE` `0x040000..0x0FFFFF`, runtime sub-blocks, and `CAL` `0x1C0000..0x1FDFFF`) are pre-computed and verified in the published binary (`0x000000..0x03FFFF` bootloader/CBOOT and RSA trailers remain 100% factory untouched).

| File | Description | Size | `0x0FFF7C` (Code CS) | `0x1FDF78` (Cal CS) | SHA-256 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Volvo_V50_1.6D_Mod2_Stage1Plus_Popcorn4500_Launch2500.FLS`** | Stage 1+ + Popcorn 4500 + Launch 2500 + EGR/DPF/ADM Off + Vmax 260 + 105 DTCs | `2,097,152 B` | `0xB8A83A45` | `0x82D968ED` | `2ce96d6e2351f272835873b5dfab23efdea40a70fbc91988cf1353f4edf5471f` |

---

## Stage 1+ Calibration & Map Addresses

Tuned for clean combustion, safe `GT1544V` shaft speed/EGT, and reduced VNT overshoot with a free-flow/empty downpipe (`~57.8–58.5 mg/hub` peak fueling, smoke-limited `lambda >= 1.09–1.14`):

| Map / Scalar | Address | Size / Unit | Stock -> Stage 1+ Change |
| :--- | :--- | :--- | :--- |
| **`AccPed1` / `AccPed2`** | `0x1C1FF0` / `0x1C2234` | `16x16` (`0.1 Nm`) | `0..310.0 Nm` -> `0..330.0 Nm` at high pedal (`0–45%` smooth OEM driveability) |
| **`EngPrt_trqLim_CUR`** | `0x1CAA84` | `19x1` (`0.1 Nm`) | Peak `265.0 Nm` -> **`310.0 Nm @ 2250 RPM`**, `246.0 Nm @ 4000 RPM`, `4550/4551 -> 215/0 Nm` |
| **`EngPrt_trqNLim_CUR`** | `0x1CAB4C` | `16x1` (`0.1 Nm`) | Peak `275.0 Nm` -> **`310.0 Nm`**, `4550/4551 -> 215/0 Nm` |
| **`EngPrt_trqAPSLim_MAP`** | `0x1CA6C4` | `8x12` (`0.1 Nm`) | Opened to `320..240 Nm` (`890–1000 mbar` atm), OEM preserved below `850 mbar` altitude |
| **`FlMng_rLmbdSmk_MAP`** | `0x1CB690` | `16x16` (`0.001 lambda`) | High-air columns blended smoothly down to `lambda = 1.09–1.14` (`>= 1500 RPM`) for smoke-free power |
| **`InjCrv_phiMI1Bas1` / `Bas2`** | `0x1CEBF4` / `0x1CEE38` | `16x16` (`1/42.667 deg BTDC`) | Top Y-axis extended `50.0 -> 60.0 mg/hub`; `+0.75° .. +2.00°` advance (`<= +85 LSB`, max `28.99° BTDC`) |
| **`PCR_rCtlBas_MAP` (VNT)** | `0x1E445C` | `16x16` (`%`) | Y-axis extended `36.0 -> 45.0 / 58.0 mg/hub`; vanes opened `2–5%` at high load (`>= 2400 RPM`) to control downpipe spool spikes |
| **`PCR_pDesBas_MAP` (Boost)** | `0x1E6094` | `16x16` (`mbar` abs.) | Y-axis extended `39.6 -> 38.0/48.0/58.0 mg/hub`; peak **`2350 mbar`** (`1.35 bar`), tapered to `2280 @ 4000 RPM`, `2200 @ 4500 RPM` |
| **`PCR_pDesMaxAP_MAP`** | `0x1E62D8` | `16x16` (`mbar` abs.) | Raised to `<= 2420 mbar` at sea level (`>= 950 mbar` atm); stock altitude protection `<= 850 mbar` kept |
| **`PCR_pDesMax_C` (`SVBL`)** | `0x1E6760` | `s16` (`mbar`) | `2400 mbar` -> **`2500 mbar`** |
| **`RailP_pSet1` / `pSet2`** | `0x1EAB28` / `0x1EAD78` | `16x16` (`0.1 bar`) | Y-axis extended `40.0 -> 48.0 / 58.0 mg/hub`; scaled smoothly up to `1640.0 bar` |
| **`Rail_pSetPointLimNFlTemp_C` (`SVRL`)** | `0x1EB0EA` | `s16` (`0.1 bar`) | `1600.0 bar` -> **`1650.0 bar`** |
| **`RailP_pLim`** | `0x1EB0EE` | `12x8` (`0.1 bar`) | `1600.0 bar` -> **`1650.0 bar`** (`100–4600 RPM`); factory `800 bar` safety row at `5000 RPM` preserved |

Factory reference maps (`Nm2IQ` `0x1CC07E` calibrated to `450 Nm`, `InjCrv_tiET_MAP` `0x1E0C26` calibrated to `100 mg/hub`, `EngPrt_qLim_CUR` `0x1CA652` = `100 mg/hub`, `PCR_pDesMaxIAT_MAP` `0x1E651C` = `3500 mbar`) were audited and kept 100% original so the ECU's torque model and trip computer remain accurate.

---

## Synchro Zero-Fuel Popcorn & Launch Control

Both limiters operate cycle-synchronously on every cylinder TDC (`Synchro`) directly via `FuelCutBits` (`0x03`), cutting all injection quantities and durations to zero instantly without dropping rail pressure or depending on coolant-temperature torque ramps:

- **Popcorn Hardcut (`4500 / 4420 RPM`):** Instant zero-fuel cut at `>= 4500 RPM`, instant fuel recovery at `<= 4420 RPM` (`80 RPM` crisp hysteresis), backed by a `0 Nm` torque wall at `4551 RPM`.
- **Launch Control (`2500 / 2440 RPM`):** Active **only** when the clutch pedal switch is valid & pressed and vehicle speed is `< 5.00 km/h`. Instant zero-fuel cut at `>= 2500 RPM` (`<= 2440 RPM` recovery); full fuel returns on the very next TDC as soon as the clutch is released or speed reaches `>= 5.00 km/h`.

---

## Clean Base, Emissions & DTC Restoration

- **EGR / DPF / ADM (Eolys) Delete:** EGR hysteresis curves (`0x1C4C34`, `0x1C4C66`), DPF/Eolys switches (`0x1E91A0..0x1E91B7`, `0x1E91C9..0x1E91CA`), and flatlined differential-pressure / EGT constants (`0x1E97C4..0x1E983F`) configured for an empty downpipe.
- **Speed Limiter Removal (`Vmax`):** `0x1E9E60..0x1E9E64` (`250.0 / 190.0 / 210.0 -> 260.0 km/h`, keeping `0x1E9E5E = 85.0 km/h` emergency limp) and `VSSCD_vMax_C` (`0x1EC266`: `220.0 -> 265.0 km/h`).
- **Rail Overpressure Threshold:** `Rail_pOvrMeUnThresLow_C` (`0x1EA28C`: `1650.0 -> 1690.0 bar`, keeping `1720 / 1750 bar` upper protections untouched).
- **DTC Table Audit (`DSM_Cla @ 0x1C7F49`, 205 paths):**
  - **105 Active Critical DTCs:** Preserved all 22 factory-active paths and restored **83 critical motor/safety fault paths** (Turbo/Boost/VNT, Rail pressure & MeUn, Injectors 1–4 & misfire, Crank/Cam sync, Coolant/Oil/Fuel/IAT temps, 5V supply, Pedals, MAF electrical `P0100/0102/0103`, Glow plugs, VSS, ABS/CAN).
  - **100 Masked DTCs (`0x00`):** EGR / Cooler / TVA / `P0101` airflow plausibility, DPF / Diff-P / EGT / doser, ADM Eolys module, non-fitted Start-Stop hardware paths (`DFC 185` / `P0616` starter relay and `DFC 187` / `P2530` T15 feedback kept masked since this vehicle has no factory Start-Stop hardware), unused 5-speed Manual AT/TCM paths, unused Cyl 5–6 paths, torque-monitoring anti-limp paths (`P061B/P061C/P1145`), and factory-empty slots.

---

## Flashing Instructions

1. Always perform and archive a full BDM backup (`backup`, `.FLS`, `.EPR`) before writing.
2. Flash `Volvo_V50_1.6D_Mod2_Stage1Plus_Popcorn4500_Launch2500.FLS` via **K-TAG `P66` (`BOSCH EDC16+ FORD/PSA`)** BDM.
3. If K-TAG prompts *"Select original file"* during checksum verification, point it to your original factory `.FLS` backup (all 12 Flash checksum blocks are already pre-calculated in this file).
4. After first startup, scan for DTCs with VIDA/OBD to verify zero unexpected faults outside deleted emissions systems, and inspect live boost / rail pressure logs under full load.

---

## Contact

For the **3-Mode Switchable Multimap** (Stock / Stage 1+ Clean Popcorn / Stage 1+ Smoke Hard Cut with live dashboard indicator) or custom calibration inquiries, please get in touch:

- **Email:** `kaanyildirim6000@gmail.com`
- **Website:** https://kaanyildirim.com/
- **GitHub:** https://github.com/AyemKaan

---

## Disclaimer

This calibration is provided strictly for **off-road / closed-course / motorsport** use and ECU reverse-engineering research. Verify the mechanical health of your engine, `GT1544V` turbocharger, oil feed / sump strainer, injectors, intercooler piping, and clutch/flywheel before flashing tuned software. You assume full responsibility for compliance with local emissions and road regulations.
