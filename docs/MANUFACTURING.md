# Flange Printing & Manufacturing Guide

This document provides fabrication and 3D-printing guidelines for the open-source NanoFarField **antenna mounting flanges and adapters** in [`../hardware/flanges/`](../hardware/flanges), along with an overview of Antenom's production and QA workflow. For complete system installation and measurement instructions, see [`NanoFarField_Manual.pdf`](NanoFarField_Manual.pdf).

---

## 1. 3D Printing the Antenna Mounting Flanges

All 6 open-source flange and adapter models in [`../hardware/flanges/`](../hardware/flanges) are produced by FDM 3D printing:

- `RX_Flange.stp`
- `RX_Flange_Omni_Antennas.stp`
- `TX_Flange.stp`
- `Referance_Flange.stp`
- `Antenna_Holder(RX&TX).stp`
- `Tripod_Mount(RX&TX).stp`

### Production Print Parameters

| Parameter | Antenom Production Standard |
| --- | --- |
| **Material / Filament** | High-durability **ABS** |
| **Infill** | **15%** |
| **Supports** | Build-plate supports only where overhangs require them |

### Fit & RF Best Practices

- **Dielectric impact:** Production parts are printed in **ABS at 15% infill** to keep the fixture lightweight and minimize dielectric loading near the antenna under test. Avoid carbon-fiber or metal-filled filaments, as conductive fillers can perturb radiation patterns at GHz frequencies.
- **Fastener clearances:** Verify ISO M3 screw holes and butterfly-screw mounting slots before installing on the tripods and positioner coupling.
- **Load rating:** Keep the Antenna Under Test (AUT) mass within the **1.5 kg** maximum rating and balanced close to the rotation axis.

---

## 2. Production Quality & Compliance Overview

In Antenom's in-house production of complete NanoFarField kits:

1. **Mechanical Production:** Structural parts and flanges are printed in-house using high-durability **ABS at 15% infill** with dimensional verification on mating interfaces.
2. **Electronics & RF Integration:** Controller PCBs are fabricated by external PCB partners and assembled, inspected, and integrated in-house together with the 50–6000 MHz RF amplifier–limiter module.
3. **100% Individual Unit Verification:** Every NanoFarField unit is individually tested before packaging for 0–360° motorized azimuth accuracy, RF gain flatness (~26 dB across 50–6000 MHz), and end-to-end synchronized sweep capture.
4. **Regulatory Compliance:** NanoFarField has passed EMC testing to EN 55011 and EN IEC 61326-1. Official EU and UK Declarations of Conformity and English/German Safety Information leaflets are available in [`compliance/`](compliance).
