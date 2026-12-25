# 組立手順書

[English](assembly_manual_en.md)

本書では、ORION の組立方（ねじによる組付）を説明します。
配線の手順は含みません。配線は、各所の案内に従い、[配線手順書](wiring_manual_ja.md)を参照して行ってください。

必要な部品は [BOM](../mechanical/bom/README.md) を参照してください。
ねじは `型番`（呼び径x長さ）の形で記載しています。
図では、その手順で取り付ける部品と、それまでに組んだ部品を示します。

> [!WARNING]
> **安全に十分気を付けて作業してください。**
> - 重い部品や長い部品があります。落下、転倒、手や指の挟み込みに注意し、保護手袋と安全靴を着用してください。
> - 作業は、平らで安定した広い場所で行ってください。組立途中のユニットは、倒れたり動いたりしないように支えてください。
> - **トルソーの組付けは、必ず 2 名以上で行ってください**（→ [全体の組立方](#全体の組立方)）。

> [!NOTE]
> 以下、特に断りのない限り、アルミフレームと他の部品をつなぐときは、フレームの溝に `HNTP5-5` または `HNTP6-6` のナットがあらかじめ挿入されているものとします。
> 溝にあとからナットを入れられない箇所があるため、フレームを組む前に、図を見て必要な数のナットを入れておいてください。

- [ベースモジュールの組立方](#ベースモジュールの組立方)
- [トルソーモジュールの組立方](#トルソーモジュールの組立方)
- [アームモジュールの組立方](#アームモジュールの組立方)
- [全体の組立方](#全体の組立方)

## ベースモジュールの組立方

ベースは、アルミフレームの骨組み（`base_frame`）に、キャスター、ウェイト、センサー、電装パネルを取り付けて組み立てます。
はじめに各サブアセンブリを組み、最後に統合します。
カバーは、ここではサブアセンブリまで組んでおき、ロボット全体の配線が終わってから取り付けます（[全体の組立方](#全体の組立方)）。

### `base_frame`

底面と上面の矩形フレームを別々に組み、縦のフレームでつないでから、板を取り付けます。

**底面のフレーム**を組みます。

1. `HFS5-2020-500` 4 個を `HFS5-2020-540-TPW` に ブラケット `HBLFSN5` 4 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。
   赤い数字は、フレームどうしの間の寸法（mm）です。外側の 2 本は、端をそろえます。

   <img src="images/base/base_frame/step01.png" width="600">

2. `HFS5-2020-540-TPW` を `HFS5-2020-500` に ブラケット `HBLFSN5` 4 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/base/base_frame/step02.png" width="600">

3. `HFS5-2020-210` を `HFS5-2020-540-TPW`、`HFS5-2020-500` に ブラケット `HBLFSN5` 4 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/base/base_frame/step03.png" width="600">

底面のフレームとは別に、**上面のフレーム**を組みます。

4. `HFS5-2020-500` 4 本を `HFS5-2020-540-TPW` に ブラケット `HBLFSN5` 6 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。
   赤い数字は、フレームどうしの間の寸法（mm）です。外側の 2 本は、端をそろえます。

   <img src="images/base/base_frame/step04.png" width="600">

5. `HFS5-2020-165-TPW` 2 個を `HFS5-2020-500` に ブラケット `HBLFSN5` 4 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/base/base_frame/step05.png" width="600">

**底面と上面のフレームをつなぎます。**

6. 縦のフレーム `HFS5-2020-180` 6 本を、底面のフレームに `CBE5-8`（M5x8）8 本、`HPTTS5` 2 個、ブラケット `HBLFSN5` 2 個、ブラケット `HBLFSNF5` 8 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/base/base_frame/step06.png" width="600">

7. 組んでおいた上面のフレームを縦のフレームの上に載せ、ブラケット `HBLFSNF5` 12 個で固定します。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/base/base_frame/step07.png" width="600">

**板を取り付けます。**

8. `battery_bottom_plate` を `HFS5-2020-500`、`HFS5-2020-540-TPW` に `CBSA5-6`（M5x6）4 本で取り付けます。

   <img src="images/base/base_frame/step08.png" width="600">

9. `base_torso_interface_plate` を `HFS5-2020-540-TPW`、`HFS5-2020-500`、`HFS5-2020-210` に `CBSA5-10`（M5x10）20 本で取り付けます。

   <img src="images/base/base_frame/step09.png" width="600">

> [!NOTE]
> これで `base_frame` の組立は完了です。

<img src="images/base/base_frame/done.png" width="600">

### キャスターユニット（`caster_unit`）

キャスターユニットは [TidyBot++ の Caster Module](https://tidybot2.github.io/docs/caster-modules/) を元にしています。
スワーブモジュール（MK4）本体の組立は、TidyBot++ と Swerve Drive Specialties の手順に従ってください。
モーターとエンコーダのケーブルには、[配線手順書](wiring_manual_ja.md#1-準備する)を参照して、あらかじめコネクタを取り付けておいてください。
3D プリント部品（Wheel Mount A / B）は TidyBot++ の [Caster Module.step](https://github.com/jimmyyhwu/tidybot2-resources/blob/main/STEP/Caster%20Module/Caster%20Module.step) から取り出して造形します。
`CANcoder` はキャスターモジュールの一部として取り付け済みとし、ここでは組み上がったキャスターモジュールにカバーを取り付ける手順のみ示します。これを 4 セット用意します。

1. `MK4_Swerve_Module_cover` を `tidybot_2_caster_module_base` に `CBE3-6`（M3x6）6 本で取り付けます。

   <img src="images/base/caster_unit/step01.png" width="600">

> [!NOTE]
> これで キャスターユニット（`caster_unit`）の組立は完了です。

<img src="images/base/caster_unit/done.png" width="600">

### `base_weight`

1. `GFW-302` 4 個を `base_bottom_plate_for_weight` に `CBE10-15`（M10x15）8 本で取り付けます。

   <img src="images/base/base_weight/step01.png" width="600">

> [!NOTE]
> これで `base_weight` の組立は完了です。

<img src="images/base/base_weight/done.png" width="600">

### `2d-lidar_unit`

これを 2 セット用意します。

1. `LD06_LD` を `ld06_ld_mount_2` に `CSPPNSA-SUS-TP2-16` 2 本で取り付けます。

   <img src="images/base/2d-lidar_unit/step01.png" width="600">

> [!NOTE]
> これで `2d-lidar_unit` の組立は完了です。

<img src="images/base/2d-lidar_unit/done.png" width="600">

### `base_imu`

1. `imu_n100` を `imu_n100_mount_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_imu/step01.png" width="600">

> [!NOTE]
> これで `base_imu` の組立は完了です。

<img src="images/base/base_imu/done.png" width="600">

### `base_usb_hub_mount`

これを 2 セット用意します。

1. `Anker_A7516` を `base_usb_hub_mount` に長辺方向からスライドして差し込みます。ねじは使わず、はめ合いの摩擦で保持します。

   <img src="images/base/base_usb_hub_mount/step01.png" width="600">

> [!NOTE]
> これで `base_usb_hub_mount` の組立は完了です。

<img src="images/base/base_usb_hub_mount/done.png" width="600">

### `charger_connector_unit`

1. `NL4MP-ST` を `charge_connector_mount` に `HFBCM3-8`（M3x8）2 本で取り付けます。

   <img src="images/base/charger_connector_unit/step01.png" width="600">

2. `charger_connector_base` を `charge_connector_mount` に `CBSA3-10`（M3x10）4 本で取り付けます。

   <img src="images/base/charger_connector_unit/step02.png" width="600">

> [!NOTE]
> これで `charger_connector_unit` の組立は完了です。

<img src="images/base/charger_connector_unit/done.png" width="600">

### `base_electrical_panel_left`

1. `charge_transfer_delay_relay` を `base_electrical_panel_left_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step01.png" width="600">

2. `high_current_relay` を `base_electrical_panel_left_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step02.png" width="600">

3. `battery_controller` を `base_electrical_panel_left_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step03.png" width="600">

4. `low_current_relay` を `base_electrical_panel_left_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step04.png" width="600">

5. `switch_connector` を `base_electrical_panel_left_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step05.png" width="600">

6. `RSEN-2030` を `base_electrical_panel_left_plate` に `CBE4-6`（M4x6）2 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step06.png" width="600">

7. `Tracer2210AN_mount_plate` を `base_electrical_panel_left_plate` に `CBE4-6`（M4x6）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step07.png" width="600">

8. `Tracer2210AN` を `Tracer2210AN_mount_plate` に `CBE4-6`（M4x6）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_left/step08.png" width="600">

> [!NOTE]
> これで `base_electrical_panel_left` の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#base_electrical_panel_left)を参照して、このユニットの配線を行ってください。

<img src="images/base/base_electrical_panel_left/done.png" width="600">

### `base_electrical_panel_left_2`

1. `AB6E-3BV02PRM` を `base_electrical_panel_left_2_plate` の取付穴に取り付けます（ねじ止めは不要です）。

   <img src="images/base/base_electrical_panel_left_2/step01.png" width="600">

2. `Pten_2NO2NC_metal_button` を `base_electrical_panel_left_2_plate` の取付穴に取り付けます（ねじ止めは不要です）。

   <img src="images/base/base_electrical_panel_left_2/step02.png" width="600">

3. `M24_panel_connector_LAN` を `base_electrical_panel_left_2_plate` の取付穴に取り付けます（ねじ止めは不要です）。

   <img src="images/base/base_electrical_panel_left_2/step03.png" width="600">

4. `M24_panel_connector_USB-C` を `base_electrical_panel_left_2_plate` の取付穴に取り付けます（ねじ止めは不要です）。

   <img src="images/base/base_electrical_panel_left_2/step04.png" width="600">

5. `LED_Indicator_mount` を `base_electrical_panel_left_2_plate` に `CBE3-6`（M3x6）3 本で取り付けます。

   <img src="images/base/base_electrical_panel_left_2/step05.png" width="600">

6. `led_indicator` を `LED_Indicator_mount` に `CBE3-6`（M3x6）4 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_electrical_panel_left_2/step06a.png" width="400"> | <img src="images/base/base_electrical_panel_left_2/step06b.png" width="400"> |

> [!NOTE]
> これで `base_electrical_panel_left_2` の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#base_electrical_panel_left_2)を参照して、このユニットの配線を行ってください。

<img src="images/base/base_electrical_panel_left_2/done.png" width="600">

### `base_electrical_panel_rear`

1. `RC8-36S1225` 2 個を `base_electrical_panel_rear_plate` に `CBE4-6`（M4x6）8 本で取り付けます。

   <img src="images/base/base_electrical_panel_rear/step01.png" width="600">

2. `T20C12` を `base_electrical_panel_rear_plate` に `CBE4-15`（M4x15）2 本で取り付けます。

   <img src="images/base/base_electrical_panel_rear/step02.png" width="600">

> [!NOTE]
> これで `base_electrical_panel_rear` の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#base_electrical_panel_rear)を参照して、このユニットの配線を行ってください。

<img src="images/base/base_electrical_panel_rear/done.png" width="600">

### `base_electrical_panel_right_1`

1. `WG9-40S1915` 2 個を `base_electrical_panel_right_plate_1` に `CBE4-6`（M4x6）8 本で取り付けます。

   <img src="images/base/base_electrical_panel_right_1/step01.png" width="600">

2. `WG8-60S0510` を `base_electrical_panel_right_plate_1` に `CBE4-6`（M4x6）2 本で取り付けます。

   <img src="images/base/base_electrical_panel_right_1/step02.png" width="600">

> [!NOTE]
> これで `base_electrical_panel_right_1` の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#base_electrical_panel_right_1)を参照して、このユニットの配線を行ってください。

<img src="images/base/base_electrical_panel_right_1/done.png" width="600">

### `base_electrical_panel_right_2`

各機器は、マウントブロックで板に押さえ付けて固定します。機器を置いてから、その上からマウントブロックをねじ止めします。

1. `NiPoGi_7735HS` を `base_electrical_panel_right_2_plate` の所定の位置に置きます。

   <img src="images/base/base_electrical_panel_right_2/step01.png" width="600">

2. `NiPoGi_7735HS_mount_block` で `NiPoGi_7735HS` を押さえ、`base_electrical_panel_right_2_plate` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/base_electrical_panel_right_2/step02.png" width="600">

3. `LAN-GIGAC503BK` を所定の位置に置きます。

   <img src="images/base/base_electrical_panel_right_2/step03.png" width="600">

4. `LAN-GIGAC503BK_mount_block` で `LAN-GIGAC503BK` を押さえ、`base_electrical_panel_right_2_plate` に `CBE3-10`（M3x10）4 本、`LBNR3` 4 個で取り付けます。

   <img src="images/base/base_electrical_panel_right_2/step04.png" width="600">

5. `GL-BE3600` を所定の位置に置きます。

   <img src="images/base/base_electrical_panel_right_2/step05.png" width="600">

6. `GL-BE3600_mount_block` で `GL-BE3600` を押さえ、`base_electrical_panel_right_2_plate` に `CBE3-10`（M3x10）3 本、`LBNR3` 3 個で取り付けます。

   <img src="images/base/base_electrical_panel_right_2/step06.png" width="600">

7. `CANivore` を `base_electrical_panel_right_2_plate`、`NiPoGi_7735HS_mount_block` に `CBE3-25`（M3x25）2 本で取り付けます。

   <img src="images/base/base_electrical_panel_right_2/step07.png" width="600">

> [!NOTE]
> これで `base_electrical_panel_right_2` の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#base_electrical_panel_right_2)を参照して、このユニットの配線を行ってください。

<img src="images/base/base_electrical_panel_right_2/done.png" width="600">

### `back_panel_center`

1. マグネット `HXNN6-6` を `magnet_holder_2` に 1 個ずつ差し込みます（2 組）。差し込んだら、マグネットが抜けないようにグルーガンで固定します。

   <img src="images/base/back_panel_center/step01.png" width="600">

2. マグネットを固定した `magnet_holder_2` 2 個を `back_panel_center` に `CBE3-8`（M3x8）4 本で取り付けます。

   <img src="images/base/back_panel_center/step02.png" width="600">

3. `HHPSNT5-PSEP3` 2 個を `back_panel_center` に `CBSA5-8`（M5x8）4 本、`SQN5-40-25` 2 個で取り付けます。

   <img src="images/base/back_panel_center/step03.png" width="600">

4. `C-UPCA90` を `back_panel_center` に `CBE6-15`（M6x15）2 本、`LBNR6` 2 個で取り付けます。

   <img src="images/base/back_panel_center/step04.png" width="600">

5. `hinge_mount` 2 個を配置します。

   <img src="images/base/back_panel_center/step05.png" width="600">

> [!NOTE]
> これで `back_panel_center` の組立は完了です。

<img src="images/base/back_panel_center/done.png" width="600">

### `back_panel_left`

1. マグネット `HXNN6-6` を `magnet_holder_2` に差し込みます。差し込んだら、マグネットが抜けないようにグルーガンで固定します。
   マグネットは、`back_panel_center` に入れたマグネットと吸着する向き（向かい合う面が異なる極になる向き）で差し込みます。差し込む前に、`back_panel_center` のマグネットに近づけて確かめてください。

   <img src="images/base/back_panel_left/step01.png" width="600">

2. マグネットを固定した `magnet_holder_2` を `back_panel_left` に `CBE3-8`（M3x8）2 本で取り付けます。

   <img src="images/base/back_panel_left/step02.png" width="600">

> [!NOTE]
> これで `back_panel_left` の組立は完了です。

<img src="images/base/back_panel_left/done.png" width="600">

### `back_panel_right`

1. マグネット `HXNN6-6` を `magnet_holder_2` に差し込みます。差し込んだら、マグネットが抜けないようにグルーガンで固定します。
   マグネットは、`back_panel_center` に入れたマグネットと吸着する向き（向かい合う面が異なる極になる向き）で差し込みます。差し込む前に、`back_panel_center` のマグネットに近づけて確かめてください。

   <img src="images/base/back_panel_right/step01.png" width="600">

2. マグネットを固定した `magnet_holder_2` を `back_panel_right` に `CBE3-8`（M3x8）2 本で取り付けます。

   <img src="images/base/back_panel_right/step02.png" width="600">

> [!NOTE]
> これで `back_panel_right` の組立は完了です。

<img src="images/base/back_panel_right/done.png" width="600">

### `top_panel_center`

1. `top_panel_center_holder` を `top_panel_center` に `CBE3-8`（M3x8）3 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/base/top_panel_center/step01a.png" width="400"> | <img src="images/base/top_panel_center/step01b.png" width="400"> |

2. `C-UPCA90` を `top_panel_center` に `CBE6-15`（M6x15）2 本、`LBNR6` 2 個で取り付けます。

   <img src="images/base/top_panel_center/step02.png" width="600">

> [!NOTE]
> これで `top_panel_center` の組立は完了です。

<img src="images/base/top_panel_center/done.png" width="600">

### ベース全体（`base_v1`）

ここまでに組んだサブアセンブリを `base_frame` に取り付けます。カバーとバッテリー `SCiB_SIP_24_23` は、全体の組立で取り付けます。

1. `base_weight` を `base_frame` に `CBE5-10`（M5x10）10 本で取り付けます。

   <img src="images/base/base_v1/step01.png" width="600">

2. キャスターユニット（`caster_unit`） 4 個を `base_frame` に `CBE5-10`（M5x10）24 本、`CBE5-15`（M5x15）8 本で取り付けます。

   <img src="images/base/base_v1/step02.png" width="600">

3. `base_imu` を `base_frame` に `CBE5-8`（M5x8）4 本で取り付けます。

   <img src="images/base/base_v1/step03.png" width="600">

4. `base_electrical_panel_left` を `base_frame` に `CBE5-6`（M5x6）4 本で取り付けます。

   <img src="images/base/base_v1/step04.png" width="600">

5. `base_electrical_panel_left_2` を `base_frame` に `CBE5-6`（M5x6）4 本で取り付けます。

   <img src="images/base/base_v1/step05.png" width="600">

6. `base_electrical_panel_rear` を `base_frame` に `CBE5-6`（M5x6）4 本で取り付けます。

   <img src="images/base/base_v1/step06.png" width="600">

7. `base_electrical_panel_right_1` を `base_frame` に `CBE5-6`（M5x6）4 本で取り付けます。

   <img src="images/base/base_v1/step07.png" width="600">

8. `base_electrical_panel_right_2` を `base_frame` に `CBE5-6`（M5x6）4 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_v1/step08a.png" width="400"> | <img src="images/base/base_v1/step08b.png" width="400"> |

9. `base_usb_hub_mount` を `base_frame`、キャスターユニット（`caster_unit`） に `CBE5-8`（M5x8）2 本で取り付けます。

   <img src="images/base/base_v1/step09.png" width="600">

10. `base_usb_hub_mount` を `base_frame` に `CBE5-8`（M5x8）2 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/base/base_v1/step10a.png" width="400"> | <img src="images/base/base_v1/step10b.png" width="400"> |

11. `charger_connector_unit` を `base_frame` に `CBSA5-6`（M5x6）9 本で取り付けます。

   <img src="images/base/base_v1/step11.png" width="600">

12. `2d-lidar_unit` 2 個を `base_frame` に `CBE5-8`（M5x8）8 本で取り付けます。

   <img src="images/base/base_v1/step12.png" width="600">

13. `cable_tie_base` 2 個を、`2d-lidar_unit` の横で `base_frame` の下面に `CBSA5-8`（M5x8）4 本で取り付けます。

   <img src="images/base/base_v1/step13.png" width="600">

14. `LD06_LD` を USB ハブにつなぐ USB シリアル変換基板 `ld06_usb_serial` 2 個を、`cable_tie_base` に結束バンドで固定します。

   <img src="images/base/base_v1/step14.png" width="600">

> [!NOTE]
> これで ベース全体（`base_v1`）の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#ベース全体base_v1)を参照して、このモジュールの配線を行ってください。
> カバーは、ロボット全体の配線が終わってから取り付けます。

<img src="images/base/base_v1/done.png" width="600">

## トルソーモジュールの組立方

トルソーは、リニアアクチュエータ `FSL80-C7L10-E800-BD-B60102-V2` を支えるフレーム（`fsl80_mount_frame`）に、電装パネル、センサー、カバーの取付部品を取り付けて組み立てます。
カバー（`top_cover`、`bottom_cover`）は、ロボット全体の配線が終わってから取り付けます（[全体の組立方](#全体の組立方)）。

### `fsl80_mount_frame`

底面と、リニアアクチュエータの背面に沿う縦のフレームを別々に組み、最後につなぎます。

**底面**を組みます。

1. `HFS5-2020-207`、`HFS5-2020-67`、`HFS5-2040-218` 2 個を `torso_bottom_plate` に `CBSA5-8`（M5x8）27 本、ブラケット `HBLFSN5` 4 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/fsl80_mount_frame/step01a.png" width="400"> | <img src="images/torso/fsl80_mount_frame/step01b.png" width="400"> |

底面とは別に、リニアアクチュエータの背面に沿う**縦のフレーム**を組みます。

2. `HFS5-2020-990` に `HFS5-2020-107-Z6-XA24.5-XB82.5` 4 本を ブラケット `HBLFSN5` 7 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。
   赤い数字は、フレームどうしの間と、フレームの端までの寸法（mm）です。間隔は等間隔ではありません。一番上の 1 本は、上端をそろえます。ずれていると、後でリニアアクチュエータの穴が合いません。

   <img src="images/torso/fsl80_mount_frame/step02.png" width="600">

3. `HFS5-2020-990` を `HFS5-2020-107-Z6-XA24.5-XB82.5` に ブラケット `HBLFSN5` 7 個で取り付けます。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   <img src="images/torso/fsl80_mount_frame/step03.png" width="600">

**底面と縦のフレームをつなぎます。**

4. 組んでおいた縦のフレームを底面のフレームの上に立て、ブラケット `HBLFSN5` 4 個で固定します。
   ブラケットはそれぞれ `CBE5-10`（M5x10）2 本と `HNTP5-5` 2 個で固定します。

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/fsl80_mount_frame/step04a.png" width="400"> | <img src="images/torso/fsl80_mount_frame/step04b.png" width="400"> |

5. `HFBL30A5-2020-100` 2 個を `HFS5-2040-218`、`HFS5-2020-990` に `CBE5-10`（M5x10）4 本で取り付けます。

   <img src="images/torso/fsl80_mount_frame/step05.png" width="600">

> [!NOTE]
> これで `fsl80_mount_frame` の組立は完了です。

<img src="images/torso/fsl80_mount_frame/done.png" width="600">

### `torso_electrical_panel_a`

1. `2CH CANFD` を `torso_electrical_panel_plate_a` の所定の位置に置きます。

   <img src="images/torso/torso_electrical_panel_a/step01.png" width="600">

2. `2CH_CANFD_mount` で `2CH CANFD` を押さえ、`torso_electrical_panel_plate_a` に `CBE3-10`（M3x10）4 本で取り付けます。

   <img src="images/torso/torso_electrical_panel_a/step02.png" width="600">

> [!NOTE]
> これで `torso_electrical_panel_a` の組立は完了です。

<img src="images/torso/torso_electrical_panel_a/done.png" width="600">

### `torso_electrical_panel_b`

1. `arduino_board_for_linear_actuator_case` を `torso_electrical_panel_plate_b` に `CBE3-10`（M3x10）4 本で取り付けます。

   <img src="images/torso/torso_electrical_panel_b/step01.png" width="600">

2. `linear_actuator`（直動アクチュエータ用の基板）を `arduino_board_for_linear_actuator_case` に `CBE3-6`（M3x6）4 本で取り付けます。

   <img src="images/torso/torso_electrical_panel_b/step02.png" width="600">

3. `WANTAI_DQ542MA` を `torso_electrical_panel_plate_b` に `CBE3-20`（M3x20）4 本で取り付けます。

   <img src="images/torso/torso_electrical_panel_b/step03.png" width="600">

> [!NOTE]
> これで `torso_electrical_panel_b` の組立は完了です。

<img src="images/torso/torso_electrical_panel_b/done.png" width="600">

### トルソー全体（`torso_v1`）

1. `FSL80-C7L10-E800-BD-B60102-V2` を `fsl80_mount_frame` に `CBE6-20`（M6x20）8 本で取り付けます。
   ボルトは `HFS5-2020-107-Z6-XA24.5-XB82.5` の穴に通し、`FSL80-C7L10-E800-BD-B60102-V2` 背面のナットに締め付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step01a.png" width="400"> | <img src="images/torso/torso_v1/step01b.png" width="400"> |

2. `slider_mount_front` を `FSL80-C7L10-E800-BD-B60102-V2` のスライダー前面のブロックに `CBE5-10`（M5x10）6 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step02a.png" width="400"> | <img src="images/torso/torso_v1/step02b.png" width="400"> |

3. `torso_electrical_panel_a` を `fsl80_mount_frame` に `CBE5-10`（M5x10）4 本で取り付けます。

   <img src="images/torso/torso_v1/step03.png" width="600">

4. `torso_electrical_panel_b` を `fsl80_mount_frame`、`torso_electrical_panel_a` に `CBE5-10`（M5x10）4 本で取り付けます。

   <img src="images/torso/torso_v1/step04.png" width="600">

5. `torso_zero_point_marker` を `fsl80_mount_frame` に `CBE5-10`（M5x10）2 本で取り付けます。

   <img src="images/torso/torso_v1/step05.png" width="600">

ケーブルキャリア `C-MSU15-30-28-29` は、先に `torso_cable_carrier_mount` に取り付けてから、トルソーに取り付けます。

6. `C-MSU15-30-28-29` を `torso_cable_carrier_mount` に `HFBCM3-8`（M3x8）4 本で取り付けます。

   <img src="images/torso/torso_v1/step06.png" width="600">

7. `C-MSU15-30-28-29` を取り付けた `torso_cable_carrier_mount` を `fsl80_mount_frame` に `CBE5-10`（M5x10）2 本で取り付けます。

   <img src="images/torso/torso_v1/step07.png" width="600">

`MID-360S` は、先に `mid360_mount` に取り付けてから、トルソーに取り付けます。

8. `MID-360S` を `mid360_mount` に `CBE3-6`（M3x6）4 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/torso/torso_v1/step08a.png" width="400"> | <img src="images/torso/torso_v1/step08b.png" width="400"> |

9. `MID-360S` を取り付けた `mid360_mount` を `fsl80_mount_frame`、`FSL80-C7L10-E800-BD-B60102-V2` に `CBE5-10`（M5x10）2 本で取り付けます。

   <img src="images/torso/torso_v1/step09.png" width="600">

フォトインタラプタ `PM-T65W` は、先に `torso_PM-T65W_mount` に取り付けてから、トルソーに取り付けます。

10. `PM-T65W` を `torso_PM-T65W_mount` に `CBE3-8`（M3x8）2 本で取り付けます。

   <img src="images/torso/torso_v1/step10.png" width="600">

11. `PM-T65W` を取り付けた `torso_PM-T65W_mount` を `FSL80-C7L10-E800-BD-B60102-V2` に `CBE4-8`（M4x8）2 本で取り付けます。

   <img src="images/torso/torso_v1/step11.png" width="600">

ケーブルキャリア `C-MSU15-30-28-29` は、先に `torso_cable_carrier_mount_front` に取り付けてから、トルソーに取り付けます。

12. `C-MSU15-30-28-29` を `torso_cable_carrier_mount_front` に `HFBCM3-8`（M3x8）4 本で取り付けます。

   <img src="images/torso/torso_v1/step12.png" width="600">

13. `C-MSU15-30-28-29` を取り付けた `torso_cable_carrier_mount_front` を `FSL80-C7L10-E800-BD-B60102-V2` に `CBE4-8`（M4x8）2 本で取り付けます。

   <img src="images/torso/torso_v1/step13.png" width="600">

14. カバーの取付部品 `cover_mount` 4 個と `cover_mount_top` を `fsl80_mount_frame` に `CBE5-10`（M5x10）10 本で取り付けます。

   <img src="images/torso/torso_v1/step14.png" width="600">

> [!NOTE]
> これで トルソー全体（`torso_v1`）の組立は完了です。
> 続けて、[配線手順書](wiring_manual_ja.md#トルソー全体torso_v1)を参照して、このモジュールの配線を行ってください。
> カバー（`top_cover`、`bottom_cover`）は、ロボット全体の配線が終わってから取り付けます。

<img src="images/torso/torso_v1/done.png" width="600">

## アームモジュールの組立方

左右のアームとグリッパーは [open_int_arm_hardware](https://github.com/sbintuitions/open_int_arm_hardware) の [組立手順書](https://github.com/sbintuitions/open_int_arm_hardware/blob/main/manual/assembly_manual_ja.md) に従って組み立ててください。
ORION では OpenIntArm の台座を使わないため、必要な作業は次のとおりです。

| open_int_arm_hardware の組立手順書 | ORION での作業 |
|---|---|
| 「アームの組み立て方」 | 実施 |
| 「グリッパーの組み立て方」 | 実施 |
| 「全体の組み立て方」の手順 1（グリッパーの取り付け） | 実施 |
| 「台座の組み立て方」 | **不要** |
| 「全体の組み立て方」の手順 2（台座への取り付け） | **不要**（[アームユニット](#アームユニット)の手順 2、3 で ORION の台座に取り付けます） |

ここでは、ORION の台座、ヘッド、およびそれらの取り付けを説明します。

### 台座（`pedestal_v1`）

ここでは、アームの台座を組みます。

1. `T_connector` を `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` に `CBE6-10`（M6x10）8 本で取り付けます。

   <img src="images/arm/pedestal_v1/step01.png" width="600">

2. `L_connector_MIR` を `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` に `CBE6-10`（M6x10）4 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/arm/pedestal_v1/step02a.png" width="400"> | <img src="images/arm/pedestal_v1/step02b.png" width="400"> |

3. `L_connector` を `HFSB6-6060-122-RTP-Z6-XA15-XB61-XC107` に `CBE6-10`（M6x10）4 本で取り付けます。

   <img src="images/arm/pedestal_v1/step03.png" width="600">

> [!NOTE]
> これで 台座（`pedestal_v1`）の組立は完了です。

<img src="images/arm/pedestal_v1/done.png" width="600">

### ヘッド（`head_v1`）

1. `HFSB5-2020-437` を `head_base` に `CBE5-10`（M5x10）6 本で取り付けます。

   |  |  |
   |:--:|:--:|
   | <img src="images/arm/head_v1/step01a.png" width="400"> | <img src="images/arm/head_v1/step01b.png" width="400"> |

2. `int_camera_mount` を `HFSB5-2020-437` に `CBE5-10`（M5x10）3 本で取り付けます。

   <img src="images/arm/head_v1/step02.png" width="600">

3. `gemini_335l` を `int_camera_mount` に `CBE4-8`（M4x8）2 本で取り付けます。

   <img src="images/arm/head_v1/step03.png" width="600">

> [!NOTE]
> これで ヘッド（`head_v1`）の組立は完了です。

<img src="images/arm/head_v1/done.png" width="600">

### アームユニット

`HFSB6-6060-630` に、左右のアームを取り付けます。

1. `HFSB6-6060-630` の両端に `HFC6-6060-B` 2 個を取り付けます（ねじ止めは不要です）。

   <img src="images/arm/arm_v1/step01.png" width="600">

**左右のアーム**を取り付けます。

2. 右アーム（`open_int_arm_right`）を `HFSB6-6060-630` に `CBE6-14`（M6x14）4 本で取り付けます。
   取り付ける前に、`J1_B_2`（`J1` の物理ロック）が右腕用（Right）の位置に付いていることを確認してください。位置は、open_int_arm_hardware の組立手順書の「アームの組み立て方」と「全体の組み立て方」の図で確認できます。

   <img src="images/arm/arm_v1/step02.png" width="600">

3. 左アーム（`open_int_arm_left`）を `HFSB6-6060-630` に `CBE6-14`（M6x14）4 本で取り付けます。
   右アームと同じく、`J1_B_2` が左腕用（Left）の位置に付いていることを、取り付ける前に確認してください。

   <img src="images/arm/arm_v1/step03.png" width="600">

> [!NOTE]
> これで アームユニットの組立は完了です。

<img src="images/arm/arm_v1/done.png" width="600">

## 全体の組立方

### ORION 全体（`orion_v1`）

ベースにトルソーを取り付け、トルソーに台座、アームユニット、アーム用基板、ヘッドを順に取り付けます。ロボット全体の配線を行ってからカバーを取り付け、最後にバッテリーを入れます。

> [!WARNING]
> **トルソーのベースへの組付けは、必ず 2 名以上で行ってください。** トルソーは重く背が高いため、倒れるおそれがあります。
> 1 名以上がトルソーを支え、ねじをすべて締め終わるまで手を離さないでください。

1. トルソー（`torso_v1`）を ベース（`base_v1`）に `CBE5-10`（M5x10）4 本で取り付けます。

   <img src="images/overall/orion_v1/step01.png" width="600">

2. 組んでおいた台座（`pedestal_v1`）を、トルソーの `slider_mount_front` に `CBE6-60`（M6x60）6 本で取り付けます。

   <img src="images/overall/orion_v1/step02.png" width="600">

3. アームユニットの `HFSB6-6060-630` を、台座の `T_connector`、`L_connector`、`L_connector_MIR` に `CBE6-10`（M6x10）12 本で取り付けます。

   <img src="images/overall/orion_v1/step03.png" width="600">

**アーム用の基板**を取り付けます。

4. `arm_board` を `arm_board_mount` に `CBE5-8`（M5x8）2 本で取り付けたものを、2 セット用意します。

   <img src="images/overall/orion_v1/step04.png" width="600">

5. `arm_board` を取り付けた `arm_board_mount` 2 個を `HFSB6-6060-630` の下面に `CBE6-10`（M6x10）4 本で取り付けます。

   <img src="images/overall/orion_v1/step05.png" width="600">

6. ヘッド（`head_v1`）を `T_connector` に `CBE8-20`（M8x20）2 本で取り付けます。

   <img src="images/overall/orion_v1/step06.png" width="600">

**カバーを取り付ける前に**、[配線手順書](wiring_manual_ja.md#orion-全体orion_v1)を参照して、ロボット全体の配線を行ってください。配線が終わったら、カバーを取り付けます。

7. `bottom_cover` を、トルソーの背面から `cover_mount` に `CBE3-10`（M3x10）2 本で取り付けます。

   <img src="images/overall/orion_v1/step07.png" width="600">

8. `top_cover` を、トルソーの背面から `cover_mount`、`cover_mount_top` に `CBE3-10`（M3x10）6 本で取り付けます。

   <img src="images/overall/orion_v1/step08.png" width="600">

9. `left_panel` を `base_frame`、キャスターユニット（`caster_unit`）に `CBSA5-8`（M5x8）12 本で取り付けます。

   <img src="images/overall/orion_v1/step09.png" width="600">

10. `right_panel` を `base_frame`、キャスターユニット（`caster_unit`）に `CBSA5-8`（M5x8）12 本で取り付けます。

   <img src="images/overall/orion_v1/step10.png" width="600">

11. `front_panel` 2 個を `base_frame` に `CBSA5-8`（M5x8）14 本で取り付けます（図ではアームを省略しています）。

   <img src="images/overall/orion_v1/step11.png" width="600">

12. `top_panel_left` を `base_frame` に `CBSA5-8`（M5x8）11 本で取り付けます。

   <img src="images/overall/orion_v1/step12.png" width="600">

13. `top_panel_right` を `base_frame` に `CBSA5-8`（M5x8）11 本で取り付けます。

   <img src="images/overall/orion_v1/step13.png" width="600">

14. `back_panel_center` を `base_frame` に `CBSA5-10`（M5x10）4 本で取り付けます。

   <img src="images/overall/orion_v1/step14.png" width="600">

15. `back_panel_left` を `base_frame`、`charger_connector_unit` に `CBSA5-8`（M5x8）5 本で取り付けます。

   <img src="images/overall/orion_v1/step15.png" width="600">

16. `back_panel_right` を `base_frame` に `CBSA5-8`（M5x8）7 本で取り付けます。

   <img src="images/overall/orion_v1/step16.png" width="600">

17. `top_panel_center` を `base_frame` に取り付けます（ねじ止めは不要です）。

   <img src="images/overall/orion_v1/step17.png" width="600">

18. 最後に、ベース後面の `back_panel_center`（取っ手と蝶番で開閉できます）を開け、バッテリー `SCiB_SIP_24_23` を中に入れて `base_frame` の上に載せます。バッテリーのケーブルは、[配線手順書](wiring_manual_ja.md#3-電源を入れる)を参照して接続してください。

   <img src="images/overall/orion_v1/step18.png" width="600">

> [!NOTE]
> これで ORION 全体（`orion_v1`）の組立は完了です。

<img src="images/overall/orion_v1/done.png" width="600">
