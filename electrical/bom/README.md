# Electrical BOM

| What | BOM | Data |
|---|---|---|
| Circuit boards | `<board>_bom.csv`, see [Circuit boards](#circuit-boards) | [Boards folder](../boards/README.md) |
| Custom harnesses, with their connectors, terminals and wires | [harness_custom.md](harness_custom.md) | [Drawings](../harness/drawings/README.md) |
| Off-the-shelf cables, additional parts | [harness_off_the_shelf.md](harness_off_the_shelf.md) | - |
| Devices (battery, DC-DC converters, PC, sensors, motors, switches and others) | [Base](../../mechanical/bom/base_off_the_shelf.md), [Torso](../../mechanical/bom/torso_off_the_shelf.md), [Arm](../../mechanical/bom/arm_off_the_shelf.md) in the mechanical BOM | - |

The devices are in the [mechanical BOM](../../mechanical/bom/README.md), because they are parts of the 3D assembly.

## Circuit boards

One robot needs one of each board. The quantities in the files are for one board.

| Board | BOM |
|---|---|
| Battery Controller Board | [battery_controller_bom.csv](battery_controller_bom.csv) |
| Charge Transfer Delay Board | [charge_transfer_delay_relay_bom.csv](charge_transfer_delay_relay_bom.csv) |
| High Current Relay Board | [high_current_relay_bom.csv](high_current_relay_bom.csv) |
| LED Indicator Board | [led_indicator_bom.csv](led_indicator_bom.csv) |
| Linear Actuator Board | [linear_actuator_bom.csv](linear_actuator_bom.csv) |
| Low Current Relay Board | [low_current_relay_bom.csv](low_current_relay_bom.csv) |
| Switch Connector Board | [switch_connector_bom.csv](switch_connector_bom.csv) |

Each file has one line per part type. Its columns:

| Column | Contents |
|---|---|
| `Designator` | Reference designators, the same as in the KiCad files (except `linear_actuator` A1-1, A1-2: the two pin sockets that hold the Arduino Nano) |
| `Qty` | Number of parts per board |
| `Comment` | Short description: part type, value and main ratings |
| `Manufacturer` | Manufacturer of the part |
| `MPN` | Manufacturer part number |
| `Footprint` | KiCad footprint name |

Order the parts by `Manufacturer` and `MPN`. `-` means that no
manufacturer or part number is recorded; choose a part that fits `Comment`
and `Footprint`.

Some parts are discontinued or need attention. See [Parts](../boards/README.md#parts) in the README of the boards before you order.

## License

Copyright SoftBank Corp. 2026

All files in this folder are licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (`SPDX-License-Identifier: CERN-OHL-S-2.0`). See [LICENSE](../../LICENSE) for the full text.
Product and company names belong to their owners and are used only to identify the parts.

## Disclaimer

This design is provided "as is", without any warranty, as described in section 6 of the CERN-OHL-S v2. Use it at your own risk.
