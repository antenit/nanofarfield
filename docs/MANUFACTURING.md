# Flange Printing & Manufacturing Guide

This document provides fabrication and 3D-printing guidelines for the open-source NanoFarField **antenna mounting flanges and adapters** in [`../hardware/flanges/`](../hardware/flanges), along with an overview of Antenom's production and QA workflow. For complete system installation and measurement instructions, see [`NanoFarField_Manual.pdf`](NanoFarField_Manual.pdf).

---

## 1. 3D Printing the Antenna Mounting Flanges

All 5 open-source flange and adapter models in [`../hardware/flanges/`](../hardware/flanges) are produced by FDM 3D printing:

- `RX_Flange.stp` / `.stl`
- `RX_Flange_Omni_Antennas.stp` / `.stl`
- `TX_Flange.stp` / `.stl`
- `Referance_Flange.stp` / `.stl`
- `Antenna_Holder(RX&TX).stp` / `.stl`

### Recommended Print Parameters

| Parameter | Antenom Production Standard | Alternative for Custom Prints |
| --- | --- | --- |
| **Filament** | High-durability **ABS** | **ASA** or **PETG** (avoid standard PLA for outdoor/sun-exposed operation) |
| **Nozzle** | 0.4 mm | 0.4 mm |
| **Layer Height** | 0.20 mm | 0.20 mm |
| **Perimeters / Walls** | 4 perimeters (≥ 1.6 mm wall) | 3–4 perimeters |
| **Top / Bottom Layers** | 5 layers (1.0 mm) | 4–5 layers |
| **Infill** | 30–40% gyroid or cubic | 30–40% gyroid or cubic |
| **Supports** | Build-plate supports only where overhangs require them | Snug / tree supports |

### Fit & RF Best Practices

- **Dielectric impact:** Keep infill moderate (30–40%) and avoid carbon-fiber or metal-filled filaments, as conductive fillers can perturb antenna radiation patterns at GHz frequencies. Pure ABS, ASA, or PETG have low RF loss.
- **Fastener clearances:** Verify ISO M3 screw holes and butterfly-screw mounting slots before installing on the tripods and positioner coupling.
- **Load rating:** Keep the Antenna Under Test (AUT) mass within the **1.5 kg** maximum rating and balanced close to the rotation axis.

---

## 2. Production Quality & Compliance Overview

In Antenom's in-house production of complete NanoFarField kits:

1. **Mechanical Production:** Structural parts and flanges are printed in-house using high-durability ABS with dimensional verification on mating interfaces.
2. **Electronics & RF Integration:** Controller PCBs are fabricated by external PCB partners and assembled, inspected, and integrated in-house together with the 50–6000 MHz RF amplifier–limiter module.
3. **100% Individual Unit Verification:** Every NanoFarField unit is individually tested before packaging for 0–360° motorized azimuth accuracy, RF gain flatness (~26 dB across 50–6000 MHz), and end-to-end synchronized sweep capture.
4. **Regulatory Compliance:** NanoFarField has passed EMC testing to EN 55011 and EN IEC 61326-1. Official EU and UK Declarations of Conformity and English/German Safety Information leaflets are available in [`compliance/`](compliance).
