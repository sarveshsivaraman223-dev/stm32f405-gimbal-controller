# Manufacturability & DRC Findings (Board Rules vs. Real Fab Capability)

Recurring pattern on this project: the board's default DRC rules were sometimes stricter than JLCPCB's real capability (false positives), and sometimes looser (real defects almost went unnoticed). Each case was verified against JLCPCB's actual published specs rather than assumed.

## 1. USB-C Connector — NPTH Clearance (Real Defect, Confirmed)
- **Symptom:** DRC error — Pad A12 [GND] of J1, hole clearance 0.25mm required, actual 0.1944mm.
- **Root cause confirmed by direct math:** Pad A12 (rounded rect, 0.6×1.24mm) to nearest NPTH (0.65mm dia) — calculated edge clearance = 0.194mm, matching DRC exactly.
- **Confirmed as a known, documented bug** in the official KiCad footprint `Connector_USB:USB_C_Receptacle_G-Switch_GT-USB-7010ASV` — an independent user on a KiCad forum measured the identical issue at 0.1751mm on the same footprint.
- **JLCPCB's real minimum (verified via their own capabilities page): pad-to-hole spacing = 0.45mm.** The board's 0.25mm rule was actually looser than JLCPCB's real minimum here — meaning this was a genuine manufacturability defect, not a false positive.
- **Attempted fix #1 (GCT USB4105-xx-A footprint swap):** Change Footprint dialog was configured correctly but the swap silently failed to apply (pad positions/net name at bottom of Pad Properties still showed the old footprint after "Change" — root cause never fully confirmed, possibly a UI refresh issue).
- **Successful fix: `USB_C_Receptacle_XKB_U262-16XN-4BVC11_modforjlc`** — a community-modified footprint explicitly labeled as a JLC clearance fix, found via search. Verified as functioning after swap by checking that pad geometry visually changed and DRC cleared.
- **Lesson:** verify a footprint swap actually took by checking whether the pad *geometry/position* changed on the board — not by re-checking a Properties field that mirrors the schematic Value (which never updates on a footprint swap).

## 2. USB-C Connector — Board Edge Clearance (False Positive, Confirmed)
- **Symptom:** Board edge clearance violation — rule requires 0.5mm, actual 0.4mm (PTH pad S1 [GND] of J1).
- **Context:** S1 is the connector's shield/ground leg, positioned close to the board edge by design (right-angle, edge-launched USB-C connector needs to align with an enclosure cutout).
- **JLCPCB's real minimum (multiple independent sources):** 0.2mm minimum, 0.3mm recommended safety margin (their own stated milling tolerance is ±0.2mm).
- **Conclusion:** the board's 0.5mm rule was stricter than necessary. 0.4mm actual clears JLCPCB's real capability.
- **Resolution:** DRC violation excluded rather than relocating the connector (which could break alignment with an enclosure cutout). Recommended follow-up: verify via JLCDFM (jlcdfm.com) before final order for a manufacturer-verified pass.

## 3. DRV8313 Thermal Via — Hole Size Floor (Self-Inflicted, then Resolved)
See 02_motor_driver_thermal_design.md — board's 0.3mm minimum hole size floor conflicted with TI's 0.2mm reference thermal via size. Resolved by using 0.33mm drill (satisfies both the datasheet's PowerPAD guidance and the board's own hole-size rule) rather than lowering the global rule.

## 4. LSM6DSRTR (IMU) — NC Pin Clearance (Confirmed Datasheet-Driven, Not a Layout Fix)
- **Symptom:** Clearance violations between adjacent unconnected ("NC"/"x") pins (pins 4, 9, 10, 11), each treated by KiCad as its own unique phantom net.
- **Datasheet check (ST LSM6DSR, same package family as LSM6DSRTR) confirmed via direct pin table lookup:**
  - Pin 10 (OCS_Aux): "Leave unconnected... Leave pin electrically unconnected and soldered to PCB."
  - Pin 11 (SDO_Aux): "Connect to VDD_IO or leave unconnected"
  - Pin 4 (INT1) and Pin 9 (INT2) are actually **functional interrupt pins**, not NC — if unused in this design, that's a deliberate choice, not the same category as 10/11.
- **Conclusion: do NOT tie pins 10/11 to GND.** These have defined alternate-function meanings (Auxiliary SPI mode) and grounding them could interfere with that mode if ever enabled. This is different from the DRV8313 thermal vias, where GND assignment was datasheet-confirmed correct.
- **Resolution: exclude the DRC clearance violations on these specific NC pins** rather than modifying the schematic/netlist.

## 5. LSM6DSRTR — Uniform Clearance Violation Across ALL Pins (Footprint Pitch, Not Per-Net)
- **Symptom:** unlike the isolated NC-pin case, clearance violations appeared on every pin on U3, including pins with real, connected signals (SDA, SCL, VDD, etc.) — ruling out a per-net exclusion approach (unsafe for connected pins).
- **Root cause:** LGA-14 package at 0.5mm pin pitch — pad copper width + board's 0.2mm clearance rule exceeds the physically available gap between adjacent pads at this pitch, uniformly.
- **JLCPCB's real minimum clearance (2-layer, 1oz copper): 0.127mm (5 mil)** — independently corroborated by a forum case describing the same 0.5mm-pitch scenario, where JLCPCB support confirmed 0.127mm as their real usable minimum.
- **Resolution: lower the board's global clearance rule** (recommended: 0.15mm, comfortably above JLCPCB's 0.127mm floor) rather than attempting per-pin fixes — since the issue is uniform and systemic to the footprint's pitch, not an individual net problem.
  - **Status confirmed 2026-09-28:** the 0.15mm global clearance rule is applied in `STM32F405RGT6 DRONE PCB.kicad_pro` (`min_clearance: 0.15`).

## General Principle Established
When a DRC rule conflicts with real geometry:
1. Confirm whether the issue is uniform (footprint-wide, systemic) or isolated (one or two specific pins/nets) — this determines whether a global rule change or a targeted fix/exclusion is appropriate.
2. Check the datasheet before assuming a pin can be safely tied to a net (e.g., GND) — "unconnected" does not always mean "safe to ground."
3. Verify board-rule-vs-reality against the actual fab's published capability page, not assumption in either direction (rules can be too strict OR too loose).
4. Use JLCDFM (or equivalent) for a final manufacturer-verified check before ordering, since published capability pages are a good approximation but not a guarantee for a specific design.
