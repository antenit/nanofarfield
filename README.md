# NanoFarField

**NanoFarField** is an antenna measurement system that enables reliable far-field radiation-pattern and gain measurements for students, educators, researchers, engineers, and makers. Combining a precision motorized rotation platform, an integrated RF amplifier–limiter module, and measurement software that synchronizes **NanoVNA**, **LiteVNA**, or **LibreVNA** captures with angular metadata, NanoFarField produces polar and Cartesian radiation patterns with time gating — without investing in expensive commercial measurement systems or dedicated anechoic chambers.

<p align="center">
  <img src="images/nanofarfield-kit-contents.jpg" alt="NanoFarField kit contents" width="760">
</p>

NanoFarField is designed and manufactured by **Antenom Antenna Technologies** ([Anten'it](https://www.antenit.com)).

- **Crowd Supply Campaign:** https://www.crowdsupply.com/antenom-antenna-technologies/nanofarfield
- **Getting-Started Video:** https://www.youtube.com/watch?v=-HHDtv7qgiQ
- **IEEE AP-S TC-10 Article:** [Introducing nanoFarField](https://ieeeaps.org/committees/tc/tc10/introducing-nanofarfield-a-low-cost-antenna-measurement-platform)
- **IEEE AP-S/USNC-URSI 2026 Paper:** [Read on IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11675702)
- **Technical Support:** [support@antenit.com](mailto:support@antenit.com) or [GitHub Issues](../../issues)

---

## Repository Contents

This repository hosts the **open-source 3D-printable antenna mounting flanges and adapters** (so users can customize or print mounts for any antenna under test), along with official documentation, kit Bill of Materials, compliance records, and reference antenna data.

| Path | Description |
| --- | --- |
| [`hardware/flanges/`](hardware/flanges) | Open-source 3D-printable antenna mounting flanges and universal antenna holder (`.stp`) |
| [`hardware/README.md`](hardware/README.md) | Flange catalog, dimensions, 3D printing parameters, and custom adapter design notes |
| [`hardware/BOM.md`](hardware/BOM.md) / [`BOM.csv`](hardware/BOM.csv) | Kit Bill of Materials & printable flange part list |
| [`docs/`](docs) | User manual, datasheet, 3D-printing guide, LPDA reference antenna gain tables, and CE/UKCA compliance documents |
| [`datasets/`](datasets) | CST Studio vs. measured validation notes and reference data |
| [`images/`](images) | Product photos, software plots, and CST comparison plots |

---

## Key Specifications

| Parameter | Specification |
| --- | --- |
| **Frequency Range** | 50 MHz – 6 GHz |
| **Rotation Axis** | 1 motorized axis (azimuth), 0–360° continuous rotation |
| **Angular Resolution** | Typically 1° (configurable from 1° to 180°) |
| **Accuracy** | Depends on the VNA used (validated within ±1.5 dB vs. CST Studio with Anten'it Horn antenna) |
| **RF Amplifier–Limiter** | Integrated, typically 26 dB gain (50–6000 MHz) |
| **RF Interface** | SMA connectors, 50 Ω |
| **Far-Field Cuts** | E-plane and H-plane (via antenna orientation) |
| **Maximum Antenna Load** | 1.5 kg |
| **Power Supply** | 12 V DC, 3 A (100–240 V AC adapter included) |
| **Interfaces** | USB (PC), USB Type-C (motor), SMA (RF) |
| **Dimensions — Controller Unit** | 21.2 × 16.4 × 4.0 cm (8.3 × 6.5 × 1.6 in) |
| **Dimensions — RX Positioner** | 10.0 × 8.9 × 26.2 cm (3.9 × 3.5 × 10.3 in) |
| **Dimensions — TX Antenna Holder** | 10.0 × 4.8 × 26.2 cm (3.9 × 1.9 × 10.3 in) |
| **Total System Weight** | 3 kg (6.6 lb) |
| **Compatible VNAs** | NanoVNA, LiteVNA, LibreVNA (not included) |

See [`docs/NanoFarField_Datasheet.pdf`](docs/NanoFarField_Datasheet.pdf) for the complete specification sheet.

---

## System Overview

<p align="center">
  <img src="images/nanofarfield-system-overview.jpg" alt="NanoFarField system overview" width="720">
</p>

NanoFarField pairs a compact motorized azimuth positioner and an integrated controller/RF front-end with automated measurement software:

<p align="center">
  <img src="images/sw-polar.jpg" alt="Polar radiation pattern" width="245">
  <img src="images/sw-cartesian.jpg" alt="Cartesian radiation pattern" width="245">
  <img src="images/sw-timegating.jpg" alt="Time gating analyzer" width="245">
</p>

---

## Customizing & Printing Antenna Flanges

- All antenna mounting flanges in [`hardware/flanges/`](hardware/flanges) are provided in editable **STEP (`.stp`)** format so you can slice them directly or adapt the mounting interface for custom antennas (patch, horn, dipole, Yagi, monopole, etc.).
- Part filenames match Section 3.2.4 of [`docs/NanoFarField_Manual.pdf`](docs/NanoFarField_Manual.pdf).
- All 3D-printed mechanical parts and flanges are produced in **ABS with 15% infill**.
- See [`hardware/README.md`](hardware/README.md) and [`docs/MANUFACTURING.md`](docs/MANUFACTURING.md) for printing and assembly details.

---

## Software

The NanoFarField desktop measurement software (Windows 10 & 11) is a **proprietary, licensed application** included with every NanoFarField kit and is not part of this repository.

---

## Licensing

- **Open hardware CAD files** (`hardware/flanges/`): Licensed under the **[CERN Open Hardware Licence Version 2 – Strongly Reciprocal (CERN-OHL-S-2.0)](LICENSE)**.
- **Documentation, tables, and images** (`docs/`, `datasets/`, `images/`, and Markdown files): Licensed under **[Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](LICENSE-DOCS)**.
- **Measurement software & internal controller electronics:** Proprietary; not covered by the open licenses above.
- **Trademarks:** "NanoFarField", "Anten'it", and "Antenom" are trademarks of Antenom Antenna Technologies. No trademark license is granted by the open licenses above.

---

## Support & Community

- **Hardware questions & issue reports:** Open an issue via [GitHub Issues](../../issues).
- **Direct technical support:** [support@antenit.com](mailto:support@antenit.com)
- **Website:** https://www.antenit.com

© 2026 Antenom Antenna Technologies
