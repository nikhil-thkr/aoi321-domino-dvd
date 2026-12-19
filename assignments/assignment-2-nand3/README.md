# Assignment 2: Three-Input CMOS NAND, 13-Track Layout, PVT and Monte Carlo Characterisation

Digital VLSI Design, IIIT Delhi (Prof. Anuj Grover), Monsoon 2026. Nikhil Kumar Thakur (2024383). 65 nm CMOS, Cadence Virtuoso, Calibre and Eldo.

Full report (51 pages): [`Nikhil_2024383_Assignment2_report.pdf`](Nikhil_2024383_Assignment2_report.pdf)

## 1. Aim

1. Size a three-input CMOS NAND gate, `Y = NOT(A·B·C)`.
2. Check its function, delay and power at six PVT corners.
3. Draw it as a 13-track standard cell, make it DRC and LVS clean, and extract parasitics.
4. Repeat every corner on the extracted layout and compare pre-layout with post-layout.
5. Run 100 Monte Carlo iterations at the worst corner, before and after layout.

## 2. Sizing

The gate was sized with logical effort against a unit inverter:

| Device | Count | W | L |
|---|---|---|---|
| NMOS (series stack A–B–C) | 3 | 0.405 µm | 60 nm |
| PMOS (parallel) | 3 | 0.27 µm | 60 nm |

- **NMOS:** the three NMOS devices are in series, so each one is made 3× the unit width to keep the pull-down as strong as one unit NMOS.
- **PMOS:** in the worst case only one PMOS is on, so each PMOS keeps the unit width.

![schematic](images/report_figures/fig01_schematic_of_the_three_input_nand_gate_in_cadence_virtuoso.png)

## 3. Simulation Setup

| Item | Value |
|---|---|
| Input slope | 10 ps |
| Load | 20 fF |
| Delay | 50 % of the switching input to 50 % of the output |
| Simulator | Eldo, one transient run per corner |

One run measures every arc:

| Window | What switches | Measured |
|---|---|---|
| 0–20 ns | A (B = C = 1) | tpHL_A, tpLH_A |
| 20–40 ns | B (A = C = 1) | tpHL_B, tpLH_B |
| 40–60 ns | C (A = B = 1) | tpHL_C, tpLH_C, dynamic power |
| 60–140 ns | 8 static states ABC = 000 … 111, 10 ns each | leakage in each state → static power |

| PVT | Process | VDD | Temperature |
|---|---|---|---|
| 1 | FF | 1.32 V | −40 °C |
| 2 | FF | 1.32 V | 125 °C |
| 3 | TT | 1.20 V | 25 °C |
| 4 | SS | 1.08 V | 125 °C |
| 5 | SS | 1.08 V | 25 °C |
| 6 | SS | 1.08 V | −40 °C |

## 4. Functional Check

At all six corners, both before and after layout, the output follows the NAND truth table and swings fully from 0 V to VDD.

| PVT 3 (TT) pre-layout | PVT 4 (SS 125 °C) post-layout |
|---|---|
| ![tt](images/report_figures/fig05a_input_and_output_waveforms_at_pvt_3_pre_layout.png) | ![ss](images/report_figures/fig06b_input_and_output_waveforms_at_pvt_4_post_layout.png) |

All twelve waveform plots are `images/report_figures/fig03a`–`fig08b`.

## 5. Layout (13 Tracks)

| Item | Value |
|---|---|
| Height | 13 tracks = 2.6 µm (7 tracks PMOS : 6 tracks NMOS) |
| Width | 2.2 µm |
| Area | 5.72 µm² |
| Gate area before layout (Σ W·L) | 0.1215 µm² |

| Layout with rulers | Zoomed view |
|---|---|
| ![layout](images/report_figures/fig15a_layout_of_the_three_input_nand_gate_in_virtuoso_with_rulers_.png) | ![zoom](images/report_figures/fig15b_zoomed_view_of_the_layout_with_the_rulers.png) |

## 6. Physical Verification and Extraction

| DRC clean | LVS clean |
|---|---|
| ![drc](images/report_figures/fig16a_drc_check_windows.png) | ![lvs](images/report_figures/fig17a_lvs_check_windows.png) |

Calibre xRC writes three files:

| File | Contents |
|---|---|
| `nand3.pex.spi` | Top-level netlist with real source and drain areas and perimeters |
| `nand3.pex.spi.pex` | Parasitic resistances |
| `nand3.pex.spi.nand3.pxi` | Coupling capacitances |

Screenshots of these files:
- Report figures: `fig18`–`fig20`
- Full-size copies: [`images/screenshots/`](images/screenshots)

## 7. Results: Worst-Case Delay at Each Corner

The worst arc is always input C, the NMOS next to ground. When C switches, the output and both internal nodes (net23, net24) have to be charged or discharged together.

| Corner | tpHL pre | tpHL post | tpLH pre | tpLH post | tPD pre | tPD post |
|---|---|---|---|---|---|---|
| FF, 1.32 V, −40 °C | 94.6 ps | 98.2 ps | 116.0 ps | 120.6 ps | 105.3 ps | 109.4 ps |
| FF, 1.32 V, 125 °C | 124.7 ps | 131.9 ps | 133.9 ps | 140.0 ps | 129.3 ps | 135.9 ps |
| TT, 1.20 V, 25 °C | 157.2 ps | 168.1 ps | 163.5 ps | 171.1 ps | 160.3 ps | 169.6 ps |
| SS, 1.08 V, 125 °C | 287.0 ps | **317.2 ps** | 243.2 ps | 256.1 ps | 265.1 ps | 286.7 ps |
| SS, 1.08 V, 25 °C | 252.9 ps | 275.9 ps | 229.3 ps | 240.4 ps | 241.1 ps | 258.2 ps |
| SS, 1.08 V, −40 °C | 223.2 ps | 241.8 ps | 214.9 ps | 224.5 ps | 219.0 ps | 233.1 ps |

