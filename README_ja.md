# ORION Hardware

[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue.svg)](LICENSE)

[English](README.md)

モバイルマニピュレータ **ORION** (**O**mnidirectional **R**obot for **I**ntelligent **O**bject Manipulatio**N**) のハードウェア設計データです。3D データ、基板、ハーネス、部品表、組立と配線の手順書を収録しています。

<img src="images/orion_v1.png" alt="ORION" width="800">

- **ベース**: [TidyBot++](https://tidybot2.github.io/docs/) のスワーブモジュール 4 台、バッテリー、PC、電装品
- **トルソー**: アームとヘッドを上下に動かすリニアアクチュエータ
- **アーム**: グリッパー付きの [OpenIntArm](https://github.com/sbintuitions/open_int_arm_hardware) 2 本

収録しているのはハードウェアのデータだけです。ソフトウェアは含みません。

## 仕様

| 項目 | 仕様 |
|---|---|
| 全高 | 1215 mm |
| ベース（幅 x 奥行 x 高さ） | 569 x 593 x 308 mm |
| 自由度 | 20: グリッパー 2、ベース 3（全方向移動）、トルソー 1、アーム 7 x 2 |
| 駆動 | スワーブモジュール 4 台（Kraken X60 モーター各 2 個） |
| トルソーのストローク | 785 mm |
| PC | AMD Ryzen 7 7735HS |
| カメラ | ヘッド: Orbbec Gemini 335L、ハンド: Intel RealSense D405 x 2 |
| LiDAR | 3D: Livox MID-360S、2D: LDROBOT LD06_LD x 2 |
| IMU | N100 |
| バッテリー | 東芝 SCiB SIP24-23 |
| 稼働時間 | 約 5 時間 |
| 充電入力 | DC 32 V |
| ネットワーク | Wi-Fi ルーター GL-BE3600 |

寸法は [`orion_v1.stp`](mechanical/orion_v1.stp) から求めた値です。高さは床からの値です。

## 内容

| パス | 内容 |
|---|---|
| [`manual/`](manual/) | 組立手順書と配線手順書（日本語、英語） |
| [`mechanical/`](mechanical/README.md) | ロボット全体の 3D データ、製作する部品のデータ、機械部品と機器の BOM |
| [`electrical/`](electrical/README.md) | 全体配線図、基板 7 種、ハーネス、電装の BOM。現在の版は、生産終了（EOL）の部品や新規設計非推奨の部品を含むため（[一覧](electrical/boards/README.md#parts)）、更新を予定しています |

各フォルダの README と BOM は英語です。

## 製作の流れ

1. **部品を用意します。** → [部品表](#部品表)
2. **基板を作ります。** → [`electrical/boards/`](electrical/boards/README.md)
3. **ケーブルを作ります。** → [`electrical/harness/`](electrical/harness/README.md)
4. **アームを組み立てます。** → [open_int_arm_hardware](https://github.com/sbintuitions/open_int_arm_hardware) の手順書
5. **ロボットを組み立て、配線します。** → [組立手順書](manual/assembly_manual_ja.md)。配線するところで [配線手順書](manual/wiring_manual_ja.md) を案内します。
6. **電源を入れます。** → 配線手順書の [電源を入れる](manual/wiring_manual_ja.md#3-電源を入れる)

## 部品表

| 用意するもの | BOM | データ |
|---|---|---|
| 製作する機械部品 | [ベース](mechanical/bom/base_manufacturing.md)、[トルソー](mechanical/bom/torso_manufacturing.md)、[アーム](mechanical/bom/arm_manufacturing.md) | [`mechanical/parts/`](mechanical/parts/) |
| 購入する機械部品、機器 | [ベース](mechanical/bom/base_off_the_shelf.md)、[トルソー](mechanical/bom/torso_off_the_shelf.md)、[アーム](mechanical/bom/arm_off_the_shelf.md) | - |
| 基板 | [基板の BOM](electrical/bom/README.md#circuit-boards) | [`electrical/boards/<board>/`](electrical/boards/) の `<board>_gerber.zip` |
| 自作するハーネス | [harness_custom.md](electrical/bom/harness_custom.md) | [`electrical/harness/drawings/`](electrical/harness/drawings/README.md) |
| 市販のケーブル、追加部品 | [harness_off_the_shelf.md](electrical/bom/harness_off_the_shelf.md) | - |

## 安全上の注意

> [!WARNING]
> ORION は 24 V のリチウムイオンバッテリー（22 Ah）を搭載し、大きな電流が流れます。短絡や誤配線は、火災、やけど、故障の原因になります。

- バッテリーと充電器は、配線手順書で指示があるまで接続しないでください。
- 充電器は、配線手順書のとおりに出力電圧を 32 V に合わせてから接続してください。
- ロボットを動かす前に非常停止が効くことを確認し、アームとベースの周りに人や物を近づけないでください。

## ライセンス

Copyright SoftBank Corp. 2026

[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) に記載があるものを除き、CERN Open Hardware Licence Version 2 - Strongly Reciprocal（`SPDX-License-Identifier: CERN-OHL-S-2.0`）で提供します。全文は [LICENSE](LICENSE) を参照してください。

ORION の元になった設計からの変更は、[CHANGES.txt](CHANGES.txt) に記録しています。

Source location: https://github.com/sbgisen/orion_hardware

製品名と会社名は各社のもので、部品を特定するためにだけ使用しています。本プロジェクトは各社と提携しておらず、各社の承認を受けたものでもありません。

## 免責

本設計は、CERN-OHL-S v2 の第 6 条のとおり、現状のまま無保証で提供します。使用する前に、設計、定格、安全性をご自身で確認し、ご自身の責任で使用してください。
