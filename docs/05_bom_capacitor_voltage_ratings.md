# BOM — Capacitor Voltage Ratings for 3S/4S Packs (2026-09-28)

Only five caps see battery voltage; two more see the DRV8313 charge-pump rail. Everything else is logic-rail and is pack-independent. Worst-case voltages assume full-charge pack (3S = 12.6 V, 4S = 16.8 V) and the DRV8313 charge-pump ceiling of VM + 12 V.

## Paste-ready table

| Ref | Value | Rail / position | Worst V @ 3S | Worst V @ 4S | Min rating 3S | Min rating 4S | Recommended part style |
|-----|-------|-----------------|--------------|--------------|---------------|---------------|------------------------|
| C23 | 100nF | DRV8313 VCP reservoir (VCP↔VBAT) | ~24.6 V | ~28.8 V | 25 V | 35 V | X7R 0603 **50 V** |
| C26 | 10nF | DRV8313 CPH↔CPL flying (TI: "VM-rated") | ~24.6 V | ~28.8 V | 25 V | 35 V | X7R 0603 **50 V** |
| C25 | 47uF  | VBAT bulk, buck input (1210) | 12.6 V | 16.8 V | 16 V | 25 V | see note 2 |
| C24 | 10uF  | VBAT HF, buck input (0805) | 12.6 V | 16.8 V | 16 V | 25 V | X5R **25 V** 0805 (derates — see note 3) |
| C20 | 10uF  | VBAT near U5 VIN (0805) | 12.6 V | 16.8 V | 16 V | 25 V | X5R **25 V** 0805 (derates — see note 3) |
| C22 | 47uF  | Buck output, ~5.1 V rail (1210) | 5.5 V | 5.5 V | 10 V | 10 V | X5R 16 V 1210 |
| C21 | 100nF | SY8201 bootstrap (BS↔LX) | ~5 V across terminals | ~5 V | 10 V | 10 V | X7R 16 V (LX swings to pack V; only the 5 V drive appears across the cap) |
| C9  | 22uF  | +5V rail (ORed w/ USB VBUS, ≤5.5 V) | 5.5 V | 5.5 V | 10 V | 10 V | X5R 16 V |

## Pack-independent (any X5R/X7R ≥ 10 V; 6.3 V would work but 10 V is the same price)
C1, C2, C3–C8, C10, C13–C15, C18, C19 (3.3V/3.3VA decoupling) · C11, C12 (STM32 VCAP, ~1.2 V) · C16, C17 (crystal load) · C27 (DRV8313 V3P3, 3.3 V)

## Non-capacitor voltage check (same audit)
D1/D4 (SS34) 40 V ✅ for any pack up to 6S · JST-XH J2/J7 rated 250 V ✅ · SY8201 27 V max in ✅ · DRV8313 60 V max ✅ · L1: check **saturation current** > buck peak current, voltage irrelevant.

## Notes
1. **Dielectric: X5R/X7R only.** Never Y5V/Z5U on any rail; on VBAT it's a safety issue, not a quality one.
2. **C25 is the hard one.** 47 µF MLCCs at ≥25 V in 1210 are rare/expensive, and 47 µF tantalum on a battery rail is not recommended. Practical options: 2 × 22 µF/25 V X5R 1210, or a 47 µF **polymer aluminum** cap (e.g., Panasonic SP-Cap, ≥25 V for 3S / ≥35 V for 4S) — footprint may need changing, so decide before layout freeze.
3. **DC-bias derating:** a "10 µF/25 V" 0805 delivers roughly half its capacitance at 12–16 V bias. C24/C20 exist to sharpen the buck input loop — prefer 1210 size or 2 × parallel parts so the *effective* capacitance stays ≥ 10 µF.
4. If a 6S pack is ever considered instead: C23/C26 must become 50 V (they already are in this table), C24/C25/C20 ≥ 35 V, and the SY8201's 27 V ceiling leaves only ~2 V margin at 25.2 V full charge — re-check before flying.
