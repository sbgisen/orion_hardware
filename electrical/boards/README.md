# ORION electrical boards

This folder holds the design data for the seven custom printed circuit boards
used in the ORION robot. Each board has its KiCad project, Gerber files and a
simplified 3D model for mechanical integration.

- License: **CERN-OHL-S v2** (see [License](#license))
- Copyright SoftBank Corp. 2026
- Board revision: see the table below. The revision is printed on the back
  silkscreen and in the title block of each schematic and board.

This is **version 1.0**: the boards that are built into ORION and tested on the
robot. The circuit, copper and drill data are the same as the boards that were
ordered, and the BOM lists the parts that were used. Some of these parts are
discontinued or not recommended for new designs (see "Parts" below). Version
1.1 replaces them, but it has not been built and tested yet.

## Boards

| Folder | Board | Rev | Function |
|---|---|---|---|
| `battery_controller/` | Battery Controller Board | 1.0 | Battery status / enable logic, isolated DC-DC, status outputs |
| `charge_transfer_delay_relay/` | Charge Transfer Delay Board | 1.0 | Switches the main supply between battery and charger through relays |
| `high_current_relay/` | High Current Relay Board | 1.0 | Relay-switched high-current power distribution |
| `led_indicator/` | LED Indicator Board | 1.0 | Battery / error status LEDs |
| `linear_actuator/` | Linear Actuator Board | 1.0 | Arduino Nano based stepper driver interface |
| `low_current_relay/` | Low Current Relay Board | 1.0 | Relay-switched low-current power distribution |
| `switch_connector/` | Switch Connector Board | 1.0 | Connection board for the power and emergency switches |

## Files in each board folder

| File | Contents |
|---|---|
| `<board>.kicad_pro` / `.kicad_sch` / `.kicad_pcb` | KiCad project, schematic and board |
| `3d_models/` | Simplified 3D models (boxes) made for this project, used by the board (only where needed) |
| `<board>.stp` | 3D assembly of the board with its parts, for mechanical CAD |
| `<board>_gerber.zip` | Gerber files (copper, solder mask, paste, silkscreen, board outline) and Excellon drill files (PTH / NPTH) |

The bills of materials are in [`bom/`](../bom/README.md#circuit-boards) (`<board>_bom.csv`).

## Opening the projects

- Tool: **KiCad 10.0**. Older versions cannot open them.
- Open `<board>/<board>.kicad_pro` in KiCad.
- No extra libraries are needed. All symbols and footprints are stored inside
  the `.kicad_sch` and `.kicad_pcb` files. Some of them came from libraries that
  are not shipped here (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)). For this reason the
  library checks ("library not found" / "differs from library") are turned off
  in each project's ERC and DRC settings.
- One ERC error in `battery_controller` is excluded, with the reason stored in
  the project: the isolated DC-DC converters PS1 and PS2 share the output
  ground on purpose.
- The DRC of `high_current_relay` reports four clearance errors at K1. They
  come from four 0.01 mm wide arcs in the original relay footprint. The arcs
  lie completely inside the copper of pads 4_1 and 4_2, so they have no effect
  on the board. They were left as they are on the robot.
- 3D models from the KiCad standard library use `${KICAD10_3DMODEL_DIR}`.
  Install the KiCad 3D model library to see them. Project models use
  `${KIPRJMOD}/3d_models/`.

## 3D models are simplified

`<board>.stp` is meant for fit and interference checks in mechanical CAD. It is
not an accurate picture of every part.

## Building the boards

The boards are meant to be soldered by hand. Upload `<board>_gerber.zip` to
the board maker and choose these options. They are the options of the boards
on the robot, except that some of those had HASL with lead.

| Option | Value |
|---|---|
| Layers | 2 |
| Material | FR-4 (TG135 or higher) |
| Board thickness | 1.6 mm |
| Outer copper | 1 oz; **2 oz for `high_current_relay`** |
| Surface finish | Lead-free HASL |
| Solder mask / silkscreen | Green / white |
| Vias | Tented (covered with solder mask) |
| Smallest drill | 0.3 mm |

### Parts

These parts are discontinued or not recommended for new designs. Version 1.1
replaces them. Check that you can get them before you order the boards.

| Board | Ref. | Part in version 1.0 | Status | Version 1.1 |
|---|---|---|---|---|
| `charge_transfer_delay_relay`, `low_current_relay` | K1, K2 | Omron G4A-1A-PE DC24 | Discontinued (31 March 2026) | Omron G5PZ-1A-E DC24. **Different pin layout: it does not fit the version 1.0 boards** |
| `charge_transfer_delay_relay` | D2, D3 | ROHM RRD20TJ10SGC9 | Not recommended for new designs | Vishay VS-20ETS12FP-M3 |
| `battery_controller` | Q1 | ROHM RUC002N05T116 | Not recommended for new designs | Diodes DMN62D0U-7 |
| `battery_controller` | U3 | ROHM BD7LS04G-CTL | Not recommended for new designs | ROHM BD7LS04ZG-CTL |

## License

Copyright SoftBank Corp. 2026

Unless noted otherwise in [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md), all
files in this folder and its subfolders, including the Gerber and STEP
files, are licensed under the CERN Open Hardware Licence Version 2 - Strongly
Reciprocal (`SPDX-License-Identifier: CERN-OHL-S-2.0`). See [LICENSE](../../LICENSE)
for the full text.

## Disclaimer

This design is provided "as is", without any warranty, as described in
section 6 of the CERN-OHL-S v2. The boards switch high currents from
batteries. Check the design, the ratings and the safety of your own build
before you use it. Use it at your own risk.
