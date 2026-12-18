# Power Architecture & Trace Width Decisions

## Current Ceiling Used for Sizing
The DRV8313 has **no hardware current limit configured** (COMPP/COMPN tied to GND, COMPO unconnected). With no motor spec available, trace sizing was based on the DRV8313's **absolute maximum rating (~2.5A continuous per channel, up to ~3A transient)** rather than an assumed motor current — the safer assumption when the real ceiling is unknown.

## Trace Width Reference Table (1oz copper, external layer, IPC-2221 estimate)
| Width | ~10°C rise | ~20°C rise |
|---|---|---|
| 0.3mm (12 mil) | ~1.0A | ~1.3A |
| 0.5mm (20 mil) | ~1.4A | ~2.0A |
| 1.2mm (47 mil) | ~2.7A | ~3.7A |
| 1.5mm (60 mil) | ~1.1A→ margin above 3A transient | used as final VBAT/VM/PGND width |

## Final Width Assignments
| Net | Width | Reasoning |
|---|---|---|
| VBAT trunk → DRV8313 VM | **1.5mm** | Sized to DRV8313 absolute max (2.5–3A), not motor spec. **⚠️ AS-BUILT DEVIATION (verified 2026-09-28):** the planned 1.5mm trunk was never routed. Actual: 1.2mm on B.Cu → two series vias → a 0.3mm web into VM pins 4/11, and the buck input caps C25/C24 also hang off 0.3mm segments. The narrow-then-widen fan-out rule was applied in reverse (wide documented section exists only on the phase outputs). Fix: widen the VM neck to 1.0–1.2mm and collapse to a single via. |
| PGND (motor driver return path) | **1.5mm** | Must match VM width — return current is equal to supply current |
| Motor phase outputs (M1/M2/M3, U4 OUT1-3 → J6) | **1.5mm** | Same current as VM, just switched to whichever phase is active |
| 5V rail trunk (post-buck, before splitting to loads) | **1.2mm** | "Medium power" — individual regulator legs |
| VBAT → U5 (5V buck) VIN | **1.2mm** | Feeds only the 5V regulator, not the motor driver. As-built reaches VIN via the C20/R8 stub at 1.2mm — OK. |
| +5V → U2 (3.3V LDO) input | **1.2mm** | Feeds only 3.3V logic loads. CORRECTION (2026-09-28): the doc originally said "VBAT → U2 input" — the AZ1117's input is actually the +5V rail (U2 pin 1 is on the +5V net), not VBAT. |
| 3.3V rail (MCU, IMU, logic) | **0.3mm** | Draw well under 200mA total. As-built: the LDO→MCU trunk is actually 1.2mm F.Cu/B.Cu (good margin); 0.3/0.2mm appears only on stubs, e.g. the BOOT0-button branch. No action needed. |
| USB VBUS → D1 (D1-A net, feeds +5V) | **1.2mm** | Joins the same +5V network |
| R8 (U5 EN pull-up) and similar control/bias/feedback nets | **0.3mm** | Microamp-level current, not power delivery |
| R9/R10 (U5 feedback divider, sets 5V output voltage) | **0.3mm** | Sets voltage via Vref, not a current-carrying net |

## Switching Node Handling (LX, D4-A)
LX (U5 switching node) and D4-A (post-inductor, pre-output-cap) are **not primarily width-limited** — current capacity at 1.2mm is fine, but the actual design priority is:
- Shortest possible physical path (minimizes parasitic inductance → reduces ringing/overshoot)
- Minimal loop area: LX → L1 → back to U5 should be tight and direct
- No sensitive signals (crystal, SPI) routed near this node — it's a noisy, fast-switching net
- Minimize vias on this specific net (each via adds inductance)

**As-built status (2026-09-28):** zero vias on LX/D4-A — rule followed exactly. Loop is moderately loose (U5↔L1 7.2mm, D4 8.6mm further out, C22 6mm from L1) but acceptable at the SY8201's ~1MHz for the ~5V/1A-class load.

## Fan-Out Rule (Narrow-Then-Widen)
Where a wide trace can't physically fit at a fine-pitch pin/pad (e.g., DRV8313's HTSSOP pins, USB-C connector bridging pins), start at 0.3mm to clear the pad, then step up to the target width once clear. Keep the narrow stub as short as possible — it still carries full current for its length, just briefly.

## Multi-Pin Net Bridging (USB-C GND/VBUS)
USB-C intentionally duplicates GND (A1/A12/B1/B12) and VBUS (A4/A9/B4/B9) across multiple pins for current capacity and reversibility. Correct topology: bridge adjacent same-net pins with a short 0.3mm stub directly at the connector, then continue as ONE trace at the target width (1.2mm for VBUS/D1-A) to the rest of the net — not four separate long traces run individually.

## Decoupling Cap Placement Rule (established on ESP32-S3 3.3V stack, applies generally)
- Smallest value cap closest to the pin (fastest response to high-frequency noise)
- Largest value (bulk) cap can sit furthest out (responds to slower current demand)
- Caps must be wired in **parallel** off a shared trunk/pour — never daisy-chained cap-to-cap-to-cap, which adds unnecessary electrical distance for caps further down the chain
- "Distance" that matters is electrical path length (via/trace to pin and back to ground), not raw physical distance or visual alignment
