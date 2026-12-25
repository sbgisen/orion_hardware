# Wiring Manual

[Japanese](wiring_manual_ja.md)

This manual describes the wiring order of ORION.
Prepare the cables, then connect them where the [assembly manual](assembly_manual_en.md) tells you to, following the [detailed wiring diagram](../electrical/harness/wiring_detail.drawio.svg).

The unit names in the headings are the same as in the assembly manual.
Cables are identified by `cable_id`. For the destinations, connectors, pins and lengths, see the detailed wiring diagram and [harness.csv](../electrical/harness/harness.csv).

> [!WARNING]
> **Do not connect the battery or the charger until you reach [Power on](#3-power-on).**
> When you work on the wiring later, [disconnect the battery](#disconnecting-the-battery) first.

- [1. Prepare](#1-prepare)
- [2. Connect the cables](#2-connect-the-cables)
- [3. Power on](#3-power-on)

## 1. Prepare

1. Prepare the boards. See the [README of the boards](../electrical/boards/README.md).
2. Prepare the cables, and put a label with the `cable_id` on both ends.

   | Cables | See |
   |---|---|
   | Custom-made cables | [Drawings](../electrical/harness/drawings/), [BOM](../electrical/bom/harness_custom.md) |
   | Off-the-shelf cables | [Purchase list](../electrical/bom/harness_off_the_shelf.md) |
   | Off-the-shelf cables to be modified, and cables that need care when fitted | [Notes on modifying and assembling cables](../electrical/harness/modification_manual_en.md) |

3. The wires coming out of the devices are bare, so fit connectors to them. Match the pin numbers to the mating cable.
   Cover the solder joints of the XT60 and XT90 connectors with heat-shrink tubing, one piece per wire (see the [common notes](../electrical/harness/modification_manual_en.md#common-notes)).

   | Device | Connector | Mating cable |
   |---|---|---|
   | Inputs of the 5 DC-DC converters | XT60H-M | `5v_dc_input`, `12v_dc_input_1` to `2`, `19v_dc_1` to `2` |
   | Outputs of the 5 DC-DC converters | XT60H-F.G.Y | `5v_dc_output`, `12v_dc_output_1` to `2`, `19v_dc_to_pc`, `pw_3d_lidar` |
   | Power of the 8 swerve motors | XT90H-M.G.Y | `pw_swerve_1` to `8` |
   | Power of the 4 encoders | SMR-02V-B (pin 1: black GND, pin 2: red VCC) | `pw_encoder_1` to `4` |
   | CAN of the swerve motors and encoders | SMR-02V-B, SMP-02V-BC (see [Swerve numbers and CAN](#swerve-numbers-and-can)) | `swerve_can_1` to `4` |

4. Check the polarity of every cable and connector you made, and check for shorts, with a multimeter.

### Swerve numbers and CAN

This is the base seen from above (the top of the figure is the front of the robot). The red numbers are the motors and the green numbers are the encoders. They match the numbers in the `cable_id`.
For example, connect `pw_swerve_3` to red 3 and `pw_encoder_2` to green 2.

<img src="images/wiring/swerve_numbers.png" width="600">

| Module | Motors (red) | Encoder (green) |
|---|---|---|
| Front left | 1, 2 | 1 |
| Rear left | 3, 4 | 2 |
| Front right | 5, 6 | 3 |
| Rear right | 7, 8 | 4 |

> [!NOTE]
> These numbers are for wiring only. **They are not the IDs set in the software (CAN IDs).**

Connect the **CAN** bus in a single line from `canivore` to the termination resistor, in the following order. Do not branch it.

| Order | Module | Order inside the module | Cable to the next module |
|---|---|---|---|
| - | `canivore` | - | `swerve_can_4` |
| 1 | Rear left | Motor 4 → encoder 2 → motor 3 | `swerve_can_3` |
| 2 | Front left | Motor 2 → encoder 1 → motor 1 | `swerve_can_2` |
| 3 | Rear right | Motor 7 → encoder 4 → motor 8 | `swerve_can_1` |
| 4 | Front right | Motor 5 → encoder 3 → motor 6 | 120 ohm termination resistor |

Each motor and encoder has two green (CANL) and two yellow (CANH) CAN wires. Make two pairs of one green and one yellow wire. Use one pair as the input (the side closer to `canivore`) and the other as the output, and fit the following parts.

| Location | Part to fit | Contact | Qty |
|---|---|---|---|
| Inputs (8 motors, 4 encoders) | SMR-02V-B | SYM-001T-P0.6(N) | 12 |
| Outputs (all except motor 6) | SMP-02V-BC | SHF-001T-0.8BS | 11 |
| Output of motor 6 | 120 ohm termination resistor (between green and yellow; insulate the solder joints and the resistor leads) | - | 1 |

- Connector pins: 1 is green (CANL), 2 is yellow (CANH).
- Inside a module, plug each output connector directly into the input of the next device. Do this when you assemble the caster unit.
- The motor numbers and the termination resistor differ between the modules. Label each module, for example "front left", so that you mount it in the right position.
- The two ends of `swerve_can_1` to `3` have different connectors. Plug in the end that fits.

> [!WARNING]
> The encoder power (12 V) and the CAN inputs use the same type of connector. **Plugging `pw_encoder_1` to `4` into a CAN input may destroy the devices.**
> Label the power connectors "12V", and check the wire colors before you plug them in (power: red and black, CAN: green and yellow).

## 2. Connect the cables

After you have assembled each unit, connect the following cables.

### `base_electrical_panel_left`

- Power: `pw_high_current_relay`, `pw_emi_filter_in`, `pw_emi_filter_out`, `pw_batt_ctrl`, `pw_batt_ctrl_charger`, `pw_mppt_pv`, `pw_mppt_batt`, `pw_mppt_load`
- Signal: `sig_batt_en`, `sig_power_sw`, `sig_high_current_relay`, `sig_low_current_relay`

### `base_electrical_panel_left_2`

Solder `sig_estop` and `sig_power_button` to the terminals of the switches. See [notes 6 and 7](../electrical/harness/modification_manual_en.md).
Connect the other ends when you wire the whole base.

### `base_electrical_panel_rear`

1. Fit the short bars to the terminal block as shown in the [terminal block assignment](../electrical/harness/terminal_block.drawio.svg).
2. Connect `12v_dc_output_1` and `12v_dc_output_2`.

### `base_electrical_panel_right_1`

No cable is connected only within this unit.

### `base_electrical_panel_right_2`

`lan_pc`, `lan_wifi`, `sw_hub_usb`

### Whole base (`base_v1`)

Do the wiring before you fit the covers.

1. Plug the two USB hubs into the PC, and the three USB isolators into `usb_hub_2`.
2. Connect the following cables.

   - Charging inlet: `pw_charger_1`, `pw_charger_2`, `lan_charger`
   - DC-DC converters: `5v_dc_input`, `5v_dc_output`, `12v_dc_input_1`, `12v_dc_input_2`, `19v_dc_1`, `19v_dc_2`, `19v_dc_to_pc`
   - Swerve: `pw_swerve_1` to `8`, `pw_encoder_1` to `4`, `swerve_can_1` to `4`, `usb_swerve_can` (see the [figure of the numbers](#swerve-numbers-and-can))
   - Switches, LEDs and panel connectors: `sig_estop`, `sig_power_button`, `sig_led_alarm`, `sig_led_level`, `lan_panel`, `usb_panel`
   - Sensors: `usb_imu`, `sig_lidar_1`, `sig_lidar_2`, `usb_lidar_1`, `usb_lidar_2`

3. For the following cables, connect **only the end on the base side** now, because it is hard to reach once the covers are on. Connect the other ends when you wire the whole ORION.

   - Battery: `batt_pw`, `batt_1`, `batt_2`
   - Arms and torso: `pw_openarm_1`, `pw_openarm_2`, `pw_torso`, `usb_openarm_can`, `usb_photointerrupter`
   - Sensors: `pw_3d_lidar` (one cable together with `3d_lidar`; also connect its LAN end to `switching_hub`), `head_cam`, `hand_cam_1`, `hand_cam_2`

### Whole torso (`torso_v1`)

Do the wiring before you fit the covers.

`pw_stp_motor_driver` (the end on the driver side), `sig_stp_motor`, `step_driver_to_board`, `photo`

### Whole ORION (`orion_v1`)

`usb2canfd` and `linear_actuator` are inside `torso_cover`. If the cover is on, remove it before you do the wiring.

1. Connect the other ends of the cables coming from the base.

   - Torso: `pw_torso` (to `pw_stp_motor_driver`), `usb_openarm_can`, `usb_photointerrupter`
   - Sensors: `3d_lidar`, `head_cam`, `hand_cam_1`, `hand_cam_2`

2. Connect the arm cables: `pw_arm_left`, `pw_arm_right`, `sig_arm_left`, `sig_arm_right`
3. Run the cables of the moving parts through the cable carriers. Move the parts by hand to the ends of their range, and check that no cable is pulled or pinched.

Do not connect the battery cables yet.

## 3. Power on

1. Compare the wiring with the detailed wiring diagram, and check that nothing is missing or connected to the wrong place.
2. At the battery end of `batt_pw`, check with a multimeter that VCC and GND are not shorted.
3. Turn the main power switch OFF, and press the emergency stop button.
4. Connect the battery in the following order. **Keep the main power switch OFF.**
   1. Fix the ring terminals of `batt_terminal` to the M6 terminals of the battery (red to +, black to −; tightening torque 5.0 to 6.8 N·m). Then cover the terminals with insulating caps or similar
   2. Connect `batt_terminal` to `batt_pw`
   3. Plug the terminator adapter supplied with the battery into the OUT harness of the battery
   4. Connect `batt_1`
   5. Connect `batt_2`
5. Lift the wheels off the floor, and check that there are no people or objects around the arms.
6. Turn the main power switch ON, and check that the PC, the router and the 3D LiDAR power up.
   If they do not, check on the display of the charge controller (`solar_charge_controller`) that its load output (`load`) is ON. This output drives the main power relays.
   When the load mode is `117` (Manual mode), the ENTER button on the controller switches the output ON and OFF. If another mode is set, change it to `117`.
7. Release the emergency stop button, and check that the swerve, the arms and the torso power up.
8. Press the emergency stop button again, and check that the swerve, the arms and the torso lose power. **If they do not, stop using the robot and check the wiring.**
9. Complete the [charge controller settings](#charge-controller-settings) first, then connect the charger.
   The charger is a switching power supply S-600-36 (rated 36 V, 600 W), used with its **output voltage lowered to 32 V**. Before you connect it to the robot, set the voltage with the adjustment screw of the power supply while measuring the output with a multimeter.
   **Do not connect it at 36 V.** This exceeds the ratings of parts on the boards.
   On the charging inlet (NL4MP-ST), `1+` and `2+` are +, and `1-` and `2-` are −. Before you connect it, check the polarity of the plug on the charger side with a multimeter.
10. Turn the main power switch OFF when you have finished. If you leave it ON, the battery may be over-discharged and become unusable.

If you notice an unusual smell, heat or noise, immediately press the emergency stop button, turn the main power switch OFF, and disconnect the charger.

### Disconnecting the battery

1. Turn the main power switch OFF, and disconnect the charger.
2. Disconnect `batt_2`, then `batt_1`.
3. **Last, disconnect `batt_terminal` from `batt_pw`.** You can leave `batt_terminal` on the battery. Insulate the contacts of its connector so that they cannot short.

### Charge controller settings

Set the charge controller (`solar_charge_controller`, EPEVER Tracer 2210AN) to the following values, on the Control Parameter screen of the EPEVER software Solar Station Monitor.
These values are for the SCiB SIP24-23 battery. **Do not use them for any other battery.**

> [!IMPORTANT]
> Before you write the values, connect the battery (24 V) and turn the main power switch ON. Check that Rated Voltage shows `24.00V` and that the parameter fields show values in the range of 26 to 29 V, then enter the values.

| Item | Value | Remarks |
|---|---|---|
| Battery Type | User | To use values for SCiB (LTO) |
| Battery Capacity | 22 Ah | |
| Temp. Compensation | 0 mV/℃/2V | Temperature compensation is not used |
| Over Volt. Disconnect | 29.20 V | |
| Over Volt. Reconnect | 28.80 V | |
| Charging Limit Voltage | 28.80 V | |
| Equalize Voltage | 28.60 V | Same as Boost; equalizing charge is not used |
| Boost Voltage | 28.60 V | |
| Float Voltage | 27.60 V | |
| Boost Reconnect | 26.40 V | |
| Low Volt. Reconnect | 22.00 V | |
| Under Volt. Warn. Recover | 20.00 V | |
| Under Volt. Warning | 19.00 V | |
| Low Volt. Disconnect | 18.00 V | |
| Discharging Limit | 18.00 V | |
| Boost Duration | 30 min | |
| Equalize Duration | 0 min | |

After writing, read the values back with Read, and check that all of them match the table.

## License

Copyright SoftBank Corp. 2026

The files in this folder are licensed under the CERN Open Hardware Licence Version 2 - Strongly Reciprocal (`SPDX-License-Identifier: CERN-OHL-S-2.0`). See [LICENSE](../LICENSE) for the full text.
This manual is provided "as is", without any warranty. Check the design, the ratings and the safety of your own build before you use it.
