# Harness

All cables in ORION (custom harnesses, board-to-board cables and off-the-shelf cables) are listed in one file, `harness.csv`.
This list is for the **version 1.0** boards in the [boards folder](../boards/) (Rev 1.0).
It gives the specification of each cable: connectors, pins, wire gauge, color and length. How to get the cables is up to you: make the custom harnesses yourself, or have them made by a cable-assembly service of your choice with the drawings in [`drawings/`](drawings/).
Notes for assembling some of the cables: [modification_manual_en.md](modification_manual_en.md) (English), [modification_manual_ja.md](modification_manual_ja.md) (Japanese).
The order of the wiring work: [wiring_manual_en.md](../../manual/wiring_manual_en.md) (English), [wiring_manual_ja.md](../../manual/wiring_manual_ja.md) (Japanese).

| File | Content |
|---|---|
| `harness.csv` | Harness list |
| `drawings/` | Drawings of the custom harnesses (one PDF per cable type) |
| `wiring_detail.drawio.svg` | Detailed wiring diagram, grouped by system (supply, high-current, low-current, computer) and unit: every cable is a line labelled with its `cable_id` (cables of the same kind share a thick line); the Cable details panel shows the connectors, AWG, length and pins of each cable |
| `terminal_block.drawio.svg` | Pole assignment of the 12 V terminal block |
| `modification_manual_en.md`, `modification_manual_ja.md` | Assembly notes for the modified cables and for some custom harnesses (English, Japanese) |

The BOMs of the cables are in [`bom/`](../bom/README.md): [harness_custom.md](../bom/harness_custom.md) (custom harnesses, with the total of their connectors, terminals and wires) and [harness_off_the_shelf.md](../bom/harness_off_the_shelf.md) (off-the-shelf cables and additional parts, with example products).

## Rules

- **One row = one wire.** A 2-wire cable has 2 rows.
- **One `cable_id` = one physical cable** (quantity 1). Cables that are built the same way have separate IDs (e.g. `pw_swerve_1` ... `pw_swerve_8`).
- Every row of a cable has the same `cable_id`, and no cell is left empty: a value that does not apply is written `-`. Rows of one cable are kept together, and the file is sorted by `cable_id` (natural order: `5v_...` before `12v_...`).
- Off-the-shelf cables (`cots`) are one row per cable. `signal` tells what the cable carries (`USB`, `ETH`, ...); pins and AWG are `-`.
- A branched (Y) cable has rows with different `from_device` / `to_device` under one `cable_id` (e.g. `3d_lidar`).
- ASCII only, UTF-8, LF line endings.

## Columns

