# Motor Driver (DRV8313) Thermal & Power Design

## Current Limiting — Finding
DRV8313's current-limit comparator pins (COMPP, COMPN) are tied directly to GND with no sense resistor, and COMPO is unconnected (marked X). **This means no hardware current limiting is active.** R9/R10 in the schematic were initially suspected to be current-sense resistors but were confirmed to be the SY8201ABC buck regulator's output-voltage feedback divider instead (Vout = Vref × (R9+R10)/R10 ≈ 5.1V with R9=75k, R10=10k) — unrelated to motor current.

**Implication:** current through motor windings is bounded only by winding resistance and the DRV8313's absolute max ratings — no stall/overcurrent protection beyond thermal shutdown.

**Assessment update (2026-09-28):** for a low-speed, light-load gimbal axis this is a tolerable, deliberate tradeoff — stall current is bounded by winding resistance — but ONLY if the supply-voltage problem below is fixed first. The same "bounded by absolute max" reasoning does not save the VM voltage mismatch: the DRV8313's VM operating window is 8–60 V (UVLO ~6.3 V typ / 8 V max), and VM here is wired to VBAT (the 1S/2S-class battery rail). On a 1S pack the driver can never enable; on 2S it browns out under load. This must be resolved by pack choice (≥3S) or driver replacement (e.g. DRV8316-class part) before the current-limit tradeoff is even relevant.

## Charge-Pump Capacitor Values — VERIFIED CORRECT (correction 2026-09-28)
An earlier review draft claimed C26/C23 were off-spec. **That claim was wrong** — it conflated C26/C23 with C27 (0.47 µF on V3P3) and C24 (10 µF buck input cap). Re-verified from the board files:
- **C26 (CPL↔CPH) = 10 nF** — matches TI's "VM-rated 0.01 µF" exactly.
- **C23 (VCP↔VBAT) = 100 nF** — matches TI's recommended 0.1 µF.
- **C27 (V3P3→GND) = 0.47 µF** — matches TI's recommendation for the internal LDO output.
The DRV8313 charge-pump and LDO decoupling is correctly implemented. No change needed.

## Thermal Pad / Via Design (Pad 29 + Vias 30–53)
### Datasheet-Confirmed Facts (TI DRV8313 datasheet)
- Pins 14, 20, 28 = GND
- **Thermal pad (pad 29 in this footprint) = explicitly GND per TI's pin table** ("Must be connected to ground")
- TI Layout Guidelines: "device thermal pad should be soldered to the PCB top-layer ground plane... multiple vias should be used to connect the thermal pad to the ground plane"
- Vias under the exposed pad should be filled/plugged/tented (solder-wicking risk otherwise)

### TI PowerPAD-Specific Guidance (SLMA002 app note, via related PowerPAD part)
- Studied/reference thermal via size: **0.33mm (0.013") drill diameter**
- **"Web construction" (thermal-relief spoke connections) is explicitly NOT recommended for these vias** — use a solid, continuous connection around the full hole diameter instead, since thermal relief adds resistance that hurts heat transfer

### Resolution Sequence (chronological — three separate, related DRC issues)
1. **Annular width violation** (0.05mm actual vs 0.14mm board minimum) — thermal via pads were 0.3mm/0.2mm (drill/pad... actually pad/drill: 0.3mm pad, 0.2mm hole). Fixed by increasing pad diameter to 0.5mm (annular ring = 0.15mm).
2. **Clearance violation** (0mm actual vs 0.2mm minimum) appeared between an enlarged thermal via pad and the neighboring GND pour — root cause was NOT the resize, but that thermal via pads were sitting at `<no net>` instead of being assigned to GND. **Fix: assign all thermal via pads (30–53) to the GND net** — since pad 29 (the thermal pad itself) and the entire via grid underneath it are structurally one GND feature per the datasheet, same-net copper touching is not a violation.
3. **Hole size out of range** (0.2mm actual vs 0.3mm board minimum) after targeting TI's 0.33mm reference drill size. Resolved by using **drill 0.33mm (or 0.3mm), pad 0.6mm** — satisfies both the hole-size floor and the annular ring requirement together (0.6−0.3)/2 = 0.15mm.

### Final Thermal Via Spec
- Drill: **0.3–0.33mm**
- Pad: **0.6mm**
- Net: **GND** (all vias under the exposed pad)
- Connection type: solid/direct, NOT thermal-relief spokes (per TI's explicit recommendation)

## PGND vs GND — Distinction
- Pins 6, 7, 10 (PGND1/2/3) = "Low-side FET source. Connect to GND or to low-side current-sense resistors" — logically distinct from the main GND/thermal-pad group, tied to GND directly only because this design doesn't use current sensing.
- COMPP/COMPN tied to GND is a configuration choice (comparator unused), not an inherent pin function.
- Do not blanket-assign every "GND-adjacent" pin the same way — PGND and COMPP/COMPN were correctly already wired at the schematic level; only the thermal via array needed the net-assignment fix.
