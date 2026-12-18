# U3 — LSM6DSR (6-Axis IMU)

**Part:** ST LSM6DSR, LGA-14, 0.5 mm pitch · **Bus:** SPI1 to U1 · **Note:** NOT an MPU6050 (that's InvenSense/I2C). Schematic symbol lib-name still says "LSM6DS3"; the Value field was corrected to LSM6DSR on 2026-09-28. Pin-compatible across LSM6DS3/DSR/DSL.

## Purpose
Attitude sensor: 3-axis accel + 3-axis gyro. Feeds the STM32 pitch/roll/yaw rates for the gimbal stabilization loop.

## How it operates on this board
- **SPI1:** SCK (13), MOSI (14), MISO (1) to U1 PA5/PA7/PA6; chip select IMU_CS (12) to U1 PA4 (pull-up on U1 side not present on board — firmware must manage CS idle-high).
- **Power:** VDD pins 5/8 → +3.3 V; GND 2/3/6/7. INT1 (4) and INT2 (9) deliberately unconnected — usable later for data-ready interrupts / wake-on-motion. Pins 10/11 (Aux SPI OCS/SDO) left floating per ST datasheet — **do not ground them** (see docs/03 §4).
- **Decoupling:** C18 100 nF + C19 100 nF within 3–4 mm; analog rail C14 1 µF nearby. Placement verified good.
- **No clock output used**; accel/gyro ODR set by firmware over SPI.

## Firmware essentials
SPI mode 3 (CPOL=1, CPHA=1), max 10 MHz on the high-performance bus. WHO_AM_I (0x0F) reads 0x6B on the LSM6DSR (0x6A on DS3 — a quick silicon check after the Value-field correction).

## Datasheet absolutes
VDD −0.3…3.6 V · down to 1.71 V operating · ±2/4/8/16 g, ±125/245/500/1000/2000/4000 dps ranges · ODR to 6.66 kHz.
