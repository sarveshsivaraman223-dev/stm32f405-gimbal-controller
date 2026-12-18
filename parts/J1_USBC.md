# J1 — USB-C Receptacle (16-pin, USB 2.0)

**Part:** XKB U262-16XN-4BVC11 clone, footprint `MyFootprints:USB_C_Receptacle_XKB_U262-16XN-4BVC11_modforjlc` · **Nets:** VBUS→D1→+5 V, D+/D−→U1 PA11/PA12 · **Cross-ref:** docs/03, parts/U1

## Purpose
Two jobs: (1) alternate power source when no battery is connected — VBUS ORs into the +5 V rail through D1 alongside the buck's D4; (2) firmware/programming port to U1's native full-speed USB device peripheral.

## How it operates on this board
- **Power:** VBUS pins A4/A9/B4/B9 → Net-(D1-A) → D1 (SS34) → +5 V rail. So the board runs from USB alone: VBUS → +5 V → AZ1117 → 3.3 V. Motor stays dead (VM unpowered) — safe bench mode, by design.
- **CC pins:** A5/B5 each pull down 5.1 k (R2/R3) — declares the board a *device/sink* so laptop/charger ports supply VBUS. Both CCs have their own resistor (correct for a UFP; a single resistor or none would break charger negotiation).
- **Data:** D+/D− pins A6/B6 and A7/B7 shorted pair-side → 22 Ω series (R5/R4) → USB_D+/D− → U1 PA12/PA11. Length-matched to ~1.3 mm, solid GND beneath (verified).
- **SBU (A8/B8)** unconnected — correct for a USB 2.0 part.
- **Shield S1** → GND, near board edge (0.4 mm clearance — JLC-fine, DRC exclusion documented in docs/03 §2).
- **History:** the original KiCad library footprint (GCT USB4105 → G-Switch GT-USB-7010) had a pad-to-NPTH clearance bug (0.19 mm real, JLC min 0.45 mm); this community-modified XKB footprint was the fix (docs/03 §1).

## Firmware essentials
No USB VBUS-sense pin to the MCU — firmware can't detect host presence directly (enumerate-only behavior). For a gimbal this is fine; for a battery-powered product it's the usual "powered but not enumerated" nuance.

## Ratings
VBUS 5 V/3 A typical use · connector rated ~10 k insertion cycles class.
