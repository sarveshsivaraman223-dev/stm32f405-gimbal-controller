# Drone Gimbal Controller — Project Overview

## Board Summary
Custom 2-layer PCB gimbal controller, designed in KiCad. NOTE: this board is a SINGLE-AXIS controller — it carries one DRV8313 and one 3-pin motor connector (M1/M2/M3 = one motor's three phases), so it drives ONE 3-phase gimbal motor. A 3-motor gimbal needs three of these boards (or a redesign with three drivers).

## Core Components
| Ref | Part | Function |
|---|---|---|
| U1 | STM32F405RGT6 (LQFP64) | Main MCU |
| U3 | LSM6DSRTR (LGA-14) | 6-axis IMU — UNRESOLVED: schematic symbol Value field still reads "LSM6DS3"; pin-compatible but BOM/silkscreen must be corrected before assembly |
| U4 | DRV8313PWPR (HTSSOP28, PowerPAD) | 3-phase motor driver |
| U5 | SY8201ABC | 5V buck regulator (VBAT → 5V) |
| U2 (schematic) | AZ1117CH2-3.3 | 5V → 3.3V LDO |
| J1 | USB-C receptacle (16P) | Power + programming |
| Y1 | 16MHz crystal | HSE clock source |

## Power Architecture
- **VBAT** → SY8201ABC buck → **+5V**
- **+5V** → AZ1117 LDO → **+3.3V**
- USB VBUS ORs into +5V via D1 (SS34 Schottky) for USB-powered operation
- No hardware current limiting configured on the DRV8313 (COMPP/COMPN tied to GND, COMPO unconnected) — current is bounded only by motor winding resistance and the driver's own absolute ratings, not a deliberate threshold.

## Design Phases Followed
1. Requirements & architecture (peripheral list, power budget)
2. Schematic design (MCU core, power supply, debug interface, peripheral circuits)
3. Schematic review (datasheet cross-check, ERC)
4. PCB layout (placement, stack-up/ground strategy, routing)
5. DRC / design review
6. Fab & assembly prep
7. Bring-up & test (planned)

## Key Risks Identified
- **RESOLVED (2026-09-28): DRV8313 supply voltage.** Decision: battery is **3S or 4S** (11.1/14.8 V nominal), plugged into the existing J2 JST-XH 6-pin balance-lead port (pins 1/6 = VBAT, 2/5 = GND) or J7 header. Verified window: DRV8313 VM 8–60 V ✅ (3S clears UVLO with margin), SY8201 buck input 4.5–27 V ✅, D1/D4 SS34 ✅. **2S is forbidden** (6.0–8.4 V straddles the 8 V UVLO spec → brownout). **Do not exceed 6S** (25.2 V approaches the buck's 27 V ceiling). J2 is a battery+telemetry port: pins 3/4 are UART6; never power a 5 V receiver from pins 1/6.
- ~~Charge-pump capacitor values off-spec~~ **RETRACTED (2026-09-28):** re-verification showed C26 = 10 nF and C23 = 100 nF, both correct per the DRV8313 datasheet. The original review conflated them with C27 (0.47 µF V3P3 cap, also correct) and C24 (10 µF buck input cap). DRV8313 decoupling is done right.
- Crystal load capacitor mismatch (checked against Y1 spec)
- Decoupling omissions on multi-VDD pins (checked against datasheet)
- BOOT0 handling for bootloader recovery
- USB signal integrity on 2-layer (no solid reference plane guarantee under D+/D-)
- No current limiting on motor driver → no stall/short protection beyond thermal shutdown (accepted tradeoff for a low-speed gimbal axis, contingent on the VM voltage question being resolved)
- **OPEN — capacitor voltage ratings not recorded in the files.** Before ordering: VBAT-rail caps (C25, C24, C22, C20, C23) need ≥25 V rating for 3S (≥35 V for 4S); C23 also sees VM+12 V charge-pump rail. Files carry no voltage fields — must be confirmed at BOM time.
- No reverse-polarity or TVS protection on battery input (D1/D4 only isolate the two +5 V sources)
- Footprint library defects (see 03_manufacturability_drc_findings.md)

---
*Copies reconciled against the actual .kicad_sch/.kicad_pcb geometry by Buffy (Codebuff) on 2026-09-28. As-built deviations are marked in each file.*
