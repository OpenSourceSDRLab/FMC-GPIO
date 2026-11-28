---
title: FMC-GPIO Quick Start Guide
product: FMC-GPIO
doc_id: OSSDRLAB-FMC-GPIO-QSG
version: 1.0
date: 2026-11-28
repo: https://github.com/OpenSourceSDRLab/FMC-GPIO
---

<!-- ossl:header -->
<p><a href="https://www.opensourcesdrlab.com"><img src="../images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# FMC-GPIO Quick Start Guide

| Product | Document | Version | Date |
|---|---|---|---|
| FMC-GPIO | OSSDRLAB-FMC-GPIO-QSG | 1.0 | 2026-11-28 |
<!-- /ossl:header -->

## 1. Overview

The FMC-GPIO is an FPGA Mezzanine Card (FMC, HPC connector) that brings the carrier FPGA's I/O out to pin headers, so that external circuits can be connected with jumper wires or ribbon cables. It also loops back the FMC transceiver lanes for testing.

<p align="center"><img src="../images/FMC-GPIO-main.jpg" alt="FMC-GPIO, top view" width="40%"></p>

## 2. What you need

| Item | Notes |
|---|---|
| FMC-GPIO card | |
| FPGA carrier board | with an FMC HPC connector |
| Carrier documentation | FMC pin table and VADJ setting |
| FPGA design tool | the one for your carrier, for example AMD Vivado: <https://www.xilinx.com/support/download.html> |
| Jumper wires or 40-pin ribbon cables | |

No ready-made FPGA design is supplied with this card: pin locations depend on the carrier.

## 3. Board connectors

| Reference | Function | FMC signals |
|---|---|---|
| J1 | FMC HPC connector (bottom side) | |
| J2 | 2x20 header, 36 signals | HA02 to HA19 (not HA00, HA01) |
| J3 | 2x20 header, 36 signals | LA00 to LA15, HA00, HA01 |
| J4 | 2x20 header, 36 signals | LA16 to LA33 |
| J5 | 2x20 header, 36 signals | HB00 to HB17 |
| U3 | 2x6 header, 10 signals | CLK0 to CLK3, HA20 |
| J6, J7 | MMCX, P and N | GBTCLK1_M2C |
| K1, K2 | keys | HA21_N, HA21_P |
| D1 (green), D2 (red) | user LEDs | HA22_P, HA22_N |
| D3 (red) | 5 V power LED | |

On every 2x20 header: pin 11 is 5 V, pin 29 is 3.3 V, pins 12 and 30 are ground. On U3: pin 12 is 3.3 V, pin 6 is ground. The pin-by-pin table is in [Pinout.md](Pinout.md); the same data is in `hardware/FMC-GPIO_Pinout.csv`.

## 4. Getting started

> **Warning (pending engineering check):** in the schematic (sheet 1), FMC pin D32 (**3P3VAUX**) is connected to the same net as the **3P3V** pins (C39, D36, D38, D40). VITA 57.1 defines them as separate supplies, so this card may connect two power rails of the carrier together. Check your carrier's power design before plugging the card in, and contact support@opensourcesdrlab.com if in doubt.

1. Power off the carrier. Plug the FMC-GPIO into the FMC HPC connector and fasten the mounting screws or standoffs.

2. Check the carrier's VADJ setting. The header signals connect directly to the FPGA, so external circuits must use the same I/O voltage.

3. Power on the carrier. The red LED **D3** lights when the 5 V supply is present.

4. In your FPGA project, assign each signal to the FPGA ball that your carrier connects to the FMC pin shown in the pinout. Set the I/O standard to match VADJ.

5. Test the LEDs: drive FMC pin **J21** (HA22_P) high to light D1, and **J22** (HA22_N) high to light D2.

6. Test the keys: **K1** is on FMC pin K20 and **K2** on K19. Each input is pulled up to VADJ and reads low while the key is pressed.

> **Caution:** there is no level shifting or over-voltage protection on the headers. Do not apply 5 V to a signal pin; the 5 V pin is a power output only.

> **Note for LPC carriers:** an LPC connector carries only the LA signals out of those on the headers. J4 and 32 signals of J3 are then available (J3 pins 23, 24, 27 and 28 are HA signals); J2, J5, the LEDs and the keys are not. This follows from the FMC pin assignment and has not been tested on a carrier.

## 5. Clocks, transceiver loopback and EEPROM

| Function | Details |
|---|---|
| 125 MHz oscillator | differential, AC coupled to GBTCLK0_M2C (FMC pins D4, D5) |
| MMCX clock input | J6 and J7 go to GBTCLK1_M2C (B20, B21) with 100 ohm across the pair; the card has no series capacitors, so check what your carrier and clock source require |
| Transceiver loopback | DP0 to DP9: each C2M pair is connected to the M2C pair through 0.1 uF capacitors |
| EEPROM | 24LC08B on the FMC I2C bus (SCL C30, SDA C31). This part does not use its address pins, so it answers at 7-bit addresses 0x50 to 0x57 whatever GA0 and GA1 are |

To test the transceivers, run a bit-error-rate test (for example the IBERT core in Vivado) on the FMC transceiver lanes that your carrier connects, using the 125 MHz oscillator as the reference clock if your carrier routes GBTCLK0_M2C to that transceiver bank.

> **Note about J5:** the HB signals belong to the VIO_B bank. In the schematic, resistors R3 and R4, which would connect VIO_B_M2C to VADJ, are marked not fitted. Check how your carrier powers the HB bank before using J5.

## 6. Support

- Product page: <https://opensourcesdrlab.com/products/fpga-development-board-with-fmc-to-40-pin-expansion-board-fmc-gpio-daughter-card>
- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>

<!-- ossl:footer -->
---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
<!-- /ossl:footer -->
