# parts/ — Per-Component Reference Files

One file per important IC/connector, extracted from the board files and datasheets. Consult these before answering questions about any major part — they carry the as-built wiring, the gotchas, and the firmware duties.

| File | Ref | What it is |
|------|-----|------------|
| `U1_STM32F405.md` | U1 | 168 MHz Cortex-M4F MCU — stabilization loop, PWM, SPI, USB, 3 UARTs |
| `U3_LSM6DSR.md` | U3 | 6-axis IMU on SPI1 (NOT an MPU6050; Value field corrected from LSM6DS3) |
| `U4_DRV8313.md` | U4 | 3-phase motor driver — VM=VBAT, no current limit, needs ≥3S pack |
| `U5_SY8201.md` | U5 | Battery→5V buck, 4.5–27 V in, FB divider R9/R10 → ~5.14 V |
| `U2_AZ1117.md` | U2 | 5V→3.3V LDO; feeds digital +3.3V and filtered +3.3VA |
| `J1_USBC.md` | J1 | USB-C: power ORing via D1 + full-speed device port, CC sink config |

Companion docs in `docs/`: project overview (00), power architecture (01), motor thermal (02), DRC findings (03), post-doc review (04), capacitor voltage ratings (05).
