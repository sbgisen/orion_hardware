# Electrical data

| Path | Contents |
|---|---|
| [`orion_wiring_diagram.drawio.svg`](orion_wiring_diagram.drawio.svg) | Overall wiring diagram. It can be opened and edited in draw.io |
| [`boards/`](boards/README.md) | KiCad projects, Gerber files and 3D data of the seven circuit boards (Rev 1.0) |
| [`harness/`](harness/README.md) | List, drawings and detailed wiring diagram of all cables |
| [`bom/`](bom/README.md) | Bills of materials of the boards, the custom harnesses, and the off-the-shelf cables and additional parts |

The devices (battery, DC-DC converters, PC, sensors and others) are in the mechanical BOM: [Base](../mechanical/bom/base_off_the_shelf.md), [Torso](../mechanical/bom/torso_off_the_shelf.md), [Arm](../mechanical/bom/arm_off_the_shelf.md).

The order of the wiring work is in the [wiring manual](../manual/wiring_manual_en.md) ([Japanese](../manual/wiring_manual_ja.md)).

![Overall wiring diagram](orion_wiring_diagram.drawio.svg)

## License

CERN-OHL-S v2. See the [license section](../README.md#license) and [THIRD_PARTY_NOTICES.md](../THIRD_PARTY_NOTICES.md).

The cables and boards carry high currents from batteries. Check the design, the ratings and the safety of your own build before you use it.