| Column | Content | Example |
|---|---|---|
| `cable_id` | Cable ID. Lowercase ASCII snake_case | `pw_swerve_1` |
| `category` | `custom`: custom harness / `cots`: off-the-shelf cable / `modified_cots`: off-the-shelf cable modified by the builder | `custom` |
| `signal` | Signal name. Power is `VCC` / `GND`. Board signals use the KiCad net name of the board | `CANH` |
| `from_device` / `to_device` | Device or board the end connects to (see [Devices](#devices)). `<board>.<ref>` with the KiCad reference (`J1`, ...) for boards, `<device>.<port>` for other devices when needed. `cable:<cable_id>` when the end mates with another cable | `battery_controller.J3`, `cable:pw_arm_left` |
| `from_conn` / `to_conn` | Connector series and pin count on the cable side, without gender (see [Connectors](#connectors)) | `JST-XH-4P`, `XT60` |
| `from_gender` / `to_gender` | Gender of the **contacts** of the cable-side connector: `M` (pin) / `F` (socket). `-` for `BARE-WIRE`, fork terminals and connectors without gender (`TC5.5-15-ST-C`) | `F` |
| `from_pin` / `to_pin` | Pin number of the connector. For `BARE-WIRE` ends screwed or soldered to a device, the terminal number printed on the device, or the function of the terminal (e.g. `LED+`). `-` for `cots`, for the commercial end of `modified_cots`, and for `BARE-WIRE` ends without a terminal number | `1` |
| `awg` | Wire gauge [AWG]. `-` for `cots`, and for `modified_cots` wires that come with the commercial cable | `22` |
| `color` | Wire insulation color. `-` when any color will do (off-the-shelf cable) | `red` |
| `length_mm` | Cable length [mm] from connector end face to connector end face (for `BARE-WIRE` and terminals, to the end of the wire / terminal). For `modified_cots`, the finished length including the commercial cable. Tolerance +10 / -0 mm | `350` |
| `notes` | Instructions for the assembler or purchase info, on the first row of the cable only (`-` on the other rows and when there is nothing to note) | `twist` |

## Connectors

Cable-side parts for each `*_conn` value. Board-side parts are in the KiCad projects.

| `*_conn` | Gender | Housing | Contact | Mates with |
|---|---|---|---|---|
| `JST-XH-<n>P` | F | JST `XHP-<n>` | JST `SXH-001T-P0.6` (AWG 28-22) | JST `B<n>B-XH-A` / `S<n>B-XH-A-1` on the boards |
| `JST-SM-<n>P` | F | JST `SMP-0<n>V-BC` | JST `SHF-001T-0.8BS` | device-side SM receptacle |
| `JST-SM-<n>P` | M | JST `SMR-0<n>V-B` | JST `SYM-001T-P0.6` | device-side SM plug |
| `JST-JWPF-6P` | M | JST `06T-JWPF-VSLE-D` | JST `SWPT-001T-P025` | battery connector `batt_d0` |
| `JST-JWPF-8P` | M | JST `08T-JWPF-VSLE-D` | JST `SWPT-001T-P025` | battery connector `batt_in` |
| `MOLEX-MINIFIT-SR-2P` | F | Molex Mini-Fit Sr. `42816-0212` | Molex `42815-0012` (AWG 12-10) | Molex `42820-2223` header (`charge_transfer_delay_relay.J5`) and `42818-0212` (`batt_terminal`) |
| `MOLEX-MINIFIT-SR-2P` | M | Molex Mini-Fit Sr. `42818-0212` | Molex `42817-0012` (AWG 12-10) | Molex `42816-0212` (`batt_pw`) |
| `XT60` | M / F | AMASS `XT60H-M` / `XT60H-F` | `-` | AMASS XT60 |
| `XT90` | M | AMASS `XT90H-M` | `-` | AMASS `XT90H-F` (`charge_transfer_delay_relay.J10` and `high_current_relay.J2`) |
| `XT90` | F | AMASS `XT90H-F` | `-` | AMASS `XT90H-M` on the swerve motors (Kraken) |
| `XT30(2+2)-F.G.B` | F | AMASS `XT30(2+2)-F.G.B` | `-` | OpenArm 1.0 hub board |
| `TC5.5-15-ST-C` | `-` | Nichifu `TC5.5-15ST-C` pin terminal | `-` | screw terminal of the charging inlet `NL4MP-ST` |
| `5.5-4Y` / `1.25-4Y` | `-` | JIS fork terminal, M4: JST `V5.5-S4A(LF).K` / JST `1.25-YS4A` | `-` | terminal block, EMI filter |
| `PM-T65W` | F | Panasonic `CN-14A` connector cable (comes with the cable) | `-` | Panasonic `PM-T65W` |
| `R5.5-6` | `-` | ring terminal, M6, AWG 12-10: Nichifu `R5.5-6` | `-` | output terminals of the battery (M6 bolts, 5.0-6.8 N·m) |
| `DC-5.5x2.1` | M | DC barrel plug, OD 5.5 mm / ID 2.1 mm / barrel length 9.5 mm | `-` | PC DC input (center positive) |
| `USB-C` (power only, `5v_dc_output`) | M | USB-C plug, VBUS/GND only, e.g. https://amzn.asia/d/0iKJ0CTS | `-` | router |
| `ZH-4P` | F | comes with the LD06 cable kit (1.5 mm pitch; `1` Tx, `2` PWM, `3` GND, `4` 5 V) | `-` | LD06_LD and its USB-serial converter module |
| `M12-A-12P` | F | comes with the commercial MID-360S cable | `-` | Livox MID-360S |

## 12 V terminal block

The 12 poles are split into GND 1 / VCC 1 / GND 2 / VCC 2, three poles each, joined by short bars.
Each DC-DC converter feeds the motors and encoders of two swerve modules, and the VCC and GND wires of one cable always go to the same converter.

![Pole assignment of the 12 V terminal block](terminal_block.drawio.svg)

## Unused board connectors

These board connectors have no cable in ORION and are left open.

| Board | Connectors |
|---|---|
| `switch_connector` | J3, J4, J9, J10 (XT60) |
| `charge_transfer_delay_relay` | J1 (XT60) |
| `linear_actuator` | J2 (photo interrupter port; `photo` uses J3), J4 (5 V input) |
| `low_current_relay` | two of the XT60 outputs J3 / J5 / J6 / J7 / J8 |

## Devices

Device IDs used in `from_device` / `to_device`.

| Device ID | What it is |
|---|---|
| `battery_controller`, `charge_transfer_delay_relay`, `high_current_relay`, `low_current_relay`, `led_indicator`, `switch_connector`, `linear_actuator` | ORION boards. KiCad projects of the same name in the [boards folder](../boards/) (`linear_actuator` carries the Arduino that drives the torso) |
| `battery` | Main battery, Toshiba SCiB industrial Li-ion battery SIP24-23. The power terminals are M6 bolts; `batt_terminal` connects them to `batt_pw`. `batt_d0` / `batt_in` are its signal connectors |
| `charger_connector` | Charging inlet, Neutrik speakON `NL4MP-ST` (screw terminals marked `1+` / `2+` = VCC, `1-` / `2-` = GND; the cable ends are `TC5.5-15-ST-C` pin terminals). The charger, outside the robot, is a switching power supply `S-600-36` (rated 36 V, 600 W) with its output **adjusted to 32 V**. Do not connect it at 36 V: this exceeds the ratings of parts on the boards |
| `solar_charge_controller` | MPPT charge controller, EPEVER Tracer 2210AN. `pv` / `battery` / `load` are its screw terminals |
| `emi_filter` | EMI filter TDK-Lambda RSEN-2030 |
| `dcdc_19v_1`, `dcdc_19v_2` | 19 V 10 A DC-DC converter WG9-40S1915 (non-isolated). `_1` feeds the PC, `_2` the 3D LiDAR |
| `dcdc_12v_1`, `dcdc_12v_2` | 12 V 25 A DC-DC converter RC8-36S1225 (non-isolated), for the swerve drive |
| `dcdc_5v` | 5 V 10 A DC-DC converter WG8-60S0510 (non-isolated), for the router. Solder the capacitors, RC snubbers and Zener diode shown in the overall wiring diagram between VCC and GND of its input and output cables (mind the polarity) |
| `terminal_block` | M4 terminal block (PATLITE T20C12) distributing 12 V to the swerve drive (see [12 V terminal block](#12-v-terminal-block)) |
| `pc` | Mini PC NiPoGi_7735HS (sold as NiPoGi E3B, Ryzen 7 7735HS) |
| `router` | Wi-Fi router GL-BE3600 |
| `switching_hub` | Ethernet switch LAN-GIGAC503BK |
| `usb_hub_1`, `usb_hub_2` | USB hub Anker A7516 (cable attached to the hub, plugged into the PC). `_1` for the IMU and 2D LiDARs, `_2` for `usb2canfd` and the three USB isolators |
| `usb_isolator_1`, `usb_isolator_2`, `usb_isolator_3` | USB isolator ADuM3160 modules (USB-A male - USB-A female), plugged directly into `usb_hub_2`. `_1` for the RS485 cable to the MPPT (`lan_charger`), `_2` for `linear_actuator` (`usb_photointerrupter`), `_3` for `canivore` (`usb_swerve_can`) |
| `usb2canfd` | USB2CANFD-X2 (CAN FD interface for OpenIntArm). Port `can0` = right arm, `can1` = left arm |
| `canivore` | CANivore (CAN interface for the swerve drive) |
| `openarm_hub_board` | Hub board of Enactic OpenArm 1.0 (`arm_board` in the [mechanical BOM](../../mechanical/bom/arm_off_the_shelf.md)) |
| `swerve_motor`, `swerve_encoder` | Motors (Kraken) and encoder of a Tidybot++ swerve module. There are four modules with two motors each: module n uses `pw_encoder_<n>` and `pw_swerve_<2n-1>` / `pw_swerve_<2n>` (e.g. module 1: `pw_encoder_1`, `pw_swerve_1`, `pw_swerve_2`). The motors and encoders come with bare wires; the builder fits the mating connectors (`XT90H-M.G.Y`, `SMR-02V-B`, `SMP-02V-BC`). The CAN bus is a daisy chain: `canivore` - `swerve_can_4` - rear left - `swerve_can_3` - front left - `swerve_can_2` - rear right - `swerve_can_1` - front right - 120 ohm termination resistor. Positions of the numbers: [figure](../../manual/images/wiring/swerve_numbers.png) (red = motor, green = encoder; not the IDs used in the software) |
| `stepper_driver`, `stepper_motor` | Stepper driver DQ542MA and the torso linear actuator FSL80-C7L10-E800-BD-B60102-V2 |
| `photo_interrupter` | Panasonic PM-T65W (torso position sensor) |
| `mid360` | Livox MID-360S 3D LiDAR |
| `lidar_1`, `lidar_2` | LD06_LD 2D LiDAR |
| `lidar_controller_1`, `lidar_controller_2` | USB-serial converter module for the LD06_LD, from the LDROBOT LD06-PI Lidar Cable Kit (`83.010001`). `sig_lidar_<n>` from the same kit connects it to `lidar_<n>` |
| `imu` | IMU N100 |
| `hand_camera_1`, `hand_camera_2` | Intel RealSense D405 |
| `head_camera` | Orbbec Gemini 335L |
| `panel_mount_rj45` | Panel-mount RJ45 pass-through connector (any part), for `lan_panel` |
| `panel_mount_usb` | Panel-mount USB-C pass-through connector (any part), for `usb_panel` |
| `power_button` | 25 mm self-locking push switch with LED, 2NO2NC, 12-24 V. The LED terminals are marked `①` (`LED+`) and `⑧` (`LED-`). The contact terminals are two sets of `1` `2` `3` `4` with identical markings; `harness.csv` calls the sets `a` and `b` (`3a` / `4a` and `3b` / `4b`). Tell the sets apart with a multimeter before soldering. The markings may differ on other products |
| `emergency_stop_button` | Emergency stop switch IDEC `AB6E-3BV02PRM` (2NC, solder terminals). It has two contacts, both marked `1`-`2`; only one of them is used |

## License

Copyright SoftBank Corp. 2026

All files in this folder and its subfolders, including the drawings, are licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (`SPDX-License-Identifier: CERN-OHL-S-2.0`). See [LICENSE](../../LICENSE) for the full text.
Product and company names belong to their owners and are used only to identify the parts.

## Disclaimer

This design is provided "as is", without any warranty, as described in section 6 of the CERN-OHL-S v2. The cables carry high currents from batteries. Check the design, the ratings and the safety of your own build before you use it. Use it at your own risk.
