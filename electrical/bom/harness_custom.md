# Custom harness BOM

Specification of the custom harnesses, with the total of their parts and wires. Make them yourself or have them made by a cable-assembly service of your choice.
Cables with the same specification share one drawing; `Qty` is the number of cables needed for one robot.
`U0` is the `from` end and `U1` is the `to` end of `harness.csv`.

## 1. Cables

| Drawing | cable_id | Qty | Length [mm] | U0 | U1 | Wires |
|---|---|---|---|---|---|---|
| [5v_dc_input](../harness/drawings/5v_dc_input.pdf) | 5v_dc_input | 1 | 450 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [5v_dc_output](../harness/drawings/5v_dc_output.pdf) | 5v_dc_output | 1 | 200 | XT60H-M | USB-C plug (VBUS/GND solder type) | AWG22 red, AWG22 black |
| [12v_dc_input_1](../harness/drawings/12v_dc_input_1.pdf) | 12v_dc_input_1 | 1 | 290 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [12v_dc_input_2](../harness/drawings/12v_dc_input_2.pdf) | 12v_dc_input_2 | 1 | 370 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [12v_dc_output_1_2](../harness/drawings/12v_dc_output_1_2.pdf) | 12v_dc_output_1, 12v_dc_output_2 | 2 | 50 | XT60H-M | V5.5-S4A(LF).K | AWG12 red, AWG12 black |
| [19v_dc_1_2](../harness/drawings/19v_dc_1_2.pdf) | 19v_dc_1, 19v_dc_2 | 2 | 350 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [19v_dc_to_pc](../harness/drawings/19v_dc_to_pc.pdf) | 19v_dc_to_pc | 1 | 200 | XT60H-M | ELPA HK-DCP01H | AWG18 red, AWG18 black |
| [batt_1](../harness/drawings/batt_1.pdf) | batt_1 | 1 | 300 | XHP-6 | 06T-JWPF-VSLE-D | AWG24 red, AWG24 green, AWG24 yellow, AWG24 brown, AWG24 blue |
| [batt_2](../harness/drawings/batt_2.pdf) | batt_2 | 1 | 300 | XHP-8 | 08T-JWPF-VSLE-D | AWG24 orange, AWG24 red, AWG24 blue |
| [batt_pw](../harness/drawings/batt_pw.pdf) | batt_pw | 1 | 350 | 42816-0212 | 42816-0212 | AWG10 black, AWG10 red |
| [batt_terminal](../harness/drawings/batt_terminal.pdf) | batt_terminal | 1 | 300 | Nichifu R5.5-6 | 42818-0212 | AWG10 black, AWG10 red |
| [pw_3d_lidar](../harness/drawings/pw_3d_lidar.pdf) | pw_3d_lidar | 1 | 250 | XT60H-M | bare wire | AWG14 red, AWG14 black |
| [pw_arm_left](../harness/drawings/pw_arm_left.pdf) | pw_arm_left | 1 | 1600 | XT60H-M | XT30(2+2)-F.G.B | AWG18 red, AWG18 black |
| [pw_arm_right](../harness/drawings/pw_arm_right.pdf) | pw_arm_right | 1 | 1800 | XT60H-M | XT30(2+2)-F.G.B | AWG18 red, AWG18 black |
| [pw_batt_ctrl](../harness/drawings/pw_batt_ctrl.pdf) | pw_batt_ctrl | 1 | 130 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [pw_batt_ctrl_charger](../harness/drawings/pw_batt_ctrl_charger.pdf) | pw_batt_ctrl_charger | 1 | 150 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [pw_charger_1](../harness/drawings/pw_charger_1.pdf) | pw_charger_1 | 1 | 300 | Nichifu TC5.5-15ST-C | XT60H-M | AWG12 red, AWG12 black |
| [pw_charger_2](../harness/drawings/pw_charger_2.pdf) | pw_charger_2 | 1 | 310 | Nichifu TC5.5-15ST-C | XT60H-M | AWG12 red, AWG12 black |
| [pw_emi_filter_in](../harness/drawings/pw_emi_filter_in.pdf) | pw_emi_filter_in | 1 | 80 | XT60H-M | V5.5-S4A(LF).K | AWG12 red, AWG12 black |
| [pw_emi_filter_out](../harness/drawings/pw_emi_filter_out.pdf) | pw_emi_filter_out | 1 | 120 | V5.5-S4A(LF).K | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [pw_encoder_1_3](../harness/drawings/pw_encoder_1_3.pdf) | pw_encoder_1, pw_encoder_3 | 2 | 350 | 1.25-YS4A | SMP-02V-BC | AWG22 black, AWG22 red |
| [pw_encoder_2_4](../harness/drawings/pw_encoder_2_4.pdf) | pw_encoder_2, pw_encoder_4 | 2 | 300 | 1.25-YS4A | SMP-02V-BC | AWG22 black, AWG22 red |
| [pw_high_current_relay](../harness/drawings/pw_high_current_relay.pdf) | pw_high_current_relay | 1 | 190 | XT90H-M.G.Y | XT90H-M.G.Y | AWG10 red, AWG10 black |
| [pw_mppt_batt](../harness/drawings/pw_mppt_batt.pdf) | pw_mppt_batt | 1 | 370 | bare wire | XT60H-M | AWG12 red, AWG12 black |
| [pw_mppt_load](../harness/drawings/pw_mppt_load.pdf) | pw_mppt_load | 1 | 420 | bare wire | XT60H-M | AWG12 red, AWG12 black |
| [pw_mppt_pv](../harness/drawings/pw_mppt_pv.pdf) | pw_mppt_pv | 1 | 320 | bare wire | XT60H-M | AWG12 red, AWG12 black |
| [pw_openarm_1_2__pw_torso](../harness/drawings/pw_openarm_1_2__pw_torso.pdf) | pw_openarm_1, pw_openarm_2, pw_torso | 3 | 300 | XT60H-M | XT60H-F.G.Y | AWG12 red, AWG12 black |
| [pw_stp_motor_driver](../harness/drawings/pw_stp_motor_driver.pdf) | pw_stp_motor_driver | 1 | 100 | XT60H-M | bare wire | AWG16 red, AWG16 black |
| [pw_swerve_1_2_5_6](../harness/drawings/pw_swerve_1_2_5_6.pdf) | pw_swerve_1, pw_swerve_2, pw_swerve_5, pw_swerve_6 | 4 | 350 | V5.5-S4A(LF).K | XT90H-F.G.Y | AWG12 red, AWG12 black |
| [pw_swerve_3_4_7_8](../harness/drawings/pw_swerve_3_4_7_8.pdf) | pw_swerve_3, pw_swerve_4, pw_swerve_7, pw_swerve_8 | 4 | 300 | V5.5-S4A(LF).K | XT90H-F.G.Y | AWG12 red, AWG12 black |
| [sig_arm_left](../harness/drawings/sig_arm_left.pdf) | sig_arm_left | 1 | 1300 | bare wire | XT30(2+2)-F.G.B | AWG26 black, AWG26 red |
| [sig_arm_right](../harness/drawings/sig_arm_right.pdf) | sig_arm_right | 1 | 1500 | bare wire | XT30(2+2)-F.G.B | AWG26 black, AWG26 red |
| [sig_batt_en](../harness/drawings/sig_batt_en.pdf) | sig_batt_en | 1 | 140 | XHP-2 | XHP-2 | AWG24 yellow, AWG24 yellow |
| [sig_estop](../harness/drawings/sig_estop.pdf) | sig_estop | 1 | 250 | XHP-2 | bare wire | AWG24 yellow, AWG24 yellow |
| [sig_high_current_relay](../harness/drawings/sig_high_current_relay.pdf) | sig_high_current_relay | 1 | 40 | XHP-2 | XHP-2 | AWG24 black, AWG24 yellow |
| [sig_led_alarm](../harness/drawings/sig_led_alarm.pdf) | sig_led_alarm | 1 | 150 | XHP-4 | XHP-4 | AWG24 red, AWG24 yellow, AWG24 green, AWG24 blue |
| [sig_led_level](../harness/drawings/sig_led_level.pdf) | sig_led_level | 1 | 170 | XHP-5 | XHP-5 | AWG24 black, AWG24 blue, AWG24 green, AWG24 yellow, AWG24 red |
| [sig_low_current_relay](../harness/drawings/sig_low_current_relay.pdf) | sig_low_current_relay | 1 | 140 | XHP-2 | XHP-2 | AWG24 black, AWG24 yellow |
| [sig_power_button](../harness/drawings/sig_power_button.pdf) | sig_power_button | 1 | 220 | XHP-6 | bare wire | AWG24 black, AWG24 red, AWG24 yellow, AWG24 yellow, AWG24 green, AWG24 green |
| [sig_power_sw](../harness/drawings/sig_power_sw.pdf) | sig_power_sw | 1 | 240 | XHP-2 | XHP-2 | AWG24 black, AWG24 yellow |
| [sig_stp_motor](../harness/drawings/sig_stp_motor.pdf) | sig_stp_motor | 1 | 100 | bare wire | SMP-04V-BC | AWG26 red, AWG26 green, AWG26 yellow, AWG26 blue |
| [step_driver_to_board](../harness/drawings/step_driver_to_board.pdf) | step_driver_to_board | 1 | 100 | bare wire | XHP-4 | AWG26 green, AWG26 orange, AWG26 yellow, AWG26 red |
| [swerve_can_1](../harness/drawings/swerve_can_1.pdf) | swerve_can_1 | 1 | 290 | SMP-02V-BC | SMR-02V-B | AWG26 green, AWG26 yellow |
| [swerve_can_2](../harness/drawings/swerve_can_2.pdf) | swerve_can_2 | 1 | 550 | SMP-02V-BC | SMR-02V-B | AWG26 green, AWG26 yellow |
| [swerve_can_3](../harness/drawings/swerve_can_3.pdf) | swerve_can_3 | 1 | 500 | SMP-02V-BC | SMR-02V-B | AWG26 green, AWG26 yellow |
| [swerve_can_4](../harness/drawings/swerve_can_4.pdf) | swerve_can_4 | 1 | 650 | SMP-02V-BC | bare wire | AWG26 green, AWG26 yellow |

