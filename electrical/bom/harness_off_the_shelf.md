# Off-the-shelf and additional parts BOM

Off-the-shelf cables and additional parts. The shops are examples; buy the products wherever you like.
See [modification_manual_en.md](../harness/modification_manual_en.md) ([Japanese](../harness/modification_manual_ja.md)) for the modification procedure.

- USB cables are USB 3.0 or higher (USB 3.2 where possible). Devices with a USB 2.0 Micro-B / B port use a USB 2.0 cable, because a USB 3.0 plug does not fit. Other USB 2.0 cables are marked in `Item`.
- `-` in `Qty` means that the part is already counted in the [mechanical BOM](../../mechanical/bom/base_off_the_shelf.md). Do not buy it twice.
- Each product is the shortest one that is at least as long as `length_mm` in `harness.csv`.

## 1. Off-the-shelf cables (cots)

| cable_id | Item | Manufacturer | MPN | Required length [mm] | Product length [mm] | Qty | Example shop | Notes |
|---|---|---|---|---|---|---|---|---|
| hand_cam_1 | USB-A - Micro-B (USB 3.0) cable | - | - | 3000 | 3000 | 1 | [amzn.asia](https://amzn.asia/d/02YNx5Yr) | RealSense D405 has a USB 3.0 Micro-B port |
| hand_cam_2 | USB-A - Micro-B (USB 3.0) cable | - | - | 3000 | 3000 | 1 | [amzn.asia](https://amzn.asia/d/02YNx5Yr) | RealSense D405 has a USB 3.0 Micro-B port |
| head_cam | USB 5Gbps active repeater cable (USB-A male - USB-A female) | Sanwa Supply | KB-USB-R303N | 2500 | 3000 | 1 | [monotaro.com](https://www.monotaro.com/s/q-KB-USB-R303N/) | Active (repeater IC) so 5Gbps is kept over 3 m. Use with the USB-A - USB-C cable below. The cable that comes with the Gemini 335L cannot be used |
| lan_charger | USB - RS485 (RJ45) communication cable (FT232R) | SINFORCON | - | 1030 | - | 1 | - | Plugged into usb_isolator_1. Choose a cable of 1030 mm or longer |
| lan_panel | LAN cable Cat6A flat | Elecom | LD-GFAT/BM10 | 590 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/p/7591/5402/) | - |
| lan_pc | LAN cable Cat6A flat | Elecom | LD-GFAT/BM05 | 400 | 500 | 1 | [monotaro.com](https://www.monotaro.com/p/7591/5411/) | - |
| lan_wifi | LAN cable Cat6A flat | Elecom | LD-GFAT/BM05 | 500 | 500 | 1 | [monotaro.com](https://www.monotaro.com/p/7591/5411/) | - |
| sig_lidar_1 | LD06-PI Lidar Cable Kit (USB-serial converter module; ZH 1.5 mm 4-pin cable; micro USB cable) | LDROBOT | 83.010001 | 100 | 100 | - | [jp.rs-online.com](https://jp.rs-online.com/web/p/raspberry-pi-hats-add-ons/2406183) | In the mechanical BOM (`ld06_usb_serial`). One kit per LD06_LD. The cable and the converter module lidar_controller_1 both come from this kit |
| sig_lidar_2 | LD06-PI Lidar Cable Kit (USB-serial converter module; ZH 1.5 mm 4-pin cable; micro USB cable) | LDROBOT | 83.010001 | 100 | 100 | - | [jp.rs-online.com](https://jp.rs-online.com/web/p/raspberry-pi-hats-add-ons/2406183) | In the mechanical BOM (`ld06_usb_serial`). One kit per LD06_LD. The cable and the converter module lidar_controller_2 both come from this kit |
| sw_hub_usb | USB-A - USB-C (USB 2.0; L-angle) cable | Elecom | MPA-ACECL03BK | 300 | 300 | 1 | [monotaro.com](https://www.monotaro.com/p/1224/7378/) | - |
| usb_imu | USB-A - USB-C (USB 2.0; L-angle) cable | Sanwa Supply | KU-CAL10TK2 | 450 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/p/7499/6726/) | USB 2.0 is enough for the IMU N100. Check that the L-angle is on the USB-C end |
| usb_lidar_1 | USB-A - Micro-B (USB 2.0) cable from the LD06-PI Lidar Cable Kit | LDROBOT | - | 200 | 500 | - | - | Comes with the kit of sig_lidar_1; no separate purchase |
| usb_lidar_2 | USB-A - Micro-B (USB 2.0) cable | Elecom | U2C-AMB10BK | 900 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/p/7590/6591/) | The 500 mm cable of the kit is too short here. USB 2.0: the LD06_LD converter module has a USB 2.0 Micro-B port (a USB 3.0 plug does not fit) |
| usb_openarm_can | USB-A - USB-B (USB 2.0) cable | Elecom | U2C-BN10BK | 860 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/p/1176/9022/) | USB 2.0: USB2CANFD-X2 has a USB 2.0 B port (a USB 3.0 B plug does not fit) |
| usb_panel | USB-C - USB-C (USB 10Gbps) cable | Sanwa Supply | KU-10GCCP10010 | 600 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/p/0683/5311/) | - |
| usb_photointerrupter | USB-A - USB-C (USB 10Gbps) cable | Sanwa Supply | KU31-CA10 | 550 | 1000 | 1 | [monotaro.com](https://www.monotaro.com/g/02962637/) | Plugged into usb_isolator_2 |
| usb_swerve_can | USB-A - USB-C (USB 10Gbps) cable | Sanwa Supply | KU31-CA05 | 380 | 500 | 1 | [monotaro.com](https://www.monotaro.com/g/04952823/) | Plugged into usb_isolator_3 |

## 2. Base cables to modify (modified_cots)

| cable_id | Item | Manufacturer | MPN | Finished length [mm] | Product length [mm] | Qty | Example shop | Notes |
|---|---|---|---|---|---|---|---|---|
| 3d_lidar | Livox Three-Wire Aviation Connector (M12 female to power / Ethernet / function) | Livox | - | 1500 | 1500 | 1 | - | Livox accessory for Mid-360L / MID-360S / HAP (TX). Power leads: red = VCC / black = GND |
| photo | Connector cable for PM-T65W (3 m) | Panasonic | CN-14A-C3 | 1500 | 3000 | 1 | [jp.misumi-ec.com](https://jp.misumi-ec.com/vona2/detail/221006223020/?HissuCode=CN-14A-C3) | Cut to 1500 mm. Also at https://www.monotaro.com/p/2476/7496/ |

## 3. Additional parts

Parts for the modified cables, connectors for the DC-DC converters and the Kraken motors and encoders, the CAN termination resistor, the noise suppression parts of the 5 V DC-DC converter, the terminal block and its short bars, and products used together with off-the-shelf cables. Cover the solder joints of the XT60 / XT90 connectors with heat-shrink tubing, one piece per wire, so that no metal is exposed. The parts of the custom harnesses are in [harness_custom.md](harness_custom.md). `Qty` is the number needed; buy some spares.

| cable_id | Part | Qty | Example shop |
|---|---|---|---|
| photo | JST SXH-001T-P0.6 | 4 | - |
| photo | JST XHP-4 | 1 | - |
| head_cam | Sanwa Supply KU31-CA05: USB-A - USB-C (USB 10Gbps) cable, 500 mm | 1 | [monotaro.com](https://www.monotaro.com/g/04952823/) |
| lan_charger | USB isolator ADuM3160 (USB-A male - USB-A female) | 1 | [amzn.asia](https://amzn.asia/d/047TQyQl) |
| usb_photointerrupter | USB isolator ADuM3160 (USB-A male - USB-A female) | 1 | [amzn.asia](https://amzn.asia/d/047TQyQl) |
| usb_swerve_can | USB isolator ADuM3160 (USB-A male - USB-A female) | 1 | [amzn.asia](https://amzn.asia/d/047TQyQl) |
| - | Esco EA944BF-100: Heat-shrink tubing set (black, 100 pcs) | 1 | [monotaro.com](https://www.monotaro.com/p/5053/1154/) |
| - | AMASS XT60H-M (soldered to the DC-DC converter inputs) | 5 | - |
| - | AMASS XT60H-F.G.Y (soldered to the DC-DC converter outputs) | 5 | - |
| - | AMASS XT90H-M.G.Y (soldered to the Kraken motors) | 8 | - |
| - | JST SMR-02V-B (CAN inputs of the Kraken motors: 8; CAN inputs of the encoders: 4; power wires of the encoders: 4) | 16 | - |
| - | JST SYM-001T-P0.6(N) (contacts for SMR-02V-B) | 32 | - |
| - | JST SMP-02V-BC (CAN outputs of the Kraken motors: 7; CAN outputs of the encoders: 4) | 11 | - |
| - | JST SHF-001T-0.8BS (contacts for SMP-02V-BC) | 22 | - |
| - | 120 ohm resistor (CAN termination at the last swerve motor) | 1 | - |
| - | Nichicon UBY1H132MHL3TN: Electrolytic capacitor (1300 uF, 50 V; 5 V DC-DC converter: one on the input, one on the output) | 2 | [digikey.jp](https://www.digikey.jp/ja/products/detail/nichicon/UBY1H132MHL3TN/5818415) |
| - | RC snubber (5 V DC-DC converter: one on the input, one on the output) | 2 | [ja.aliexpress.com](https://ja.aliexpress.com/item/1005008750034559.html) |
| - | NEC RD5.6F-T7-AZ/JM: Zener diode (5.6 V, 1 W; on the output of the 5 V DC-DC converter) | 1 | [akizukidenshi.com](https://akizukidenshi.com/catalog/g/g117082/) |
| - | PATLITE T20C12: Terminal block (12-pole, M4, 12 mm pitch, 30 A), in the mechanical BOM | - | [monotaro.com](https://www.monotaro.com/p/0694/5662/) |
| - | PATLITE TJ263B: Short bar for the terminal block (6-pole, 30 A, pack of 10; cut into four 3-pole pieces, two for VCC and two for GND) | 1 | [monotaro.com](https://www.monotaro.com/p/8740/2786/) |
