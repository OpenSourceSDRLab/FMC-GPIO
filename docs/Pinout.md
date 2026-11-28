<p><a href="https://www.opensourcesdrlab.com"><img src="../images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# FMC-GPIO Pinout

Header pins and the FMC (J1) pins they connect to, checked against [the schematic](../hardware/FMC-GPIO_Schematic.pdf). Net names ending in `_CC` are clock-capable pins on the carrier FPGA, except HA21 (the `_CC` suffix on those two nets does not mean clock capable in the FMC standard). Signals go directly from the header to the FMC connector: there is no level shifting or protection, so the I/O voltage is the carrier's bank voltage (VADJ for LA and HA).

## J2 (2x20) - HA signals

| FMC pin | Net | Pin | Pin | Net | FMC pin |
|---|---|---|---|---|---|
| E6 | FMC_HA05_P | 1 | 2 | FMC_HA05_N | E7 |
| E9 | FMC_HA09_P | 3 | 4 | FMC_HA09_N | E10 |
| E12 | FMC_HA13_P | 5 | 6 | FMC_HA13_N | E13 |
| F7 | FMC_HA04_P | 7 | 8 | FMC_HA04_N | F8 |
| J6 | FMC_HA03_P | 9 | 10 | FMC_HA03_N | J7 |
| - | VCC_5V0 | 11 | 12 | GND | - |
| K7 | FMC_HA02_P | 13 | 14 | FMC_HA02_N | K8 |
| F10 | FMC_HA08_P | 15 | 16 | FMC_HA08_N | F11 |
| J9 | FMC_HA07_P | 17 | 18 | FMC_HA07_N | J10 |
| K10 | FMC_HA06_P | 19 | 20 | FMC_HA06_N | K11 |
| F13 | FMC_HA12_P | 21 | 22 | FMC_HA12_N | F14 |
| J12 | FMC_HA11_P | 23 | 24 | FMC_HA11_N | J13 |
| K13 | FMC_HA10_P | 25 | 26 | FMC_HA10_N | K14 |
| E15 | FMC_HA16_P | 27 | 28 | FMC_HA16_N | E16 |
| - | VCC_3V3 | 29 | 30 | GND | - |
| J15 | FMC_HA14_P | 31 | 32 | FMC_HA14_N | J16 |
| K16 | FMC_HA17_P_CC | 33 | 34 | FMC_HA17_N_CC | K17 |
| F16 | FMC_HA15_P | 35 | 36 | FMC_HA15_N | F17 |
| J18 | FMC_HA18_P | 37 | 38 | FMC_HA18_N | J19 |
| F19 | FMC_HA19_P | 39 | 40 | FMC_HA19_N | F20 |

## J3 (2x20) - LA signals, plus HA00 and HA01 on pins 23, 24, 27 and 28

| FMC pin | Net | Pin | Pin | Net | FMC pin |
|---|---|---|---|---|---|
| D14 | FMC_LA09_P | 1 | 2 | FMC_LA09_N | D15 |
| H13 | FMC_LA07_P | 3 | 4 | FMC_LA07_N | H14 |
| G12 | FMC_LA08_P | 5 | 6 | FMC_LA08_N | G13 |
| C14 | FMC_LA10_P | 7 | 8 | FMC_LA10_N | C15 |
| H10 | FMC_LA04_P | 9 | 10 | FMC_LA04_N | H11 |
| - | VCC_5V0 | 11 | 12 | GND | - |
| G9 | FMC_LA03_P | 13 | 14 | FMC_LA03_N | G10 |
| D11 | FMC_LA05_P | 15 | 16 | FMC_LA05_N | D12 |
| H7 | FMC_LA02_P | 17 | 18 | FMC_LA02_N | H8 |
| G6 | FMC_LA00_P_CC | 19 | 20 | FMC_LA00_N_CC | G7 |
| C10 | FMC_LA06_P | 21 | 22 | FMC_LA06_N | C11 |
| F4 | FMC_HA00_P_CC | 23 | 24 | FMC_HA00_N_CC | F5 |
| D8 | FMC_LA01_P_CC | 25 | 26 | FMC_LA01_N_CC | D9 |
| E2 | FMC_HA01_P_CC | 27 | 28 | FMC_HA01_N_CC | E3 |
| - | VCC_3V3 | 29 | 30 | GND | - |
| G15 | FMC_LA12_P | 31 | 32 | FMC_LA12_N | G16 |
| H16 | FMC_LA11_P | 33 | 34 | FMC_LA11_N | H17 |
| D17 | FMC_LA13_P | 35 | 36 | FMC_LA13_N | D18 |
| C18 | FMC_LA14_P | 37 | 38 | FMC_LA14_N | C19 |
| H19 | FMC_LA15_P | 39 | 40 | FMC_LA15_N | H20 |

## J4 (2x20) - LA signals

