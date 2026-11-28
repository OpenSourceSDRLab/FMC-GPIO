<p><a href="https://www.opensourcesdrlab.com"><img src="images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# FMC-GPIO

Schematic, assembly drawing, pinout and quick start guide for the **OpenSourceSDRLab FMC-GPIO**, an FMC (HPC) daughter card that brings FPGA I/O out to 40-pin headers.

<p align="center">
  <img src="images/FMC-GPIO-main.jpg" alt="FMC-GPIO, top view" width="45%">
  <img src="images/FMC-GPIO-angle.jpg" alt="FMC-GPIO, angled view" width="45%">
</p>

## Product link

<https://opensourcesdrlab.com/products/fpga-development-board-with-fmc-to-40-pin-expansion-board-fmc-gpio-daughter-card>

## About the board

- Interface: FMC **HPC** connector (VITA 57.1, ASP-134488-01)
- Headers: four **2x20** headers (J2 to J5) and one **2x6** header (U3), **154** FPGA I/O in total; I/O level set by the carrier, no level shifting
- Power on the headers: 5 V (on-board TPS82130 regulator from the FMC 12 V rail) and 3.3 V
- Transceivers: all ten FMC transceiver lanes (DP0 to DP9) looped back on the card through series capacitors, for loopback tests
- Clocks: **125 MHz** differential oscillator on GBTCLK0_M2C; **two MMCX** connectors feeding GBTCLK1_M2C
- Also on board: two user LEDs, a 5 V power LED, two keys, a 24LC08B I2C EEPROM
- Size: 100 mm x 69 mm

<p align="center"><img src="images/FMC-GPIO-bottom.jpg" alt="FMC-GPIO, bottom view with the FMC connector" width="45%"></p>

## Quick start

> **Warning (pending engineering check):** in the schematic (sheet 1), FMC pin D32 (**3P3VAUX**) is connected to the same net as the **3P3V** pins (C39, D36, D38, D40). VITA 57.1 defines them as separate supplies, so this card may connect two power rails of the carrier together. Check your carrier's power design before plugging the card in, and contact support@opensourcesdrlab.com if in doubt.

1. With the carrier powered off, plug the card into an FMC **HPC** connector.
2. Check the carrier's VADJ voltage and make sure everything wired to the headers uses the same level.
3. Power on, then assign FPGA pins using the [pinout](docs/Pinout.md) and your carrier's FMC pin table.

The full steps are in the **[Quick Start Guide](docs/Quick-Start-Guide.md)** ([PDF](docs/Quick-Start-Guide.pdf)).

## Repository layout

| Path | Contents |
|---|---|
| `hardware/FMC-GPIO_Schematic.pdf` | Board schematic (5 sheets) |
| `hardware/FMC-GPIO_Assembly-Drawing.pdf` | Component placement, top and bottom |
| `hardware/FMC-GPIO_Pinout.csv` | Header pin to FMC pin table, machine readable |
| `docs/` | Quick Start Guide (Markdown and PDF) and pinout |
| `images/` | Product photos |

## Downloads (Releases)

The [Releases](../../releases) page has the documents as one package:

| File | Contents |
|---|---|
| `FMC-GPIO_documents_v1.0.zip` | Schematic, assembly drawing, pinout table and Quick Start Guide (PDF) |
| `SHA256SUMS.txt` | SHA-256 checksum of the file above |

Check a download with `shasum -a 256 -c SHA256SUMS.txt` (macOS / Linux) or `certutil -hashfile <file> SHA256` (Windows).

## Licence

Files created by OpenSourceSDRLab are released under the [Apache License 2.0](LICENSE). See [NOTICE.md](NOTICE.md).

## Support

- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>
- Blog and user manuals: <https://blog.opensourcesdrlab.com>

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>