Total: 46 drawings, 58 cables

## 2. Connectors and terminals

Total for one robot, without spares. Equivalent parts can be used if they mate with the same connector and fit the wire.
Heat-shrink tubing is also needed for the solder joints of all XT30 / XT60 / XT90 connectors: cover each joint so that no metal is exposed.

| Part | Qty | Example product |
|---|---|---|
| JST 06T-JWPF-VSLE-D | 1 | - |
| JST 08T-JWPF-VSLE-D | 1 | - |
| JST 1.25-YS4A | 8 | - |
| Molex 42815-0012 | 4 | - |
| Molex 42816-0212 | 2 | - |
| Molex 42817-0012 | 2 | - |
| Molex 42818-0212 | 1 | - |
| ELPA HK-DCP01H | 1 | [monotaro.com](https://www.monotaro.com/g/00959126/) |
| Nichifu R5.5-6 | 2 | - |
| Nichifu TC5.5-15ST-C | 4 | [monotaro.com](https://www.monotaro.com/p/1108/6555/) |
| JST SHF-001T-0.8BS | 20 | - |
| JST SMP-02V-BC | 8 | - |
| JST SMP-04V-BC | 1 | - |
| JST SMR-02V-B | 3 | - |
| JST SWPT-001T-P025 | 8 | - |
| JST SXH-001T-P0.6 | 54 | - |
| JST SYM-001T-P0.6(N) | 6 | - |
| USB-C plug (VBUS/GND solder type) | 1 | [amzn.asia](https://amzn.asia/d/0iKJ0CTS) |
| JST V5.5-S4A(LF).K | 24 | - |
| JST XHP-2 | 9 | - |
| JST XHP-4 | 3 | - |
| JST XHP-5 | 2 | - |
| JST XHP-6 | 2 | - |
| JST XHP-8 | 1 | - |
| AMASS XT30(2+2)-F.G.B | 4 | - |
| AMASS XT60H-F.G.Y | 11 | - |
| AMASS XT60H-M | 24 | - |
| AMASS XT90H-F.G.Y | 8 | - |
| AMASS XT90H-M.G.Y | 2 | - |

## 3. Wires

| AWG | Material | Color | Qty | Total length [mm] |
|---|---|---|---|---|
| AWG10 | UL1015 | black | 2 | 650 |
| AWG10 | UL1015 | red | 2 | 650 |
| AWG10 | silicone | black | 1 | 190 |
| AWG10 | silicone | red | 1 | 190 |
| AWG12 | silicone | black | 27 | 7610 |
| AWG12 | silicone | red | 27 | 7610 |
| AWG14 | silicone | black | 1 | 250 |
| AWG14 | silicone | red | 1 | 250 |
| AWG16 | silicone | black | 1 | 100 |
| AWG16 | silicone | red | 1 | 100 |
| AWG18 | silicone | black | 3 | 3600 |
| AWG18 | silicone | red | 3 | 3600 |
| AWG22 | silicone | black | 5 | 1500 |
| AWG22 | silicone | red | 5 | 1500 |
| AWG24 | silicone | black | 5 | 810 |
| AWG24 | silicone | blue | 4 | 920 |
| AWG24 | silicone | brown | 1 | 300 |
| AWG24 | silicone | green | 5 | 1060 |
| AWG24 | silicone | orange | 1 | 300 |
| AWG24 | silicone | red | 5 | 1140 |
| AWG24 | silicone | yellow | 12 | 2260 |
| AWG26 | silicone | black | 2 | 2800 |
| AWG26 | silicone | blue | 1 | 100 |
| AWG26 | silicone | green | 6 | 2190 |
| AWG26 | silicone | orange | 1 | 100 |
| AWG26 | silicone | red | 4 | 3000 |
| AWG26 | silicone | yellow | 6 | 2190 |
