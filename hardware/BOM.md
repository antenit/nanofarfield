# NanoFarField — Bill of Materials (BoM)

A machine-readable copy of this table is available in [`BOM.csv`](BOM.csv).

---

## 1. Open-Source 3D-Printable Antenna Mounting Flanges

All flange CAD files are published in [`flanges/`](flanges) in `.stp` (STEP) format.

| Item | Part Name | Qty | Material / Process | CAD File | Purpose |
| :---: | --- | :---: | --- | --- | --- |
| 1 | `RX_Flange` | 1 | ABS, FDM 3D print (15% infill) | `flanges/RX_Flange.stp` | Standard rotating AUT flange for RX positioner |
| 2 | `RX_Flange_Omni_Antennas` | 1 | ABS, FDM 3D print (15% infill) | `flanges/RX_Flange_Omni_Antennas.stp` | Rotating AUT flange for omnidirectional antennas |
| 3 | `TX_Flange` | 1 | ABS, FDM 3D print (15% infill) | `flanges/TX_Flange.stp` | Fixed transmitter antenna mast flange |
| 4 | `Referance_Flange` | 2 | ABS, FDM 3D print (15% infill) | `flanges/Referance_Flange.stp` | Reference antenna mounting flange |
| 5 | `Antenna_Holder(RX&TX)` | 3 | ABS, FDM 3D print (15% infill) | `flanges/Antenna_Holder(RX&TX).stp` | Universal 100 × 100 mm antenna mounting plate (RX, RX Omni & TX) |
| 6 | `Tripod_Mount(RX&TX)` | 2 | ABS, FDM 3D print (15% infill) | `flanges/Tripod_Mount(RX&TX).stp` | Tripod mounting bracket (RX & TX tripods) |

## 2. NanoFarField System Assemblies (Included in Kit)

| Item | Component | Qty | Specification / Key Details | Notes |
| :---: | --- | :---: | --- | --- |
| 7 | Controller Unit | 1 | Pre-assembled controller with integrated 50–6000 MHz RF amplifier–limiter (~26 dB typical gain) | 21.2 × 16.4 × 4.0 cm; USB (PC), USB-C (motor), SMA (RF) |
| 8 | Motorized Azimuth Positioner (RX) | 1 | Pre-assembled 1-axis motorized positioner (0–360° continuous, 1°–180° step, 1.5 kg max load) | 10.0 × 8.9 × 26.2 cm; tripod-mountable |
| 9 | DC Power Adapter | 1 | 12 V DC, 3 A external AC/DC power supply (100–240 V AC input, CE/LVD/EMC certified) | Powers controller and motorized positioner |

## 3. Cables, Tripods, Fasteners & Accessories (Included in Kit)

| Item | Component | Qty | Specification / Key Details | Notes |
| :---: | --- | :---: | --- | --- |
| 10 | Tripods | 2 | Lightweight extendable tripods (~80 cm / 31.5 in max height) | One for RX positioner, one for TX mount |
| 11 | RF Coaxial Cable — VNA to Amplifier | 1 | 0.3 m, 50 Ω SMA male to SMA male | Connects VNA port to integrated amplifier input |
| 12 | RF Coaxial Cable — TX Side | 1 | 1.0 m, 50 Ω SMA male to SMA male | Connects controller to fixed TX antenna |
| 13 | RF Coaxial Cable — RX Side | 1 | 2.0 m, 50 Ω SMA male to SMA male | Connects controller to rotating RX antenna |
| 14 | PC Data Cable | 1 | 2.0 m USB data cable | Connects Controller Unit to host PC |
| 15 | Motor Interconnect Cable | 1 | 2.0 m USB Type-C to Type-C cable | Connects Controller Unit to RX positioner |
| 16 | VNA Data Cable | 1 | 2.0 m USB Type-C to USB-A cable | Connects VNA to host PC |
| 17 | Mounting Hardware Kit | 1 set | M3×16 plastic (nylon) screws, M3 butterfly screws, nuts | Secures flanges and antenna holders |
| 18 | Carry Bag | 1 | Padded portable transport bag | Fits full NanoFarField kit for field measurements |
| 19 | Printed Safety Information | 1 | English and German safety leaflets | Also in [`../docs/compliance/`](../docs/compliance) |

## 4. Reference Antennas (Anten'it LPDA Set)

| Item | Component | Qty | Frequency Band | Gain Table |
| :---: | --- | :---: | --- | --- |
| 20 | Anten'it LPDA Reference Antenna (Low Band) | 2 | 900 – 2500 MHz | [`../docs/Antenit-LPDA-900-2500MHz.xlsx`](../docs/Antenit-LPDA-900-2500MHz.xlsx) |
| 21 | Anten'it LPDA Reference Antenna (High Band) | 2 | 2000 – 6000 MHz | [`../docs/Antenit-LPDA-2000-6000MHz.xlsx`](../docs/Antenit-LPDA-2000-6000MHz.xlsx) |

## 5. User-Supplied Equipment (Not Included)

| Component | Specification | Notes |
| --- | --- | --- |
| Vector Network Analyzer (VNA) | NanoVNA, LiteVNA, or LibreVNA | 2-port VNA; usable frequency range depends on VNA |
| Windows PC | Windows 10 or Windows 11 with USB port | Runs licensed NanoFarField measurement software |
