# ORION Hardware

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue.svg)](LICENSE)

[Japanese](README_ja.md)

Hardware design data of **ORION** (**O**mnidirectional **R**obot for **I**ntelligent **O**bject Manipulatio**N**), a mobile manipulator: 3D data, circuit boards, wiring harness, bills of materials, and assembly and wiring manuals.

<img src="images/orion_v1.png" alt="ORION" width="800">

- **Base**: four swerve modules of [TidyBot++](https://tidybot2.github.io/docs/), battery, computer and power electronics
- **Torso**: linear actuator that moves the arms and the head up and down
- **Arms**: two [OpenIntArm](https://github.com/sbintuitions/open_int_arm_hardware) arms with grippers

This repository contains hardware data only. It does not include software.

## Specifications

| Item | Specification |
|---|---|
| Height | 1215 mm |
| Base (W x D x H) | 569 x 593 x 308 mm |
| Degrees of freedom | 20: grippers 2, base 3 (omnidirectional), torso 1, arms 7 x 2 |
| Drive | Four swerve modules, two Kraken X60 motors each |
| Torso stroke | 785 mm |
| Computer | AMD Ryzen 7 7735HS |
| Cameras | Head: Orbbec Gemini 335L. Hands: Intel RealSense D405 x 2 |
| LiDAR | 3D: Livox MID-360S. 2D: LDROBOT LD06_LD x 2 |
| IMU | N100 |
| Battery | Toshiba SCiB SIP24-23 |
| Operating time | About 5 h |
| Charging input | 32 V DC |
| Network | Wi-Fi router GL-BE3600 |

The dimensions are taken from [`orion_v1.stp`](mechanical/orion_v1.stp), with the height measured from the floor.

## Contents

| Path | Contents |
|---|---|
| [`manual/`](manual/) | Assembly manual and wiring manual (English, Japanese) |
| [`mechanical/`](mechanical/README.md) | 3D data of the whole robot, data of the parts to fabricate, mechanical BOM (including the devices) |
| [`electrical/`](electrical/README.md) | Overall wiring diagram, seven circuit boards, wiring harness, electrical BOM. The current version includes parts that are discontinued (EOL) or not recommended for new designs ([list](electrical/boards/README.md#parts)), and an update is planned |

## How to build

1. **Get the parts.** See [Bills of materials](#bills-of-materials).
2. **Build the boards.** See [`electrical/boards/`](electrical/boards/README.md).
3. **Make the cables.** See [`electrical/harness/`](electrical/harness/README.md).
4. **Build the arms.** Follow the manual of [open_int_arm_hardware](https://github.com/sbintuitions/open_int_arm_hardware).
5. **Assemble and wire the robot.** Follow the [assembly manual](manual/assembly_manual_en.md). It tells you when to go to the [wiring manual](manual/wiring_manual_en.md).
6. **Turn on the power.** Follow [Power on](manual/wiring_manual_en.md#3-power-on) in the wiring manual.

## Bills of materials

| What you need | BOM | Data |
|---|---|---|
| Mechanical parts to fabricate | [Base](mechanical/bom/base_manufacturing.md), [Torso](mechanical/bom/torso_manufacturing.md), [Arm](mechanical/bom/arm_manufacturing.md) | [`mechanical/parts/`](mechanical/parts/) |
| Mechanical parts to buy, devices | [Base](mechanical/bom/base_off_the_shelf.md), [Torso](mechanical/bom/torso_off_the_shelf.md), [Arm](mechanical/bom/arm_off_the_shelf.md) | - |
| Circuit boards | [Circuit boards](electrical/bom/README.md#circuit-boards) | `<board>_gerber.zip` in [`electrical/boards/<board>/`](electrical/boards/) |
| Custom harnesses | [harness_custom.md](electrical/bom/harness_custom.md) | [`electrical/harness/drawings/`](electrical/harness/drawings/README.md) |
| Off-the-shelf cables, additional parts | [harness_off_the_shelf.md](electrical/bom/harness_off_the_shelf.md) | - |

## Safety

> [!WARNING]
> ORION has a 24 V lithium-ion battery (22 Ah) and carries high currents. A short circuit or a wrong connection can cause fire, burns or damage.

- Do not connect the battery or the charger until the wiring manual tells you to.
- Set the output of the charger to 32 V before you connect it, as described in the wiring manual.
- Check that the emergency stop works before you operate the robot, and keep people and objects away from the arms and the base.

## License

Copyright SoftBank Corp. 2026

Unless noted otherwise in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), this design is licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (`SPDX-License-Identifier: CERN-OHL-S-2.0`). See [LICENSE](LICENSE) for the full text.

[CHANGES.txt](CHANGES.txt) records the changes made to the designs that ORION is based on.

Source location: https://github.com/sbgisen/orion_hardware

Product and company names belong to their owners and are used only to identify the parts. This project is not affiliated with or endorsed by them.

## Disclaimer

This design is provided "as is", without any warranty, as described in section 6 of the CERN-OHL-S v2. Check the design, the ratings and the safety of your own build before you use it. Use it at your own risk.
