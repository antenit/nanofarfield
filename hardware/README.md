# NanoFarField Open Hardware — Antenna Mounting Flanges

This directory contains the open-source 3D-printable **antenna mounting flanges and adapters** for the **NanoFarField** antenna measurement system, along with the system Bill of Materials.

---

## Antenna Mounting Flanges (`hardware/flanges/`)

Each part is provided as an editable **STEP (`.stp`)** CAD file (ready for slicing in modern slicers or customizing in CAD for your own antenna fixtures).

| Part Name | File | Bounding Box (mm) | Process / Material | Qty per System | Purpose |
| --- | --- | --- | --- | :---: | --- |
| `RX_Flange` | `RX_Flange.stp` | 78.0 × 82.3 × 147.5 | 3D print (ABS, 15% infill) | 1 | Standard rotating flange for directional / Anten'it antennas on the motorized RX positioner |
| `RX_Flange_Omni_Antennas` | `RX_Flange_Omni_Antennas.stp` | 90.0 × 78.0 × 80.5 | 3D print (ABS, 15% infill) | 1 | Rotating flange adapter for omnidirectional antennas on the motorized RX positioner |
| `TX_Flange` | `TX_Flange.stp` | 84.8 × 48.1 × 227.7 | 3D print (ABS, 15% infill) | 1 | Fixed transmitter antenna mast flange mounted on the TX tripod |
| `Referance_Flange` | `Referance_Flange.stp` | 64.5 × 168.0 × 114.0 | 3D print (ABS, 15% infill) | 2 | Reference antenna mounting flange |
| `Antenna_Holder(RX&TX)` | `Antenna_Holder(RX&TX).stp` | 100.0 × 8.8 × 100.0 | 3D print (ABS, 15% infill) | 3 | Universal 100 × 100 mm antenna mounting plate (attaches to RX, RX Omni, and TX flanges) |
| `Tripod_Mount(RX&TX)` | `Tripod_Mount(RX&TX).stp` | 84.8 × 48.1 × 28.4 | 3D print (ABS, 15% infill) | 2 | Tripod mounting bracket (one each for the RX and TX tripods) |

> **Naming convention:** Part filenames intentionally match Section 3.2.4 (*Plastic Parts for Antenna Holder*) of [`../docs/NanoFarField_Manual.pdf`](../docs/NanoFarField_Manual.pdf) so installation diagrams map 1-to-1 to the CAD files.

---

## Designing Custom Antenna Adapters

To mount a custom antenna under test (AUT):

1. Open `RX_Flange.stp` (or `Antenna_Holder(RX&TX).stp`) in FreeCAD, Fusion 360, SolidWorks, or Onshape.
2. Preserve the M3 mounting hole pattern and motor-coupling interface so your fixture mates cleanly with the NanoFarField RX positioner.
3. Keep the antenna's phase center aligned with the azimuth rotation axis and stay within the **1.5 kg** maximum load rating.
4. Use non-metallic fasteners (such as the included M3×16 plastic screws) near the radiating aperture when measuring sensitive high-frequency antennas.

---

## Quick 3D Printing Recommendations

See [`../docs/MANUFACTURING.md`](../docs/MANUFACTURING.md) for full print and installation guidance.

- **Material:** **ABS** (production standard; avoid conductive/carbon-filled filaments for RF measurements).
- **Infill:** **15% infill** (production standard — keeps the mount lightweight and minimizes dielectric perturbation at RF frequencies).
- **Fasteners:** M3×16 plastic screws and M3 butterfly/thumb screws (see Section 4 of [`../docs/NanoFarField_Manual.pdf`](../docs/NanoFarField_Manual.pdf)).
