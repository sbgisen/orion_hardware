# Assembly manual

[Japanese](assembly_manual_ja.md)

This manual describes the mechanical assembly of ORION (parts joined with screws).
Wiring is not covered. Do the wiring at the points indicated, following the [wiring manual](wiring_manual_en.md).

See the [BOM](../mechanical/bom/README.md) for the parts you need.
Screws are written as `model number` (nominal diameter x length).
Each figure shows the parts attached in that step together with the parts assembled so far.

> [!WARNING]
> **Work carefully and put safety first.**
> - Some parts are heavy or long. Watch out for falling or tipping parts and for pinched hands and fingers, and wear protective gloves and safety shoes.
> - Work in a spacious place with a flat, stable surface. Support partly assembled units so that they cannot tip over or move.
> - **Always attach the torso with two or more people** (see [Overall assembly](#overall-assembly)).

> [!NOTE]
> Unless noted otherwise, wherever an aluminum frame is joined to another part, `HNTP5-5` or `HNTP6-6` nuts are assumed to be already in the slots of the frame.
> Some slots cannot be reached later, so check the figures and insert the required number of nuts before you assemble the frames.

- [Base module assembly](#base-module-assembly)
- [Torso module assembly](#torso-module-assembly)
- [Arm module assembly](#arm-module-assembly)
- [Overall assembly](#overall-assembly)

## Base module assembly

The base is built by attaching the casters, weights, sensors, and electrical panels to an aluminum frame (`base_frame`).
Build each sub-assembly first, then put them together.
For the covers, only the sub-assemblies are built here; they are attached after the whole robot has been wired ([Overall assembly](#overall-assembly)).

### `base_frame`

Build the bottom and top rectangular frames separately, join them with the vertical frames, then attach the plates.

Build the **bottom frame**.

1. Attach 4 × `HFS5-2020-500` to `HFS5-2020-540-TPW` with 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.
   The red numbers are the distances (mm) between the frames. Align the two outer frames with the ends.

   <img src="images/base/base_frame/step01.png" width="600">

2. Attach `HFS5-2020-540-TPW` to `HFS5-2020-500` with 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/base/base_frame/step02.png" width="600">

3. Attach `HFS5-2020-210` to `HFS5-2020-540-TPW` and `HFS5-2020-500` with 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/base/base_frame/step03.png" width="600">

Build the **top frame** separately from the bottom frame.

4. Attach 4 × `HFS5-2020-500` to `HFS5-2020-540-TPW` with 6 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.
   The red numbers are the distances (mm) between the frames. Align the two outer frames with the ends.

   <img src="images/base/base_frame/step04.png" width="600">

5. Attach 2 × `HFS5-2020-165-TPW` to `HFS5-2020-500` with 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/base/base_frame/step05.png" width="600">

**Join the bottom and top frames.**

6. Attach the 6 vertical frames `HFS5-2020-180` to the bottom frame with 8 × `CBE5-8` (M5x8), 2 × `HPTTS5`, 2 × bracket `HBLFSN5`, and 8 × bracket `HBLFSNF5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/base/base_frame/step06.png" width="600">

7. Place the assembled top frame on the vertical frames and fix it with 12 × bracket `HBLFSNF5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/base/base_frame/step07.png" width="600">

**Attach the plates.**

8. Attach `battery_bottom_plate` to `HFS5-2020-500` and `HFS5-2020-540-TPW` with 4 × `CBSA5-6` (M5x6).

   <img src="images/base/base_frame/step08.png" width="600">

9. Attach `base_torso_interface_plate` to `HFS5-2020-540-TPW`, `HFS5-2020-500`, and `HFS5-2020-210` with 20 × `CBSA5-10` (M5x10).

   <img src="images/base/base_frame/step09.png" width="600">

> [!NOTE]
> This completes the assembly of `base_frame`.

<img src="images/base/base_frame/done.png" width="600">

### Caster unit (`caster_unit`)

The caster unit is based on the [TidyBot++ caster module](https://tidybot2.github.io/docs/caster-modules/).
To assemble the swerve module (MK4) itself, follow the instructions from TidyBot++ and Swerve Drive Specialties.
Attach the connectors to the motor and encoder cables beforehand, following the [wiring manual](wiring_manual_en.md#1-prepare).
Extract the 3D-printed parts (Wheel Mount A / B) from [Caster Module.step](https://github.com/jimmyyhwu/tidybot2-resources/blob/main/STEP/Caster%20Module/Caster%20Module.step) of TidyBot++ and print them.
`CANcoder` is part of the caster module and is assumed to be installed already; only the step that attaches the cover to the assembled caster module is shown here. Build four sets.

1. Attach `MK4_Swerve_Module_cover` to `tidybot_2_caster_module_base` with 6 × `CBE3-6` (M3x6).

   <img src="images/base/caster_unit/step01.png" width="600">

> [!NOTE]
> This completes the assembly of the caster unit (`caster_unit`).

<img src="images/base/caster_unit/done.png" width="600">

### `base_weight`

1. Attach 4 × `GFW-302` to `base_bottom_plate_for_weight` with 8 × `CBE10-15` (M10x15).

   <img src="images/base/base_weight/step01.png" width="600">

> [!NOTE]
> This completes the assembly of `base_weight`.

<img src="images/base/base_weight/done.png" width="600">

### `2d-lidar_unit`

Build two sets.

1. Attach `LD06_LD` to `ld06_ld_mount_2` with 2 × `CSPPNSA-SUS-TP2-16`.

   <img src="images/base/2d-lidar_unit/step01.png" width="600">

> [!NOTE]
> This completes the assembly of `2d-lidar_unit`.

<img src="images/base/2d-lidar_unit/done.png" width="600">

### `base_imu`

1. Attach `imu_n100` to `imu_n100_mount_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_imu/step01.png" width="600">

> [!NOTE]
> This completes the assembly of `base_imu`.

<img src="images/base/base_imu/done.png" width="600">

### `base_usb_hub_mount`

Build two sets.

1. Slide `Anker_A7516` into `base_usb_hub_mount` along its long side. No screws are used; it is held by the friction of the fit.

   <img src="images/base/base_usb_hub_mount/step01.png" width="600">

> [!NOTE]
> This completes the assembly of `base_usb_hub_mount`.

<img src="images/base/base_usb_hub_mount/done.png" width="600">

### `charger_connector_unit`

1. Attach `NL4MP-ST` to `charge_connector_mount` with 2 × `HFBCM3-8` (M3x8).

   <img src="images/base/charger_connector_unit/step01.png" width="600">

2. Attach `charger_connector_base` to `charge_connector_mount` with 4 × `CBSA3-10` (M3x10).

   <img src="images/base/charger_connector_unit/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `charger_connector_unit`.

<img src="images/base/charger_connector_unit/done.png" width="600">

### `base_electrical_panel_left`

1. Attach `charge_transfer_delay_relay` to `base_electrical_panel_left_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_left/step01.png" width="600">

2. Attach `high_current_relay` to `base_electrical_panel_left_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_left/step02.png" width="600">

3. Attach `battery_controller` to `base_electrical_panel_left_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_left/step03.png" width="600">

4. Attach `low_current_relay` to `base_electrical_panel_left_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_left/step04.png" width="600">

5. Attach `switch_connector` to `base_electrical_panel_left_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_left/step05.png" width="600">

6. Attach `RSEN-2030` to `base_electrical_panel_left_plate` with 2 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_left/step06.png" width="600">

7. Attach `Tracer2210AN_mount_plate` to `base_electrical_panel_left_plate` with 4 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_left/step07.png" width="600">

8. Attach `Tracer2210AN` to `Tracer2210AN_mount_plate` with 4 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_left/step08.png" width="600">

> [!NOTE]
> This completes the assembly of `base_electrical_panel_left`.
> Next, wire this unit following the [wiring manual](wiring_manual_en.md#base_electrical_panel_left).

<img src="images/base/base_electrical_panel_left/done.png" width="600">

### `base_electrical_panel_left_2`

1. Fit `AB6E-3BV02PRM` into its mounting hole in `base_electrical_panel_left_2_plate` (no screws needed).

   <img src="images/base/base_electrical_panel_left_2/step01.png" width="600">

2. Fit `Pten_2NO2NC_metal_button` into its mounting hole in `base_electrical_panel_left_2_plate` (no screws needed).

   <img src="images/base/base_electrical_panel_left_2/step02.png" width="600">

3. Fit `M24_panel_connector_LAN` into its mounting hole in `base_electrical_panel_left_2_plate` (no screws needed).

   <img src="images/base/base_electrical_panel_left_2/step03.png" width="600">

4. Fit `M24_panel_connector_USB-C` into its mounting hole in `base_electrical_panel_left_2_plate` (no screws needed).

   <img src="images/base/base_electrical_panel_left_2/step04.png" width="600">

5. Attach `LED_Indicator_mount` to `base_electrical_panel_left_2_plate` with 3 × `CBE3-6` (M3x6).

   <img src="images/base/base_electrical_panel_left_2/step05.png" width="600">

6. Attach `led_indicator` to `LED_Indicator_mount` with 4 × `CBE3-6` (M3x6).

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_electrical_panel_left_2/step06a.png" width="400"> | <img src="images/base/base_electrical_panel_left_2/step06b.png" width="400"> |

> [!NOTE]
> This completes the assembly of `base_electrical_panel_left_2`.
> Next, wire this unit following the [wiring manual](wiring_manual_en.md#base_electrical_panel_left_2).

<img src="images/base/base_electrical_panel_left_2/done.png" width="600">

### `base_electrical_panel_rear`

1. Attach 2 × `RC8-36S1225` to `base_electrical_panel_rear_plate` with 8 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_rear/step01.png" width="600">

2. Attach `T20C12` to `base_electrical_panel_rear_plate` with 2 × `CBE4-15` (M4x15).

   <img src="images/base/base_electrical_panel_rear/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `base_electrical_panel_rear`.
> Next, wire this unit following the [wiring manual](wiring_manual_en.md#base_electrical_panel_rear).

<img src="images/base/base_electrical_panel_rear/done.png" width="600">

### `base_electrical_panel_right_1`

1. Attach 2 × `WG9-40S1915` to `base_electrical_panel_right_plate_1` with 8 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_right_1/step01.png" width="600">

2. Attach `WG8-60S0510` to `base_electrical_panel_right_plate_1` with 2 × `CBE4-6` (M4x6).

   <img src="images/base/base_electrical_panel_right_1/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `base_electrical_panel_right_1`.
> Next, wire this unit following the [wiring manual](wiring_manual_en.md#base_electrical_panel_right_1).

<img src="images/base/base_electrical_panel_right_1/done.png" width="600">

### `base_electrical_panel_right_2`

Each device is clamped to the plate by a mount block. Put the device in place, then screw the mount block down over it.

1. Put `NiPoGi_7735HS` in its position on `base_electrical_panel_right_2_plate`.

   <img src="images/base/base_electrical_panel_right_2/step01.png" width="600">

2. Hold `NiPoGi_7735HS` down with `NiPoGi_7735HS_mount_block` and attach the mount block to `base_electrical_panel_right_2_plate` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/base_electrical_panel_right_2/step02.png" width="600">

3. Put `LAN-GIGAC503BK` in its position.

   <img src="images/base/base_electrical_panel_right_2/step03.png" width="600">

4. Hold `LAN-GIGAC503BK` down with `LAN-GIGAC503BK_mount_block` and attach the mount block to `base_electrical_panel_right_2_plate` with 4 × `CBE3-10` (M3x10) and 4 × `LBNR3`.

   <img src="images/base/base_electrical_panel_right_2/step04.png" width="600">

5. Put `GL-BE3600` in its position.

   <img src="images/base/base_electrical_panel_right_2/step05.png" width="600">

6. Hold `GL-BE3600` down with `GL-BE3600_mount_block` and attach the mount block to `base_electrical_panel_right_2_plate` with 3 × `CBE3-10` (M3x10) and 3 × `LBNR3`.

   <img src="images/base/base_electrical_panel_right_2/step06.png" width="600">

7. Attach `CANivore` to `base_electrical_panel_right_2_plate` and `NiPoGi_7735HS_mount_block` with 2 × `CBE3-25` (M3x25).

   <img src="images/base/base_electrical_panel_right_2/step07.png" width="600">

> [!NOTE]
> This completes the assembly of `base_electrical_panel_right_2`.
> Next, wire this unit following the [wiring manual](wiring_manual_en.md#base_electrical_panel_right_2).

<img src="images/base/base_electrical_panel_right_2/done.png" width="600">

### `back_panel_center`

1. Insert one magnet `HXNN6-6` into each `magnet_holder_2` (2 sets). Then fix the magnets with hot glue so that they do not come out.

   <img src="images/base/back_panel_center/step01.png" width="600">

2. Attach the 2 `magnet_holder_2` with the magnets fixed in them to `back_panel_center` with 4 × `CBE3-8` (M3x8).

   <img src="images/base/back_panel_center/step02.png" width="600">

3. Attach 2 × `HHPSNT5-PSEP3` to `back_panel_center` with 4 × `CBSA5-8` (M5x8) and 2 × `SQN5-40-25`.

   <img src="images/base/back_panel_center/step03.png" width="600">

4. Attach `C-UPCA90` to `back_panel_center` with 2 × `CBE6-15` (M6x15) and 2 × `LBNR6`.

   <img src="images/base/back_panel_center/step04.png" width="600">

5. Place 2 × `hinge_mount`.

   <img src="images/base/back_panel_center/step05.png" width="600">

> [!NOTE]
> This completes the assembly of `back_panel_center`.

<img src="images/base/back_panel_center/done.png" width="600">

### `back_panel_left`

1. Insert the magnet `HXNN6-6` into `magnet_holder_2`. Then fix the magnet with hot glue so that it does not come out.
   Insert the magnet so that it attracts the magnet in `back_panel_center` (opposite poles face each other). Before inserting it, hold it near the magnet in `back_panel_center` to check.

   <img src="images/base/back_panel_left/step01.png" width="600">

2. Attach `magnet_holder_2` with the magnet fixed in it to `back_panel_left` with 2 × `CBE3-8` (M3x8).

   <img src="images/base/back_panel_left/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `back_panel_left`.

<img src="images/base/back_panel_left/done.png" width="600">

### `back_panel_right`

1. Insert the magnet `HXNN6-6` into `magnet_holder_2`. Then fix the magnet with hot glue so that it does not come out.
   Insert the magnet so that it attracts the magnet in `back_panel_center` (opposite poles face each other). Before inserting it, hold it near the magnet in `back_panel_center` to check.

   <img src="images/base/back_panel_right/step01.png" width="600">

2. Attach `magnet_holder_2` with the magnet fixed in it to `back_panel_right` with 2 × `CBE3-8` (M3x8).

   <img src="images/base/back_panel_right/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `back_panel_right`.

<img src="images/base/back_panel_right/done.png" width="600">

### `top_panel_center`

1. Attach `top_panel_center_holder` to `top_panel_center` with 3 × `CBE3-8` (M3x8).

   |  |  |
   |:--:|:--:|
   | <img src="images/base/top_panel_center/step01a.png" width="400"> | <img src="images/base/top_panel_center/step01b.png" width="400"> |

2. Attach `C-UPCA90` to `top_panel_center` with 2 × `CBE6-15` (M6x15) and 2 × `LBNR6`.

   <img src="images/base/top_panel_center/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `top_panel_center`.

<img src="images/base/top_panel_center/done.png" width="600">

### Base (`base_v1`)

Attach the sub-assemblies built so far to `base_frame`. The covers and the battery `SCiB_SIP_24_23` are installed in the overall assembly.

1. Attach `base_weight` to `base_frame` with 10 × `CBE5-10` (M5x10).

   <img src="images/base/base_v1/step01.png" width="600">

2. Attach 4 × caster unit (`caster_unit`) to `base_frame` with 24 × `CBE5-10` (M5x10) and 8 × `CBE5-15` (M5x15).

   <img src="images/base/base_v1/step02.png" width="600">

3. Attach `base_imu` to `base_frame` with 4 × `CBE5-8` (M5x8).

   <img src="images/base/base_v1/step03.png" width="600">

4. Attach `base_electrical_panel_left` to `base_frame` with 4 × `CBE5-6` (M5x6).

   <img src="images/base/base_v1/step04.png" width="600">

5. Attach `base_electrical_panel_left_2` to `base_frame` with 4 × `CBE5-6` (M5x6).

   <img src="images/base/base_v1/step05.png" width="600">

6. Attach `base_electrical_panel_rear` to `base_frame` with 4 × `CBE5-6` (M5x6).

   <img src="images/base/base_v1/step06.png" width="600">

7. Attach `base_electrical_panel_right_1` to `base_frame` with 4 × `CBE5-6` (M5x6).

   <img src="images/base/base_v1/step07.png" width="600">

8. Attach `base_electrical_panel_right_2` to `base_frame` with 4 × `CBE5-6` (M5x6).

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_v1/step08a.png" width="400"> | <img src="images/base/base_v1/step08b.png" width="400"> |

9. Attach `base_usb_hub_mount` to `base_frame` and the caster unit (`caster_unit`) with 2 × `CBE5-8` (M5x8).

   <img src="images/base/base_v1/step09.png" width="600">

10. Attach `base_usb_hub_mount` to `base_frame` with 2 × `CBE5-8` (M5x8).

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_v1/step10a.png" width="400"> | <img src="images/base/base_v1/step10b.png" width="400"> |

11. Attach `charger_connector_unit` to `base_frame` with 9 × `CBSA5-6` (M5x6).

   <img src="images/base/base_v1/step11.png" width="600">

12. Attach 2 × `2d-lidar_unit` to `base_frame` with 8 × `CBE5-8` (M5x8).

   <img src="images/base/base_v1/step12.png" width="600">

13. Attach 2 × `cable_tie_base` to the underside of `base_frame`, next to each `2d-lidar_unit`, with 4 × `CBSA5-8` (M5x8).

   <img src="images/base/base_v1/step13.png" width="600">

14. Fix 2 × `ld06_usb_serial`, the USB-serial converter boards that connect `LD06_LD` to the USB hub, to `cable_tie_base` with cable ties.

   <img src="images/base/base_v1/step14.png" width="600">

> [!NOTE]
> This completes the assembly of the base (`base_v1`).
> Next, wire this module following the [wiring manual](wiring_manual_en.md#whole-base-base_v1).
> Attach the covers after the whole robot has been wired.

<img src="images/base/base_v1/done.png" width="600">

## Torso module assembly

The torso is built by attaching the electrical panels, sensors, and cover mounts to the frame (`fsl80_mount_frame`) that supports the linear actuator `FSL80-C7L10-E800-BD-B60102-V2`.
The covers (`top_cover` and `bottom_cover`) are attached after the whole robot has been wired ([Overall assembly](#overall-assembly)).

### `fsl80_mount_frame`

Build the bottom and the vertical frame along the back of the linear actuator separately, then join them.

Build the **bottom**.

1. Attach `HFS5-2020-207`, `HFS5-2020-67`, and 2 × `HFS5-2040-218` to `torso_bottom_plate` with 27 × `CBSA5-8` (M5x8) and 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/fsl80_mount_frame/step01a.png" width="400"> | <img src="images/torso/fsl80_mount_frame/step01b.png" width="400"> |

Separately from the bottom, build the **vertical frame** along the back of the linear actuator.

2. Attach 4 × `HFS5-2020-107-Z6-XA24.5-XB82.5` to `HFS5-2020-990` with 7 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.
   The red numbers are the distances (mm) between the frames and to the end of the frame. The spacing is not even. Align the topmost one with the upper end. If they are out of position, the holes of the linear actuator will not line up later.

   <img src="images/torso/fsl80_mount_frame/step02.png" width="600">

3. Attach `HFS5-2020-990` to `HFS5-2020-107-Z6-XA24.5-XB82.5` with 7 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   <img src="images/torso/fsl80_mount_frame/step03.png" width="600">

**Join the bottom and the vertical frame.**

4. Stand the assembled vertical frame on the bottom frame and fix it with 4 × bracket `HBLFSN5`.
   Fasten each bracket with 2 × `CBE5-10` (M5x10) and 2 × `HNTP5-5`.

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/fsl80_mount_frame/step04a.png" width="400"> | <img src="images/torso/fsl80_mount_frame/step04b.png" width="400"> |

5. Attach 2 × `HFBL30A5-2020-100` to `HFS5-2040-218` and `HFS5-2020-990` with 4 × `CBE5-10` (M5x10).

   <img src="images/torso/fsl80_mount_frame/step05.png" width="600">

> [!NOTE]
> This completes the assembly of `fsl80_mount_frame`.

<img src="images/torso/fsl80_mount_frame/done.png" width="600">

### `torso_electrical_panel_a`

1. Put `2CH CANFD` in its position on `torso_electrical_panel_plate_a`.

   <img src="images/torso/torso_electrical_panel_a/step01.png" width="600">

2. Hold `2CH CANFD` down with `2CH_CANFD_mount` and attach the mount to `torso_electrical_panel_plate_a` with 4 × `CBE3-10` (M3x10).

   <img src="images/torso/torso_electrical_panel_a/step02.png" width="600">

> [!NOTE]
> This completes the assembly of `torso_electrical_panel_a`.

<img src="images/torso/torso_electrical_panel_a/done.png" width="600">

### `torso_electrical_panel_b`

1. Attach `arduino_board_for_linear_actuator_case` to `torso_electrical_panel_plate_b` with 4 × `CBE3-10` (M3x10).

   <img src="images/torso/torso_electrical_panel_b/step01.png" width="600">

2. Attach `linear_actuator` (the board for the linear actuator) to `arduino_board_for_linear_actuator_case` with 4 × `CBE3-6` (M3x6).

   <img src="images/torso/torso_electrical_panel_b/step02.png" width="600">

3. Attach `WANTAI_DQ542MA` to `torso_electrical_panel_plate_b` with 4 × `CBE3-20` (M3x20).

   <img src="images/torso/torso_electrical_panel_b/step03.png" width="600">

> [!NOTE]
> This completes the assembly of `torso_electrical_panel_b`.

<img src="images/torso/torso_electrical_panel_b/done.png" width="600">

### Torso (`torso_v1`)

1. Attach `FSL80-C7L10-E800-BD-B60102-V2` to `fsl80_mount_frame` with 8 × `CBE6-20` (M6x20).
   Pass the bolts through the holes of `HFS5-2020-107-Z6-XA24.5-XB82.5` and tighten them into the nuts on the back of `FSL80-C7L10-E800-BD-B60102-V2`.

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step01a.png" width="400"> | <img src="images/torso/torso_v1/step01b.png" width="400"> |

2. Attach `slider_mount_front` to the block on the front of the slider of `FSL80-C7L10-E800-BD-B60102-V2` with 6 × `CBE5-10` (M5x10).

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step02a.png" width="400"> | <img src="images/torso/torso_v1/step02b.png" width="400"> |

3. Attach `torso_electrical_panel_a` to `fsl80_mount_frame` with 4 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step03.png" width="600">

4. Attach `torso_electrical_panel_b` to `fsl80_mount_frame` and `torso_electrical_panel_a` with 4 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step04.png" width="600">

5. Attach `torso_zero_point_marker` to `fsl80_mount_frame` with 2 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step05.png" width="600">

Attach the cable carrier `C-MSU15-30-28-29` to `torso_cable_carrier_mount` first, then attach them to the torso.

6. Attach `C-MSU15-30-28-29` to `torso_cable_carrier_mount` with 4 × `HFBCM3-8` (M3x8).

   <img src="images/torso/torso_v1/step06.png" width="600">

7. Attach `torso_cable_carrier_mount`, with `C-MSU15-30-28-29` on it, to `fsl80_mount_frame` with 2 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step07.png" width="600">

Attach `MID-360S` to `mid360_mount` first, then attach them to the torso.

8. Attach `MID-360S` to `mid360_mount` with 4 × `CBE3-6` (M3x6).

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step08a.png" width="400"> | <img src="images/torso/torso_v1/step08b.png" width="400"> |

9. Attach `mid360_mount`, with `MID-360S` on it, to `fsl80_mount_frame` and `FSL80-C7L10-E800-BD-B60102-V2` with 2 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step09.png" width="600">

Attach the photo interrupter `PM-T65W` to `torso_PM-T65W_mount` first, then attach them to the torso.

10. Attach `PM-T65W` to `torso_PM-T65W_mount` with 2 × `CBE3-8` (M3x8).

   <img src="images/torso/torso_v1/step10.png" width="600">

11. Attach `torso_PM-T65W_mount`, with `PM-T65W` on it, to `FSL80-C7L10-E800-BD-B60102-V2` with 2 × `CBE4-8` (M4x8).

   <img src="images/torso/torso_v1/step11.png" width="600">

Attach the cable carrier `C-MSU15-30-28-29` to `torso_cable_carrier_mount_front` first, then attach them to the torso.

12. Attach `C-MSU15-30-28-29` to `torso_cable_carrier_mount_front` with 4 × `HFBCM3-8` (M3x8).

   <img src="images/torso/torso_v1/step12.png" width="600">

13. Attach `torso_cable_carrier_mount_front`, with `C-MSU15-30-28-29` on it, to `FSL80-C7L10-E800-BD-B60102-V2` with 2 × `CBE4-8` (M4x8).

   <img src="images/torso/torso_v1/step13.png" width="600">

14. Attach the cover mounts (4 × `cover_mount` and `cover_mount_top`) to `fsl80_mount_frame` with 10 × `CBE5-10` (M5x10).

   <img src="images/torso/torso_v1/step14.png" width="600">

> [!NOTE]
> This completes the assembly of the torso (`torso_v1`).
> Next, wire this module following the [wiring manual](wiring_manual_en.md#whole-torso-torso_v1).
> Attach the covers (`top_cover` and `bottom_cover`) after the whole robot has been wired.

<img src="images/torso/torso_v1/done.png" width="600">

## Arm module assembly

Assemble the left and right arms and the grippers by following the [assembly manual](https://github.com/sbintuitions/open_int_arm_hardware/blob/main/manual/assembly_manual_en.md) of [open_int_arm_hardware](https://github.com/sbintuitions/open_int_arm_hardware).
ORION does not use the pedestal of OpenIntArm, so the work needed is as follows.

| Assembly manual of open_int_arm_hardware | For ORION |
|---|---|
| "Arm Assembly" | Required |
| "Gripper Assembly" | Required |
| "Final Assembly", step 1 (attaching the grippers) | Required |
| "Pedestal Assembly" | **Not needed** |
| "Final Assembly", step 2 (attaching the arms to the pedestal) | **Not needed** (the arms are attached to the pedestal of ORION in steps 2 and 3 of [Arm unit](#arm-unit)) |

This section covers the pedestal of ORION, the head, and how they are attached.

### Pedestal (`pedestal_v1`)

This section builds the pedestal for the arms.

1. Attach `T_connector` to `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` with 8 × `CBE6-10` (M6x10).

   <img src="images/arm/pedestal_v1/step01.png" width="600">

2. Attach `L_connector_MIR` to `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` with 4 × `CBE6-10` (M6x10).

   |  |  |
   |:--:|:--:|
   | <img src="images/arm/pedestal_v1/step02a.png" width="400"> | <img src="images/arm/pedestal_v1/step02b.png" width="400"> |

3. Attach `L_connector` to `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` with 4 × `CBE6-10` (M6x10).

   <img src="images/arm/pedestal_v1/step03.png" width="600">

> [!NOTE]
> This completes the assembly of the pedestal (`pedestal_v1`).

<img src="images/arm/pedestal_v1/done.png" width="600">

### Head (`head_v1`)

1. Attach `HFSB5-2020-437` to `head_base` with 6 × `CBE5-10` (M5x10).

   |  |  |
   |:--:|:--:|
   | <img src="images/arm/head_v1/step01a.png" width="400"> | <img src="images/arm/head_v1/step01b.png" width="400"> |

2. Attach `int_camera_mount` to `HFSB5-2020-437` with 3 × `CBE5-10` (M5x10).

   <img src="images/arm/head_v1/step02.png" width="600">

3. Attach `gemini_335l` to `int_camera_mount` with 2 × `CBE4-8` (M4x8).

   <img src="images/arm/head_v1/step03.png" width="600">

> [!NOTE]
> This completes the assembly of the head (`head_v1`).

<img src="images/arm/head_v1/done.png" width="600">

### Arm unit

Attach the left and right arms to `HFSB6-6060-630`.

1. Attach 2 × `HFC6-6060-B` to the ends of `HFSB6-6060-630` (no screws needed).

   <img src="images/arm/arm_v1/step01.png" width="600">

Attach the **left and right arms**.

2. Attach the right arm (`open_int_arm_right`) to `HFSB6-6060-630` with 4 × `CBE6-14` (M6x14).
   Before you attach it, check that `J1_B_2` (the physical lock for `J1`) is in the position for the right arm (Right). The position is shown in the figures of "Arm Assembly" and "Final Assembly" in the assembly manual of open_int_arm_hardware.

   <img src="images/arm/arm_v1/step02.png" width="600">

3. Attach the left arm (`open_int_arm_left`) to `HFSB6-6060-630` with 4 × `CBE6-14` (M6x14).
   As with the right arm, check before you attach it that `J1_B_2` is in the position for the left arm (Left).

   <img src="images/arm/arm_v1/step03.png" width="600">

> [!NOTE]
> This completes the assembly of the arm unit.

<img src="images/arm/arm_v1/done.png" width="600">

## Overall assembly

### ORION (`orion_v1`)

Attach the torso to the base, then attach the pedestal, the arm unit, the arm boards, and the head to the torso in this order. Wire the whole robot, attach the covers, and install the battery last.

> [!WARNING]
> **Always attach the torso to the base with two or more people.** The torso is heavy and tall, and may tip over.
> At least one person must support the torso, and must not let go until all the screws are tightened.

1. Attach the torso (`torso_v1`) to the base (`base_v1`) with 4 × `CBE5-10` (M5x10).

   <img src="images/overall/orion_v1/step01.png" width="600">

2. Attach the assembled pedestal (`pedestal_v1`) to `slider_mount_front` of the torso with 6 × `CBE6-60` (M6x60).

   <img src="images/overall/orion_v1/step02.png" width="600">

3. Attach `HFSB6-6060-630` of the arm unit to `T_connector`, `L_connector`, and `L_connector_MIR` of the pedestal with 12 × `CBE6-10` (M6x10).

   <img src="images/overall/orion_v1/step03.png" width="600">

Attach the **arm boards**.

4. Attach `arm_board` to `arm_board_mount` with 2 × `CBE5-8` (M5x8). Make two of these sets.

   <img src="images/overall/orion_v1/step04.png" width="600">

5. Attach the 2 `arm_board_mount` with `arm_board` on them to the underside of `HFSB6-6060-630` with 4 × `CBE6-10` (M6x10).

   <img src="images/overall/orion_v1/step05.png" width="600">

6. Attach the head (`head_v1`) to `T_connector` with 2 × `CBE8-20` (M8x20).

   <img src="images/overall/orion_v1/step06.png" width="600">

**Before attaching the covers**, wire the whole robot following the [wiring manual](wiring_manual_en.md#whole-orion-orion_v1). Attach the covers once the wiring is done.

7. Attach `bottom_cover` to `cover_mount` from the back of the torso with 2 × `CBE3-10` (M3x10).

   <img src="images/overall/orion_v1/step07.png" width="600">

8. Attach `top_cover` to `cover_mount` and `cover_mount_top` from the back of the torso with 6 × `CBE3-10` (M3x10).

   <img src="images/overall/orion_v1/step08.png" width="600">

9. Attach `left_panel` to `base_frame` and the caster unit (`caster_unit`) with 12 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step09.png" width="600">

10. Attach `right_panel` to `base_frame` and the caster unit (`caster_unit`) with 12 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step10.png" width="600">

11. Attach 2 × `front_panel` to `base_frame` with 14 × `CBSA5-8` (M5x8) (the arms are omitted from the figure).

   <img src="images/overall/orion_v1/step11.png" width="600">

12. Attach `top_panel_left` to `base_frame` with 11 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step12.png" width="600">

13. Attach `top_panel_right` to `base_frame` with 11 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step13.png" width="600">

14. Attach `back_panel_center` to `base_frame` with 4 × `CBSA5-10` (M5x10).

   <img src="images/overall/orion_v1/step14.png" width="600">

15. Attach `back_panel_left` to `base_frame` and `charger_connector_unit` with 5 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step15.png" width="600">

16. Attach `back_panel_right` to `base_frame` with 7 × `CBSA5-8` (M5x8).

   <img src="images/overall/orion_v1/step16.png" width="600">

17. Attach `top_panel_center` to `base_frame` (no screws needed).

   <img src="images/overall/orion_v1/step17.png" width="600">

18. Finally, open `back_panel_center` at the rear of the base (it has a handle and hinges) and put the battery `SCiB_SIP_24_23` inside, on `base_frame`. Connect the battery cables following the [wiring manual](wiring_manual_en.md#3-power-on).

   <img src="images/overall/orion_v1/step18.png" width="600">

> [!NOTE]
> This completes the assembly of ORION (`orion_v1`).

<img src="images/overall/orion_v1/done.png" width="600">