- The overall worst case is the post-layout tpHL at SS, 1.08 V, 125 °C: 317.2 ps.
- Average tPD increases by +3.1 % at FF −40 °C and by up to +7.1 % at SS 125 °C after layout.
- The Eldo result screens are `fig09`–`fig14` (pre-layout) and `fig21`–`fig26` (post-layout).

![worst-case delay](images/report_figures/fig39_worst_case_tphl_and_tplh_at_each_pvt_corner_pre_and_post_lay.png)

## 8. Results: Worst-Case Power at Each Corner

| Corner | Static pre | Static post | Dynamic pre | Dynamic post |
|---|---|---|---|---|
| FF, 1.32 V, −40 °C | 4.19 nW (110) | 6.08 nW (100) | 3.804 µW (C) | 3.948 µW (C) |
| FF, 1.32 V, 125 °C | **42.44 nW (011)** | 42.36 nW (011) | 3.833 µW (C) | **3.989 µW (C)** |
| TT, 1.20 V, 25 °C | 5.12 nW (110) | 7.33 nW (110) | 3.157 µW (C) | 3.285 µW (C) |
| SS, 1.08 V, 125 °C | 6.81 nW (110) | 9.73 nW (110) | 2.571 µW (C) | 2.683 µW (C) |
| SS, 1.08 V, 25 °C | 4.86 nW (110) | 7.16 nW (110) | 2.558 µW (C) | 2.664 µW (C) |
| SS, 1.08 V, −40 °C | 3.85 nW (110) | 5.69 nW (110) | 2.550 µW (C) | 2.651 µW (C) |

The value in brackets is the input vector ABC that leaks most (static) or the input that is switching (dynamic).

- **Dynamic power** tracks the supply: about 3.8 µW at 1.32 V, 3.16 µW at 1.20 V and 2.55 µW at 1.08 V. It rises by about 4 % after layout because of the extra capacitance.
- **Static power** peaks at 42.4 nW in state 011 at FF 125 °C. In that state only the top NMOS (A) is off, so the full supply sits across a single device and there is no stack effect to reduce the leakage.

![worst-case power](images/report_figures/fig40_worst_case_static_and_dynamic_power_at_each_pvt_corner_pre_a.png)

## 9. Monte Carlo (SS, 1.08 V, 125 °C, 100 Runs)

Both runs use the same seed, 24383. Iteration 100 therefore has the same random device values before and after layout, which gives a direct comparison:

| Quantity | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tpHL | 274.2 ps | 300.6 ps | +9.6 % |
| tpLH | 233.0 ps | 242.2 ps | +4.0 % |
| tPD | 253.6 ps | 271.4 ps | +7.0 % |
| Static power | 2.22 nW | 3.06 nW | +38 % |
| Dynamic power | 2.571 µW | 2.683 µW | +4.4 % |

- Static power has the widest relative spread of the five quantities, because leakage depends exponentially on the threshold voltage.
- After layout the distributions shift to the right, but their relative spread stays about the same.

| tpHL, tpLH and tPD (pre) | tpHL, tpLH and tPD (post) |
|---|---|
| ![mc pre](images/report_figures/fig29_mc_pre_pdf_of_tphl_tplh_and_tpd.png) | ![mc post](images/report_figures/fig35_mc_post_pdf_of_tphl_tplh_and_tpd.png) |

All Monte Carlo plots:
- Pre-layout: `fig27`–`fig32`
- Post-layout: `fig33`–`fig38`

## 10. How to Run

```sh
cd netlists
# pre-layout (schematic netlist)
eldo nand3_pre.cir        # results in nand3_pre.chi, waveforms: ezwave nand3_pre.wdb &
# post-layout (needs nand3.pex.spi* from Calibre xRC in the same folder)
eldo nand3_post.cir
```

Each deck has switches you set by commenting blocks in or out:

- **SWITCH 1:** keep one PVT corner block active.
- **SWITCH 3:** Monte Carlo; turn it on only for SS, 1.08 V, 125 °C.
- **`nand3_all.cir`** is a single combined deck. It also has **SWITCH 2**, which chooses between the pre-layout and post-layout netlist.

The 65 nm model file is included from `/modelfile_65nm/minNminP.cir` on the lab server.

## 11. Files

| Path | Contents |
|---|---|
| `Nikhil_2024383_Assignment2_report.pdf` | Full report: sizing, setup, all corners, layout, DRC/LVS, PEX, Monte Carlo, worst cases |
| `netlists/nand3_pre.cir` | Pre-layout Eldo testbench: 6 corners and Monte Carlo |
| `netlists/nand3_post.cir` | Post-layout Eldo testbench on the extracted netlist |
| `netlists/nand3_all.cir` | One combined deck with a pre/post switch |
| `images/report_figures/fig01`–`02` | Schematic and exported netlist |
| `images/report_figures/fig03a`–`fig08b` | Input and output waveforms, 6 corners, pre and post |
| `images/report_figures/fig09`–`fig14` | Eldo results, pre-layout |
| `images/report_figures/fig15a`–`fig20` | Layout, DRC, LVS, extracted netlist and parasitics |
| `images/report_figures/fig21`–`fig26` | Eldo results, post-layout |
| `images/report_figures/fig27`–`fig38` | Monte Carlo distributions and Eldo output, pre and post |
| `images/report_figures/fig39`–`fig40` | Worst-case delay and power summary |
| `images/screenshots/` | Full-size views of the three Calibre xRC output files |
