# Notes on Modifying and Assembling Cables

[Japanese](modification_manual_ja.md)

These are the procedures for the off-the-shelf cables that you modify, and for the custom harnesses whose ends need care when fitted.

- **Off-the-shelf cables to be modified** (`category` is `modified_cots` in `harness.csv`): `3d_lidar`, `photo`
- **Custom harnesses whose ends need care when fitted** (`category` is `custom`): `5v_dc_output`, `19v_dc_to_pc`, `pw_charger_1`, `pw_charger_2`, `sig_estop`, `sig_power_button`

The parts for the modified cables are listed in [harness_off_the_shelf.md](../bom/harness_off_the_shelf.md), and the parts for the custom harnesses in [harness_custom.md](../bom/harness_custom.md).

## Common notes

- Disconnect the battery and turn off all power before you start work.
- Before soldering, slide the heat-shrink tubing and the connector cover onto the wires (if you forget them, you have to redo the joint).
- **On XT connectors (XT30(2+2), XT60, XT90), cover the solder joint between each wire and the connector with heat-shrink tubing, one piece per wire, so that no metal is exposed.** This prevents a short between VCC and GND. The same applies to the custom harnesses not covered in this document, and to the connectors fitted to the wires of the DC-DC converters and swerve motors.
- When finished, check the **polarity** with a multimeter in continuity mode.
- The finished length must match `length_mm` in `harness.csv` (end face to end face, tolerance +10 / -0 mm).

## 1. `3d_lidar` (power extension of the MID-360S cable)

Solder the extension cable `pw_3d_lidar` to the power wires of the Livox Three-Wire Aviation Connector (M12 connector → power, Ethernet and function wires). Use the Ethernet side (RJ45) as it is.
`pw_3d_lidar` is a custom harness with an XT60H-M on one end and tinned wires on the other (AWG14, 250 mm).

| Part | Qty |
|---|---|
| Livox Three-Wire Aviation Connector (1.5 m) | 1 |
| `pw_3d_lidar` | 1 |
| Heat-shrink tubing | as needed |

1. Identify the power wires of the Livox cable. Red is VCC and black is GND.
2. Splice the red and black wires of `pw_3d_lidar` to the power wires of the same color by soldering, and insulate the joints with heat-shrink tubing. Stagger the red and black joints to keep the cable thin.
3. With a multimeter, check that the power pins on the M12 side match the XT60 pins.

## 2. `photo` (cable for the photointerrupter)

Cut the Panasonic CN-14A-C3 (cable with a connector for the PM-T65W, 3 m) to 1500 mm, and fit a JST XH 4-pin connector to the other end.

| Part | Qty |
|---|---|
| CN-14A-C3 | 1 |
| XHP-4 | 1 |
| SXH-001T-P0.6 | 4 |

1. Cut the cable 1500 mm from the end face of the connector.
2. Strip the outer jacket to expose the 4 wires.
3. Crimp an SXH-001T-P0.6 onto each wire, and insert them into the XHP-4 in the following order (the same as `photo` in `harness.csv`).

   | XHP-4 pin | Signal | Wire color | Pin on the PM-T65W side |
   |---|---|---|---|
   | 1 | GND | Blue | 4 |
   | 2 | OUT | White | 3 |
   | 3 | NC | Black | 2 |
   | 4 | VCC | Brown | 1 |

4. Pull each contact lightly, and check that it does not come out (that it is locked).
5. With a multimeter, check that each pin of the XHP-4 matches the connector on the PM-T65W side.

## 3. `5v_dc_output` (USB-C power for the router)

This cable has an XT60H-M on one end and a USB-C plug (VBUS / GND only) on the other (AWG22, 200 mm). Fit the USB-C plug as follows.