| FMC pin | Net | Pin | Pin | Net | FMC pin |
|---|---|---|---|---|---|
| H28 | FMC_LA24_P | 1 | 2 | FMC_LA24_N | H29 |
| G27 | FMC_LA25_P | 3 | 4 | FMC_LA25_N | G28 |
| D23 | FMC_LA23_P | 5 | 6 | FMC_LA23_N | D24 |
| H25 | FMC_LA21_P | 7 | 8 | FMC_LA21_N | H26 |
| G24 | FMC_LA22_P | 9 | 10 | FMC_LA22_N | G25 |
| - | VCC_5V0 | 11 | 12 | GND | - |
| C22 | FMC_LA18_P_CC | 13 | 14 | FMC_LA18_N_CC | C23 |
| H22 | FMC_LA19_P | 15 | 16 | FMC_LA19_N | H23 |
| G21 | FMC_LA20_P | 17 | 18 | FMC_LA20_N | G22 |
| D20 | FMC_LA17_P_CC | 19 | 20 | FMC_LA17_N_CC | D21 |
| G18 | FMC_LA16_P | 21 | 22 | FMC_LA16_N | G19 |
| D26 | FMC_LA26_P | 23 | 24 | FMC_LA26_N | D27 |
| G30 | FMC_LA29_P | 25 | 26 | FMC_LA29_N | G31 |
| H31 | FMC_LA28_P | 27 | 28 | FMC_LA28_N | H32 |
| - | VCC_3V3 | 29 | 30 | GND | - |
| C26 | FMC_LA27_P | 31 | 32 | FMC_LA27_N | C27 |
| G33 | FMC_LA31_P | 33 | 34 | FMC_LA31_N | G34 |
| H34 | FMC_LA30_P | 35 | 36 | FMC_LA30_N | H35 |
| G36 | FMC_LA33_P | 37 | 38 | FMC_LA33_N | G37 |
| H37 | FMC_LA32_P | 39 | 40 | FMC_LA32_N | H38 |

## J5 (2x20) - HB signals

| FMC pin | Net | Pin | Pin | Net | FMC pin |
|---|---|---|---|---|---|
| K37 | FMC_HB17_P_CC | 1 | 2 | FMC_HB17_N_CC | K38 |
| F34 | FMC_HB16_P | 3 | 4 | FMC_HB16_N | F35 |
| F31 | FMC_HB12_P | 5 | 6 | FMC_HB12_N | F32 |
| K34 | FMC_HB14_P | 7 | 8 | FMC_HB14_N | K35 |
| J33 | FMC_HB15_P | 9 | 10 | FMC_HB15_N | J34 |
| - | VCC_5V0 | 11 | 12 | GND | - |
| E30 | FMC_HB13_P | 13 | 14 | FMC_HB13_N | E31 |
| K31 | FMC_HB10_P | 15 | 16 | FMC_HB10_N | K32 |
| J30 | FMC_HB11_P | 17 | 18 | FMC_HB11_N | J31 |
| E27 | FMC_HB09_P | 19 | 20 | FMC_HB09_N | E28 |
| K28 | FMC_HB06_P_CC | 21 | 22 | FMC_HB06_N_CC | K29 |
| J27 | FMC_HB07_P | 23 | 24 | FMC_HB07_N | J28 |
| F28 | FMC_HB08_P | 25 | 26 | FMC_HB08_N | F29 |
| K25 | FMC_HB00_P_CC | 27 | 28 | FMC_HB00_N_CC | K26 |
| - | VCC_3V3 | 29 | 30 | GND | - |
| J24 | FMC_HB01_P | 31 | 32 | FMC_HB01_N | J25 |
| F25 | FMC_HB04_P | 33 | 34 | FMC_HB04_N | F26 |
| F22 | FMC_HB02_P | 35 | 36 | FMC_HB02_N | F23 |
| E24 | FMC_HB05_P | 37 | 38 | FMC_HB05_N | E25 |
| E21 | FMC_HB03_P | 39 | 40 | FMC_HB03_N | E22 |

## U3 (2x6 header)

| Pin | Net | FMC pin |
|---|---|---|
| 1 | FMC_CLK3_BIDIR_N | J3 |
| 2 | FMC_CLK1_M2C_N | G3 |
| 3 | FMC_CLK2_BIDIR_N | K5 |
| 4 | FMC_CLK0_M2C_N | H5 |
| 5 | FMC_HA20_N | E19 |
| 6 | GND | - |
| 7 | FMC_CLK3_BIDIR_P | J2 |
| 8 | FMC_CLK1_M2C_P | G2 |
| 9 | FMC_CLK2_BIDIR_P | K4 |
| 10 | FMC_CLK0_M2C_P | H4 |
| 11 | FMC_HA20_P | E18 |
| 12 | VCC_3V3 | - |

## On-board devices

| Function | Net | FMC pin |
|---|---|---|
| LED D1 (green) | FMC_HA22_P | J21 |
| LED D2 (red) | FMC_HA22_N | J22 |
| Key K1 | FMC_HA21_N_CC | K20 |
| Key K2 | FMC_HA21_P_CC | K19 |
| EEPROM SCL | FMC_SCL | C30 |
| EEPROM SDA | FMC_SDA | C31 |
| GA0 | GA0 | C34 |
| GA1 | GA1 | D35 |
| 125 MHz oscillator + | FMC_GBTCLK0_M2C_P | D4 |
| 125 MHz oscillator - | FMC_GBTCLK0_M2C_N | D5 |
| MMCX J6 | GBTCLK1_M2C_P | B20 |
| MMCX J7 | GBTCLK1_M2C_N | B21 |

## Transceiver loopback and test points

Each of the ten FMC transceiver lanes is looped back on the board: DPn_C2M to DPn_M2C (n = 0 to 9) through 0.1 uF series capacitors.

| Test points | Signals | FMC pins |
|---|---|---|
| TP1, TP2 | HB21_P, HB21_N | E36, E37 |
| TP3, TP4 | HB19_P, HB19_N | E33, E34 |
| TP5, TP6 | HB20_P, HB20_N | F37, F38 |
| TP7, TP8 | HB18_P, HB18_N | J36, J37 |
| TP9, TP10 | HA23_P, HA23_N | K22, K23 |

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
