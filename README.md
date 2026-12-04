## Vlinder FC AIO — Custom 4-Layer Ornithopter Flight Controller

![Status](https://img.shields.io/badge/Status-PCB%20Manufactured%20%7C%20Bring--up%20Next-blue)

A compact, custom-designed 4-layer All-In-One (AIO) Flight Controller PCB built specifically for a 1S-powered RC ornithopter ("RC Vlinder"), integrating flight control, inertial sensing, receiver telemetry, and high-current servo power regulation on a single board.

![PCB 3D Top View](images/pcb_top_3d.png)

## Key Specifications & Architecture
- **Microcontroller:** STM32-series MCU with USB-C interface and dedicated ESD protection
- **Sensors:** Onboard IMU (accelerometer/gyroscope) over SPI
- **Radio Link:** Integrated ExpressLRS (ELRS) receiver stage
- **Power Architecture:** 1S LiPo/LiHV input with dedicated voltage regulators separating noisy servo rails from clean analog/digital logic rails
- **Actuation:** PWM outputs tailored for dual high-voltage micro servos

## Design Highlights
- **4-Layer Stackup:** Dedicated ground and power planes to minimize ground bounce from rapid flapping-wing servo current spikes and keep RF/IMU signals clean.
- **Serviceability & Debugging:** Exposed test points for power rails, SWD programming, and UART telemetry.
- **Schematics & Documentation:** Full schematic available as PDF in [`docs/VlinderAIO_Schematic.pdf`](docs/VlinderAIO_Schematic.pdf). 

## Hardware Bring-Up & Verification Plan
- [ ] Visual inspection & short-circuit check across all power rails
- [ ] Current-limited power-on test (verifying 3.3V and servo rail regulation under no-load)
- [ ] USB-C enumeration & SWD firmware flashing
- [ ] IMU SPI communication & noise floor verification
- [ ] ELRS link binding & servo PWM response under load