1. Solder red (VCC) to `VBUS` and black (GND) to `GND`.
2. Assemble the cover.
3. Solder these parts between VCC and GND of the cables of the 5V DC-DC converter, as shown in the [overall wiring diagram](../orion_wiring_diagram.drawio.svg). The part numbers are in the [BOM](../bom/harness_off_the_shelf.md#3-additional-parts).
   - Input and output: one electrolytic capacitor (positive lead to VCC) and one RC snubber on each side.
   - Output only: the Zener diode (**cathode, the end with the band, to VCC**; anode to GND).
4. Check the continuity of XT60 `2` ↔ VBUS and `1` ↔ GND, and check that VBUS and GND are not shorted.

## 4. `19v_dc_to_pc` (DC plug for the PC)

This cable has an XT60H-M on one end and a DC plug (outer diameter 5.5 mm / inner diameter 2.1 mm / barrel length 9.5 mm) on the other (AWG18, 200 mm). Fit the DC plug as follows.

1. Slide the cover of the DC plug onto the wires.
2. Solder red (VCC) to the center pin (center) and black (GND) to the outer contact (sleeve). The plug is center positive.
3. Assemble the cover.
4. Check the continuity of XT60 `2` ↔ center pin and `1` ↔ sleeve, and check that the center pin and the sleeve are not shorted.

## 5. `pw_charger_1` / `pw_charger_2` (pin terminals for the charging inlet NL4MP-ST)

These cables have an XT60H-M on one end and pin terminals on the other (AWG12). Crimp the wires on the pin terminal side without tinning them.

1. Strip about 10 mm of insulation to suit the crimp barrel of the Nichifu TC5.5-15ST-C (the strands must reach the far end of the barrel and must not show outside the insulating cap).
2. Crimp with the Nichifu NH 1 (or NH 9).
3. Pull the terminal hard, and check that it does not come off.
4. Check the continuity of XT60 `2` ↔ red terminal and `1` ↔ black terminal.
5. Insert the terminals into the screw terminals of the charging inlet (Neutrik NL4MP-ST) according to the markings on them, and tighten the screws.

   | Cable | Red (VCC) | Black (GND) |
   |---|---|---|
   | `pw_charger_1` | `1+` | `1-` |
   | `pw_charger_2` | `2+` | `2-` |

## 6. `sig_estop` (soldering to the emergency stop switch)

This cable has an XHP-2 on one end (`J2` of the `switch_connector` board) and loose wires on the other (AWG24, 250 mm). Solder the loose wires to the terminals of the emergency stop switch IDEC `AB6E-3BV02PRM`.

This switch has two sets of contacts that open when the button is pressed (NC contacts), and both sets have the terminal numbers `1` and `2`. Use only one set. Looking at the terminal side, with the anti-rotation projection at the top, use **the upper `1` and `2`**.

1. Before soldering, confirm the set to use with a multimeter. Between the upper `1` and `2`, there must be **continuity while the button is not pressed (released), and no continuity while it is pressed**.
2. Slide a piece of heat-shrink tubing onto each of the 2 wires.
3. Solder the wires as follows. Connect both to terminals of **the same set**. Do not connect them across the two sets, for example to the upper `1` and the lower `1`.

   | XHP-2 pin | Signal | Color | Switch terminal |
   |---|---|---|---|
   | 1 | HIGH_CURRENT_RELAY | Yellow | `2` |
   | 2 | LOW_CURRENT_RELAY | Yellow | `1` |

   Within the same set, swapping `1` and `2` makes no difference to the operation.
4. After the joints have cooled, slide the heat-shrink tubing over them and shrink it, so that no metal of the terminals is exposed.
5. **Before you connect the cable to the board**, check the continuity between pins `1` and `2` of the XHP-2. It is correct when there is continuity while the button is not pressed and no continuity while it is pressed. If not, do not use the cable, and check the terminals again.

## 7. `sig_power_button` (soldering to the main power switch)

This cable has an XHP-6 on one end (`J1` of the `switch_connector` board) and loose wires on the other (AWG24, 220 mm). Solder the loose wires to the terminals of the main power switch.
**Always identify the terminals with a multimeter before you solder.**

### 7.1 Identify the terminals

The terminals of the switch have the following markings.

| Terminal marking | Use |
|---|---|
| `①` | LED + |
| `⑧` | LED − |
| `1` `2` `3` `4` (two sets with the same markings) | Contacts. Use `3` and `4` of each set; do not use `1` and `2` |

The markings do not tell the two sets of `1` to `4` apart. Identify them with the following steps. Here one set is called `a` and the other `b`, and the terminals are written `3a`, `4a`, `3b` and `4b` (`a` and `b` are not marked on the switch itself).

Use a multimeter in continuity mode, with nothing connected to the switch.

1. Turn the switch ON (button pushed in).
2. Put one probe on one of the `3` terminals, and find which of the two `4` terminals has continuity with it. That `3` and `4` belong to the same set. Mark this set `a`.
3. Check that the remaining `3` and `4` also have continuity, and mark them `b`. It does not matter which set you call `a`.
4. Turn the switch OFF (button out), and check that neither `3a` ↔ `4a` nor `3b` ↔ `4b` has continuity.
5. Check that there is no continuity between the `a` terminals and the `b` terminals, either ON or OFF.

If the result is different, your switch may be a product with different terminal markings. In that case do not rely on the markings: find two pairs of terminals that have no continuity when OFF and have continuity when ON, and use them in place of `3a` / `4a` and `3b` / `4b`.

### 7.2 Solder the wires

1. Decide first whether to mount the switch on the panel before or after soldering.
2. Slide a piece of heat-shrink tubing onto each of the 6 wires.
3. Solder the wires to the terminals identified in 7.1 as follows. There are two yellow and two green wires, so confirm the XHP-6 pin number of each by continuity before you solder it.

   | XHP-6 pin | Signal | Color | Switch terminal |
   |---|---|---|---|
   | 1 | GND | Black | `⑧` (LED −) |
   | 2 | LOW_CURRENT_RELAY | Red | `①` (LED +) |
   | 3 | LOW_CURRENT_RELAY | Yellow | `3a` |
   | 4 | EPEVER_TRACER | Yellow | `4a` |
   | 5 | BATT_EN_SIG | Green | `4b` |
   | 6 | BATT_EN_IN | Green | `3b` |

   Within the same set, swapping `3` and `4` makes no difference to the operation. **Connect the 2 yellow wires to `a` and the 2 green wires to `b`; never connect yellow and green to the same set.** If you mix them, about 24 V may reach the enable input of the battery.
4. After the joints have cooled, slide the heat-shrink tubing over them and shrink it, so that no metal of the terminals is exposed. Also check that no solder or strands stick out toward the neighboring terminals.

### 7.3 Check before you connect the cable to the board

Check the following on the pins of the XHP-6. If any of them is not met, do not connect the cable to the board.

1. Pins `3` ↔ `4` and pins `5` ↔ `6` both have continuity when the switch is ON, and no continuity when it is OFF.
2. There is no continuity between pins `3`, `4` and pins `5`, `6`, either ON or OFF.
3. Pins `1` and `2` are not shorted. There is also no continuity between pins `1`, `2` and any other pin.
