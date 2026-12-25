# Third-party notices

This file lists the third-party designs and data that are used in this
repository, and what is not covered by the copyright notice in the
[README](README.md#license).

- [Mechanical data](#mechanical-data)
- [Electrical data](#electrical-data)

# Mechanical data

## OpenIntArm (open_int_arm_hardware)

- Source: https://github.com/sbintuitions/open_int_arm_hardware
- Copyright 2025 Enactic, Inc.
- Copyright 2026 SB Intuitions Corp.
- License: CERN-OHL-S-2.0 (see [LICENSE](LICENSE))
- OpenIntArm is a derivative of OpenArm by Enactic, Inc.
- Used in:
  - `mechanical/orion_v1.stp`: the arms and grippers (`open_int_arm_left`,
    `open_int_arm_right`), the head camera Gemini 335L (`gemini_335l`) and its
    mount (`int_camera_mount`)
  - `mechanical/bom/`: the images and data in the sections "Parts from
    open_int_arm_hardware", and the image of the Gemini 335L
  - `manual/images/` and `images/`: figures that show the arms, the head
    camera or its mount
- Changes: modified by SoftBank Corp. on 2026-12-24. The arms and grippers are
  mounted on the pedestal of ORION instead of the pedestal of OpenIntArm, and
  the head camera and its mount on the head of ORION.
  See Part 1 of [CHANGES.txt](CHANGES.txt) for details.
- Record of changes from OpenArm: a verbatim copy of `CHANGES.txt` of
  open_int_arm_hardware is in Part 2 of [CHANGES.txt](CHANGES.txt). The
  original data is in the repository above.

This project is not affiliated with or endorsed by Enactic, Inc.

## TidyBot++ caster module

- Source: https://tidybot2.github.io/docs/
- The 3D data of TidyBot++ is **not** included in this repository. The caster
  modules in `mechanical/orion_v1.stp` and in the figures are simplified models
  made for this project. The BOM links to the original data.

## Off-the-shelf parts

The off-the-shelf parts in `mechanical/orion_v1.stp` are simplified models made
for this project. No 3D model files from the manufacturers are included.

# Electrical data

The KiCad files in `electrical/boards/` contain symbols and footprints that came from
outside libraries. They are stored inside the `.kicad_sch` and `.kicad_pcb`
files as part of the board design. The original library files are **not**
included in this repository and are not redistributed here as libraries.

## KiCad standard libraries

- Source: KiCad symbol, footprint and 3D model libraries – https://gitlab.com/kicad/libraries
- License: CC-BY-SA 4.0 with an exception for designs that use the library
  data (see https://www.kicad.org/libraries/license/)
- Used in: all boards (passives, connectors, diodes, LEDs, mounting holes,
  KiCad logo, and others). The 3D models are referenced through
  `${KICAD10_3DMODEL_DIR}` and are used in the `<board>.stp` files.

## Digi-Key KiCad Library

- Source: https://github.com/Digi-Key/digikey-kicad-library
- License: CC-BY-SA 4.0 with an exception for designs that use the library
  data (see the `LICENSE.md` of that repository)
- Used in:

| Board | Item | Name |
|---|---|---|
| battery_controller | Symbol | `dk_Signal-Relays-Up-to-2-Amps:G5V-1-DC12` (RLY1) |
| battery_controller | Footprint | `digikey-footprints:Relay_THT_G5V-1` (RLY1) |
| linear_actuator | Symbol | `dk_Rectangular-Connectors-Headers-Male-Pins:B2B-XH-A_LF__SN_` / `B4B-XH-A_LF__SN_` (J1–J4) |

## SnapEDA (SnapMagic)

- Source: SnapEDA / SnapMagic – https://www.snapeda.com/
- License: CC BY-SA 4.0 with the "Design Exception 1.0" (see sections 4.1 and
  4.2 of the [SnapMagic Terms of Use](https://www.snapeda.com/about/terms/)).
  The exception allows board designs that combine the design files with other
  circuit elements to be shared under terms of your choice, without
  attribution. Files shared publicly may not contain more than 10 SnapMagic
  design files at any one location without written permission from SnapMagic
  (section 5.1(g)). This repository uses only the items in the table below.
- Used in:

| Board | Item | Name |
|---|---|---|
| high_current_relay | Symbol, footprint | Omron G7EB-1A DC24 (`G7EB-1AD_C24`, `RELAY_G7EB-1AD_C24`) (K1) |
| battery_controller | Footprint | Murata LQH5BPN3R3N38L (`IND_LQH5BPN3R3N38L`) (L1, L2) |

The SnapEDA data, including the SnapEDA properties, is kept as it was.

## Symbols and footprints made for this project

These items were made for this project and are licensed under CERN-OHL-S v2
together with the rest of this repository.

| Board | Item | Name |
|---|---|---|
| charge_transfer_delay_relay, high_current_relay | Footprint | AMASS XT90 female (`AMASS_XT90-F`) (J10 / J2) |
| charge_transfer_delay_relay, low_current_relay | Symbol, footprint | Omron G4A-1A-PE DC24 (`ORION:G4A-1A-PE_DC24`, `ORION:Relay_Omron_G4A-1A-PE`) (K1, K2), drawn from the Omron datasheet (Cat. No. J056-E1) |

## 3D models made for this project

The files in `electrical/boards/<board>/3d_models/` (`*_simplified.stp`) are simple box models
made for this project from datasheet dimensions (the AMASS XT90 model
uses the footprint outline and a measured height). They are licensed under
CERN-OHL-S v2 together with the rest of this repository. No 3D model files from
part makers are included or used.
