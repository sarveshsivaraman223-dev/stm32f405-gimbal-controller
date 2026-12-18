# STM32F405 Gimbal Controller

Single-axis 3-phase gimbal controller PCB, designed in KiCad 9. It carries one DRV8313 motor driver and one 3-pin motor connector, so it drives one 3-phase gimbal motor.

Portfolio page: https://sarveshsivaraman223-dev.github.io/projects/drone-gimbal-controller.html

## Board facts

| Item | Value |
| --- | --- |
| Board size | 87.0 × 68.9 mm |
| Layers | 2 |
| Footprints | 64 |
| Track segments | 496 |
| Vias | 84 |
| Pads | 292 |
| DRC | 0 errors, 0 warnings (2026-09-28) |
| ERC | 0 errors (2026-09-28) |

## Main parts

| Ref | Part | Function |
| --- | --- | --- |
| U1 | STM32F405RGT6 | Main MCU |
| U3 | LSM6DSR | 6-axis IMU |
| U4 | DRV8313PWPR | 3-phase motor driver |
| U5 | SY8201ABC | 5 V buck regulator (VBAT to 5 V) |
| U2 | AZ1117CH2-3.3 | 3.3 V LDO (5 V to 3.3 V) |
| J1 | USB-C receptacle | Power and programming |
| Y1 | 16 MHz crystal | Clock source |

Power input is a 3S or 4S battery (11.1 V or 14.8 V nominal). 2S is not allowed because it is below the DRV8313 UVLO.

## Contents

| Path | What it is |
| --- | --- |
| `STM32F405RGT6 DRONE PCB.kicad_pro` | KiCad project file |
| `STM32F405RGT6 DRONE PCB.kicad_sch` | Schematic |
| `STM32F405RGT6 DRONE PCB.kicad_pcb` | PCB layout |
| `STM32F405RGT6 DRONE PCB.kicad_dru` | Custom design rules |
| `docs/` | Design notes: power architecture, thermal design, DRC findings, design review, capacitor voltage ratings |
| `parts/` | Per-part notes for U1 to U5 and J1 |

## Open items

- Capacitor voltage ratings are not recorded in the project files. Confirm them at BOM time.
- No reverse-polarity or TVS protection on the battery input.
- No hardware current limit on the DRV8313.
- The U3 symbol value field reads LSM6DS3. The part is LSM6DSR. Fix the value before assembly.
