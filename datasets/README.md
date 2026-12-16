# Validation Datasets & Reference Antenna Data

NanoFarField measurement accuracy has been validated against **CST Studio Suite** full-wave electromagnetic simulations using an Anten'it Horn antenna across 2.4–4.2 GHz in both E-plane and H-plane cuts, achieving agreement within **±1.5 dB**.

## Reference Antenna Gain Tables

Calibrated gain tables for Anten'it LPDA reference antennas are published in [`../docs/`](../docs):

- [`docs/Antenit-LPDA-900-2500MHz.xlsx`](../docs/Antenit-LPDA-900-2500MHz.xlsx) — 900–2500 MHz LPDA reference antenna gain data
- [`docs/Antenit-LPDA-2000-6000MHz.xlsx`](../docs/Antenit-LPDA-2000-6000MHz.xlsx) — 2000–6000 MHz LPDA reference antenna gain data

## CST Studio vs. NanoFarField Comparison Plots

Sample comparison plots (2.4–2.6 GHz, E-plane and H-plane):

<p align="center">
  <img src="../images/cst-vs-measured-eplane-2400-2600mhz.jpg" alt="CST vs Measured E-plane 2400-2600 MHz" width="420">
  <img src="../images/cst-vs-measured-hplane-2400-2600mhz.jpg" alt="CST vs Measured H-plane 2400-2600 MHz" width="420">
</p>

## Raw Simulation & Measurement Files

Raw `.XLSX` and `.TXT` comparison datasets (CST Studio simulated patterns alongside NanoFarField measured patterns) will be added to this folder so backers and researchers can independently reproduce and verify the published comparisons.
