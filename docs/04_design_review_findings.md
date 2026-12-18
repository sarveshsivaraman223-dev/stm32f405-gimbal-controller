# Post-Doc Design Review — As-Built Board vs. Documentation (2026-09-28)

Full geometric review of `STM32F405RGT6 DRONE PCB.kicad_pcb` / `.kicad_sch` performed after docs 00–03 were written. This file records what the review confirmed, what it contradicted, and what remains open. Method: parsed the actual KiCad s-expression files, rebuilt pad world-coordinates (with footprint rotation — note KiCad maps pads via wx = cx + dx·cosθ + dy·sinθ, wy = cy − dx·sinθ + dy·cosθ), traced every copper segment/via per net, and computed the widest-path bottleneck width per current path.

## Confirmed Correct (docs match board)
- Thermal via array under U4 pad 29: all on GND, ~0.3mm drill, solid direct connection (02 ✓)
- COMPP/COMPN → GND (U4 pins 13/14), COMPO unconnected (pin 19) — no hardware current limit (00/02 ✓)
- R9/R10 = SY8201 FB divider (75k/10k ≈ 5.1V out), R8 = EN pull-up (00/01/02 ✓)
- USB-C footprint = `MyFootprints:USB_C_Receptacle_XKB_U262-16XN-4BVC11_modforjlc` (03 ✓); `report.txt` still logs the earlier failed GCT swap
- Global clearance 0.15mm applied in `.kicad_pro` (03 ✓)
- Zero vias on LX/D4-A switching nodes; +5V/VBAT/3.3V trunks at 1.2mm as documented (01 ✓)

## Contradictions Found (docs vs. as-built)
1. **VM trunk never built to spec.** Doc 01 plans 1.5mm VBAT→VM; as-built is 1.2mm B.Cu → 2 series vias → 0.3mm web into U4 pins 4/11. Buck input caps C25/C24 also hang off 0.3mm. Fan-out rule applied in reverse. Fix: widen neck to 1.0–1.2mm, single via.
2. **IMU identity stale.** Doc 00/03 say LSM6DSRTR / checked LSM6DSR tables; schematic Value still reads "LSM6DS3". Pin-compatible, but BOM/silkscreen/Value must be corrected before assembly.
3. **Doc 00 scope overstatement.** Board is single-axis (one DRV8313, one 3-pin motor connector). A 3-motor gimbal needs 3 boards or a redesign.
4. **Doc 01 wrong rail on LDO input.** U2 (AZ1117) input is +5V, not VBAT (verified: U2 pin 1 on +5V net).

## Critical Open Item — DRV8313 Supply Voltage
DRV8313 VM operating range 8–60 V (UVLO ~6.3 V typ / 8 V max, TI datasheet + TI E2E confirmation). As-built, VM = VBAT (low-voltage battery rail feeding the SY8201 buck). Consequences: 1S pack → driver can never enable; 2S → browns out under load sag. **Decision required:** ≥3S pack keeps the DRV8313 (and validates doc 01's trace sizing); 1–2S pack requires driver replacement (DRV8316-class, 4.5–35 V, same PWM interface) — not a rework, a board-rev change.

## Fixes Applied (2026-09-28, same day as review)
1. **U3 Value field → "LSM6DSR"** in both `.kicad_sch` and `.kicad_pcb` (library symbol name `Sensor_Motion:LSM6DS3` intentionally left — renaming would break the lib link; Value drives BOM/silkscreen).
2. **VBAT web into U4 widened 0.3 → 0.45 mm** (all 18 F.Cu segments in the U4 VM region, x≈95–100.5 / y≈51–64). **Then DRC-validated via `kicad-cli pcb drc`:** the first pass showed 4 clearance violations at 0.125 mm (a GND via, a U4 pad, and two /M1 traces sit tighter than endpoint math suggested) → 3 segments narrowed to 0.38 mm and the 0.79 mm U4.11 stub reverted to 0.3 mm. Final state: **0 clearance violations, 0 unconnected items, ERC 0 errors** (kicad-cli, 2026-09-28).
3. **New custom DRC rule** in `STM32F405RGT6 DRONE PCB.kicad_dru`: any VBAT track narrower than 1.0 mm raises a DRC violation — **verified firing via kicad-cli** (currently flags 18 segments: the 0.45/0.38/0.3 mm web remnants and the two VM feed vias' context). This is the remaining neck punch list, now machine-visible.
4. Backup copies of the edited board/schematic were written to /tmp before editing.

## Still Open (requires decisions/tools, not just edits)
- ~~DRV8313 VM ≥ 8 V vs low-voltage pack~~ **CLOSED 2026-09-28:** battery decision recorded as **3S or 4S** via J2 JST-XH balance port. DRV8313 (8–60 V) and SY8201 (4.5–27 V) both verified in range. 2S forbidden, >6S forbidden. Residual: confirm VBAT capacitor voltage ratings at BOM time (not recorded in files).
- VM feed vias (2 × 0.6/0.3 mm series) should be enlarged to 0.7/0.3 mm or paralleled — needs KiCad interaction or another scripted pass.
- J2 pins 1/6 stay on VBAT by decision (battery/balance port, telemetry on pins 3/4) — any receiver plugged there must tolerate pack voltage. Battery reverse-polarity/TVS protection remains unimplemented (owner's call).

## Additional Findings (not in docs 00–03)
- ~~Charge-pump caps off-spec~~ **RETRACTED 2026-09-28:** C26 = 10 nF and C23 = 100 nF are actually correct per datasheet; the original claim conflated them with C27 (0.47 µF V3P3) and C24 (10 µF buck input). DRV8313 decoupling verified correct.
- J2 (receiver port) pins 1 & 6 carry raw VBAT — damages receivers expecting 4–5.5 V. Confirm intent or rewire to +5V.
- No reverse-polarity protection or TVS on battery input; D1/D4 only OR the two +5V sources.
- U1 pin 11 (VBAT/RTC) unconnected — acceptable, noted for completeness.
- What verified well: MCU decoupling cluster 8–16 mm with GND vias; VDDA chain via L2 ferrite with +3.3VA pour; crystal load caps 3.1/3.3 mm with short direct routes; USB D+/D− length match 1.3 mm with 22 Ω series at connector; U4 thermal pad via-in-array; U5 GND via 0.01 mm from pad.

## Current-Limit Tradeoff — Reassessed
For a low-speed gimbal axis, no hardware current limit is tolerable (stall bounded by winding resistance) — provided the VM voltage item is resolved first. Downgrade from "risk" to "accepted tradeoff" only after that decision.
