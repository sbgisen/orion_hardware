# 配線手順書

[English](wiring_manual_en.md)

本書では、ORION の配線の順番を説明します。
ケーブルを用意し、[組立手順書](assembly_manual_ja.md)の各所の案内に合わせて、[詳細配線図](../electrical/harness/wiring_detail.drawio.svg)を見ながらつなぎます。

見出しのユニット名は、組立手順書と同じです。
ケーブルは `cable_id` で示します。接続先、コネクタ、ピン、長さは、詳細配線図と [harness.csv](../electrical/harness/harness.csv) を参照してください。

> [!WARNING]
> **バッテリーと充電器は、[電源を入れる](#3-電源を入れる)まで接続しないでください。**
> あとで配線を触るときも、先に[バッテリーを外して](#バッテリーを外すとき)ください。

- [1. 準備する](#1-準備する)
- [2. 配線する](#2-配線する)
- [3. 電源を入れる](#3-電源を入れる)

## 1. 準備する

1. 基板を用意します。→ [基板の README](../electrical/boards/README.md)
2. ケーブルを用意し、両端に `cable_id` のラベルを貼ります。

   | ケーブル | 参照先 |
   |---|---|
   | 自作するケーブル | [図面](../electrical/harness/drawings/)、[部品表](../electrical/bom/harness_custom.md) |
   | 市販のケーブル | [購入品リスト](../electrical/bom/harness_off_the_shelf.md) |
   | 市販品を改造するケーブル、取り付けに注意が必要なケーブル | [ケーブルの改造・組立の補足](../electrical/harness/modification_manual_ja.md) |

3. 機器から出ている電線は裸線なので、コネクタを取り付けます。ピン番号は、つなぐ相手のケーブルに合わせます。
   XT60 と XT90 のはんだ部は、1 本ずつ熱収縮チューブで覆います（→ [共通の注意](../electrical/harness/modification_manual_ja.md#共通の注意)）。

   | 機器 | コネクタ | 相手のケーブル |
   |---|---|---|
   | DC-DC コンバータ 5 台の入力 | XT60H-M | `5v_dc_input`、`12v_dc_input_1`～`2`、`19v_dc_1`～`2` |
   | DC-DC コンバータ 5 台の出力 | XT60H-F.G.Y | `5v_dc_output`、`12v_dc_output_1`～`2`、`19v_dc_to_pc`、`pw_3d_lidar` |
   | スワーブモーター 8 台の電源 | XT90H-M.G.Y | `pw_swerve_1`～`8` |
   | エンコーダ 4 台の電源 | SMR-02V-B（ピン 1: 黒 GND、ピン 2: 赤 VCC） | `pw_encoder_1`～`4` |
   | スワーブモーター、エンコーダの CAN | SMR-02V-B、SMP-02V-BC（[スワーブの番号と CAN](#スワーブの番号と-can) を参照） | `swerve_can_1`～`4` |

4. 自作したケーブルとコネクタは、すべてテスターで極性と短絡を確認します。

### スワーブの番号と CAN

ベースを上から見た図です（図の上がロボットの前）。赤がモーター、緑がエンコーダの番号で、`cable_id` の番号と対応します。
たとえば、赤の 3 には `pw_swerve_3`、緑の 2 には `pw_encoder_2` をつなぎます。

<img src="images/wiring/swerve_numbers.png" width="600">

| モジュール | モーター（赤） | エンコーダ（緑） |
|---|---|---|
| 左前 | 1、2 | 1 |
| 左後 | 3、4 | 2 |
| 右前 | 5、6 | 3 |
| 右後 | 7、8 | 4 |

> [!NOTE]
> この番号は配線用です。**ソフトウェアで設定する ID（CAN ID）とは異なります。**

**CAN** は、`canivore` から終端抵抗まで、次の順に 1 列につなぎます。途中で枝分かれさせません。

| 順番 | モジュール | モジュール内の順番 | 次へつなぐケーブル |
|---|---|---|---|
| - | `canivore` | - | `swerve_can_4` |
| 1 | 左後 | モーター 4 → エンコーダ 2 → モーター 3 | `swerve_can_3` |
| 2 | 左前 | モーター 2 → エンコーダ 1 → モーター 1 | `swerve_can_2` |
| 3 | 右後 | モーター 7 → エンコーダ 4 → モーター 8 | `swerve_can_1` |
| 4 | 右前 | モーター 5 → エンコーダ 3 → モーター 6 | 120 Ω の終端抵抗 |

モーターとエンコーダからは、CAN の緑（CANL）と黄（CANH）が 2 本ずつ出ています。緑と黄を 1 本ずつ組にして、片方を入口（`canivore` に近い側）、もう片方を出口とし、次のものを取り付けます。

| 場所 | 取り付けるもの | 端子 | 数量 |
|---|---|---|---|
| 入口（モーター 8 台、エンコーダ 4 台） | SMR-02V-B | SYM-001T-P0.6(N) | 12 |
| 出口（モーター 6 以外） | SMP-02V-BC | SHF-001T-0.8BS | 11 |
| モーター 6 の出口 | 120 Ω の終端抵抗（緑と黄の間。はんだ部と抵抗の足は絶縁する） | - | 1 |

- コネクタのピンは、1 が緑（CANL）、2 が黄（CANH）です。
- モジュール内は、出口のコネクタを次の機器の入口に直接差し込みます。キャスターユニットを組み立てるときに済ませておきます。
- モジュールによってモーターの番号と終端抵抗の有無が違います。「左前」などのラベルを貼り、取り付ける位置を間違えないようにします。
- `swerve_can_1`～`3` は両端のコネクタの形が違います。合うほうの端を差し込みます。

> [!WARNING]
> エンコーダの電源（12 V）と CAN の入口は、同じ形のコネクタです。**`pw_encoder_1`～`4` を CAN の入口に差し込むと、機器が壊れるおそれがあります。**
> 電源側のコネクタに「12V」のラベルを貼り、差し込む前に電線の色（電源は赤と黒、CAN は緑と黄）を確認してください。

## 2. 配線する

各ユニットの組立が終わったら、次のケーブルをつなぎます。

### `base_electrical_panel_left`

- 電源: `pw_high_current_relay`、`pw_emi_filter_in`、`pw_emi_filter_out`、`pw_batt_ctrl`、`pw_batt_ctrl_charger`、`pw_mppt_pv`、`pw_mppt_batt`、`pw_mppt_load`
- 信号: `sig_batt_en`、`sig_power_sw`、`sig_high_current_relay`、`sig_low_current_relay`

### `base_electrical_panel_left_2`

`sig_estop` と `sig_power_button` を、スイッチの端子にはんだ付けします。→ [補足の 6 と 7](../electrical/harness/modification_manual_ja.md)
反対側は、ベース全体の配線でつなぎます。

### `base_electrical_panel_rear`

1. [端子台の割り当て図](../electrical/harness/terminal_block.drawio.svg)のとおりに、端子台へ短絡バーを取り付けます。
2. `12v_dc_output_1`、`12v_dc_output_2` をつなぎます。

### `base_electrical_panel_right_1`

このユニットの中だけでつなぐケーブルはありません。

### `base_electrical_panel_right_2`

`lan_pc`、`lan_wifi`、`sw_hub_usb`

### ベース全体（`base_v1`）

カバーを取り付ける前に配線します。

1. USB ハブ 2 台を PC に、USB アイソレータ 3 個を `usb_hub_2` に差し込みます。
2. 次のケーブルをつなぎます。

   - 充電口: `pw_charger_1`、`pw_charger_2`、`lan_charger`
   - DC-DC コンバータ: `5v_dc_input`、`5v_dc_output`、`12v_dc_input_1`、`12v_dc_input_2`、`19v_dc_1`、`19v_dc_2`、`19v_dc_to_pc`
   - スワーブ: `pw_swerve_1`～`8`、`pw_encoder_1`～`4`、`swerve_can_1`～`4`、`usb_swerve_can`（→ [番号の図](#スワーブの番号と-can)）
   - スイッチ、LED、パネルのコネクタ: `sig_estop`、`sig_power_button`、`sig_led_alarm`、`sig_led_level`、`lan_panel`、`usb_panel`
   - センサー: `usb_imu`、`sig_lidar_1`、`sig_lidar_2`、`usb_lidar_1`、`usb_lidar_2`

3. 次のケーブルは、**ベース側の端だけ**を先につなぎます。カバーを付けると手が届きにくくなるためです。反対側は、ORION 全体の配線でつなぎます。

   - バッテリー: `batt_pw`、`batt_1`、`batt_2`
   - アーム、トルソー: `pw_openarm_1`、`pw_openarm_2`、`pw_torso`、`usb_openarm_can`、`usb_photointerrupter`
   - センサー: `pw_3d_lidar`（`3d_lidar` とつながった 1 本のケーブル。LAN 側も `switching_hub` につなぐ）、`head_cam`、`hand_cam_1`、`hand_cam_2`

### トルソー全体（`torso_v1`）

カバーを取り付ける前に配線します。

`pw_stp_motor_driver`（ドライバ側の端）、`sig_stp_motor`、`step_driver_to_board`、`photo`

### ORION 全体（`orion_v1`）

`usb2canfd` と `linear_actuator` は `torso_cover` の中にあります。カバーを付けている場合は、外してから配線します。

1. ベースから出ているケーブルの反対側をつなぎます。

   - トルソー: `pw_torso`（`pw_stp_motor_driver` につなぐ）、`usb_openarm_can`、`usb_photointerrupter`
   - センサー: `3d_lidar`、`head_cam`、`hand_cam_1`、`hand_cam_2`

2. アームのケーブルをつなぎます: `pw_arm_left`、`pw_arm_right`、`sig_arm_left`、`sig_arm_right`
3. 動く部分のケーブルはケーブルキャリアに通し、可動範囲の端まで手で動かしても、引っ張られたり挟まれたりしないことを確認します。

バッテリーのケーブルは、まだつなぎません。

## 3. 電源を入れる

1. 詳細配線図と見比べて、つなぎ忘れとつなぎ間違いがないことを確認します。
2. `batt_pw` のバッテリー側の端で、VCC と GND が短絡していないことをテスターで確認します。
3. 主電源スイッチを OFF にし、非常停止ボタンを押しておきます。
4. バッテリーを、次の順につなぎます。**主電源スイッチは OFF のままにします。**
   1. `batt_terminal` の丸端子を、バッテリーの M6 端子に固定する（赤を ＋、黒を −。締付トルク 5.0～6.8 N·m）。固定したら、端子に絶縁キャップなどをかぶせる
   2. `batt_terminal` と `batt_pw` のコネクタをつなぐ
   3. バッテリー付属の終端アダプタを、バッテリーの OUT ハーネスに差し込む
   4. `batt_1` をつなぐ
   5. `batt_2` をつなぐ
5. 車輪を床から浮かせ、アームの周りに人や物がないことを確認します。
6. 主電源スイッチを ON にし、PC、ルーター、3D LiDAR に電源が入ることを確認します。
   入らない場合は、充電コントローラ（`solar_charge_controller`）の負荷出力（`load`）が ON になっているか、本体の画面で確認します。主電源のリレーは、この出力で動きます。
   負荷モードが `117`（Manual mode）のときは、本体の ENTER ボタンで ON / OFF を切り替えられます。ほかのモードになっている場合は、`117` に変えます。
7. 非常停止ボタンを解除し、スワーブ、アーム、トルソーに電源が入ることを確認します。
8. もう一度非常停止ボタンを押し、スワーブ、アーム、トルソーの電源が切れることを確認します。**切れない場合は使用を中止し、配線を確認してください。**
9. 先に[充電コントローラの設定](#充電コントローラの設定)を済ませてから、充電器をつなぎます。
   充電器には、スイッチング電源 S-600-36（定格 36 V、600 W）を、**出力電圧を 32 V に下げて**使います。ロボットにつなぐ前に、出力をテスターで測りながら、電源の電圧調整ねじで合わせます。
   **36 V のままつながないでください。** 基板の部品の定格を超えます。
   充電口（NL4MP-ST）は、`1+` と `2+` が ＋、`1-` と `2-` が − です。つなぐ前に、充電器側のプラグの極性をテスターで確認します。
10. 使い終わったら、主電源スイッチを OFF にします。ON のまま放置すると、バッテリーが過放電になり、使えなくなるおそれがあります。

異臭、発熱、異音があれば、すぐに非常停止ボタンを押して主電源スイッチを OFF にし、充電器を外してください。

### バッテリーを外すとき

1. 主電源スイッチを OFF にし、充電器を外します。
2. `batt_2`、`batt_1` を外します。
3. **最後に `batt_terminal` と `batt_pw` のコネクタ**を外します。`batt_terminal` は、バッテリーに付けたままで構いません。コネクタの端子は、ショートしないように絶縁します。

### 充電コントローラの設定

充電コントローラ（`solar_charge_controller`、EPEVER Tracer 2210AN）を、EPEVER の設定ソフト Solar Station Monitor の Control Parameter 画面で、次の値に設定します。
バッテリー SCiB SIP24-23 用の値です。**ほかのバッテリーには使わないでください。**

> [!IMPORTANT]
> 書き込む前にバッテリー（24 V）を接続して主電源スイッチを ON にし、Rated Voltage が `24.00V` と表示され、パラメータ欄の値が 26～29 V 台になっていることを確認してから入力してください。

| 項目 | 設定値 | 備考 |
|---|---|---|
| Battery Type | User | SCiB（LTO）に合わせた値を使うため |
| Battery Capacity | 22 Ah | |
| Temp. Compensation | 0 mV/℃/2V | 温度補償は使わない |
| Over Volt. Disconnect | 29.20 V | |
| Over Volt. Reconnect | 28.80 V | |
| Charging Limit Voltage | 28.80 V | |
| Equalize Voltage | 28.60 V | Boost と同じ値にし、均等化充電は使わない |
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

書き込んだら Read で読み戻し、すべての値が表と同じであることを確認します。

## ライセンス

Copyright SoftBank Corp. 2026

このフォルダのファイルは、CERN Open Hardware Licence Version 2 - Strongly Reciprocal（`SPDX-License-Identifier: CERN-OHL-S-2.0`）で提供します。全文は [LICENSE](../LICENSE) を参照してください。
本書は現状のまま、無保証で提供します。使用する前に、設計、定格、安全性をご自身で確認してください。
