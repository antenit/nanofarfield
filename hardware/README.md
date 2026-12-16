# NanoFarField Open Hardware — Antenna Mounting Flanges

This directory contains the open-source 3D-printable **antenna mounting flanges and adapters** for the **NanoFarField** antenna measurement system, along with the system Bill of Materials.

All CAD files in [`flanges/`](flanges) are licensed under **CERN-OHL-S-2.0** (see [`../LICENSE`](../LICENSE)).

---

## Antenna Mounting Flanges (`hardware/flanges/`)

Each part is provided as an editable **STEP (`.stp`)** CAD file (ready for slicing in modern slicers or customizing in CAD for your own antenna fixtures).

| Part Name | File | Bounding Box (mm) | Process / Material | Qty per System | Purpose |
| --- | --- | --- | --- | :---: | --- |
| `RX_Flange` | `RX_Flange.stp` | 78.0 × 82.3 × 147.5 | 3D print (ABS) | 1 | Standard rotating flange for directional / Anten'it antennas on the motorized RX positioner |
| `RX_Flange_Omni_Antennas` | `RX_Flange_Omni_Antennas.stp` | 90.0 × 78.0 × 80.5 | 3D print (ABS) | 1 | Rotating flange adapter for omnidirectional antennas on the motorized RX positioner |
| `TX_Flange` | `TX_Flange.stp` | 84.8 × 48.1 × 227.7 | 3D print (ABS) | 1 | Fixed transmitter antenna mast flange mounted on the TX tripod |
| `Referance_Flange` | `Referance_Flange.stp` | 64.5 × 168.0 × 114.0 | 3D print (ABS) | 1 | Reference antenna mounting flange |
| `Antenna_Holder(RX&TX)` | `Antenna_Holder(RX&TX).stp` | 100.0 × 8.8 × 100.0 | 3D print (ABS) | 2 | Universal 100 × 100 mm antenna mounting plate (attaches to both RX and TX flanges) |

> **Naming convention:** Part filenames intentionally match Section 3.2.4 (*Plastic Parts for Antenna Holder*) of [`../docs/NanoFarField_Manual.pdf`](../docs/NanoFarField_Manual.pdf) so installation diagrams map 1-to-1 to the CAD files.

---

## Designing Custom Antenna Adapters

To mount a custom antenna under test (AUT):

1. Open `RX_Flange.stp` (or `Antenna_Holder(RX&TX).stp`) in FreeCAD, Fusion 360, SolidWorks, or Onshape.
2. Preserve the M3 mounting hole pattern and motor-coupling interface so your fixture mates cleanly with the NanoFarField RX positioner.
3. Keep the antenna's phase center aligned with the azimuth rotation axis and stay within the **1.5 kg** maximum load rating.
4. Prefer non-metallic fasteners (e.g., nylon M3 screws) near the radiating aperture when measuring sensitive high-frequency antennas.

---

## Quick 3D Printing Recommendations

See [`../docs/MANUFACTURING.md`](../docs/MANUFACTURING.md) for full print and installation guidance.

- **Material:** **ABS** (production standard), **ASA**, or **PETG** (avoid standard PLA for outdoor measurements).
- **Nozzle / Layer height:** 0.4 mm nozzle, 0.20 mm layer height.
- **Perimeters & Infill:** 4 perimeters, 30–40% gyroid or cubic infill for mechanical rigidity under antenna loads up to 1.5 kg.
- **Fasteners:** ISO metric M3 screws and M3 butterfly/thumb screws (see Section 4 of [`../docs/NanoFarField_Manual.pdf`](../docs/NanoFarField_Manual.pdf)).
