# AOI321 Domino Gate: Complex vs Non-Complex

Digital VLSI Design, IIIT Delhi (Prof. Anuj Grover), Group 16, 65 nm CMOS.

**Function:** `Y = NOT(A·B·C + D·E + F)`, built in domino logic in two ways:

- **Complex:** one domino stage. All three branches (ABC, DE, F) sit on one dynamic node. 13 transistors.
- **Non-complex (ours):** three cascaded domino stages: ABC, then + DE, then + F. 25 transistors.

Full explanation: [`AOI321_Domino_Report.pdf`](AOI321_Domino_Report.pdf)
Final slides: [`slides/AOI321_final_deck.pdf`](slides/AOI321_final_deck.pdf)

## Schematics

| Complex | Non-complex |
|---|---|
| ![complex](images/schematics/complex_schematic_sizing.png) | ![non-complex](images/schematics/noncomplex_schematic_sizing.png) |

## Layouts

| Complex (7.80 µm²) | Non-complex (14.35 µm²) |
|---|---|
| ![complex layout](images/layouts/complex_layout_grid.png) | ![non-complex layout](images/layouts/noncomplex_layout_grid.png) |

## Complex vs Non-complex (worst corners, post-layout)

| Metric | Complex | Non-complex | Complex is |
|---|---|---|---|
| Transistors / area | 13 / 7.80 µm² | 25 / 14.35 µm² | 46 % smaller |
| TPD max (SS 1.08 V 125 °C) | 432.05 ps | 635.07 ps | 32 % faster |
| TCD min (FF 1.32 V −40 °C) | 149.91 ps | 142.61 ps | safer hold |
| Dynamic power (FF 1.32 V 125 °C) | 1.3985 µW | 1.970 µW | 29 % lower |
| Static power max (FF 1.32 V 125 °C) | 167.07 nW | 263.7 nW | 37 % lower |
| TPD increase pre → post | +9.7 % | +17.5 % | fewer parasitics |
| Monte Carlo TPD, ±3σ | slowest ≈ 507 ps | fastest ≈ 553 ps | faster on every chip |

## Why

- **Delay:**
  - In the complex gate every input crosses one stage, and the branches are sized for equal strength.
  - In the non-complex gate ABC crosses 3 stages, DE crosses 2 and F crosses 1, so ABC is the slowest path.
- **Power:**
  - The non-complex gate switches three dynamic nodes and three inverters every cycle.
  - It also puts three gates on the clock, and it has twice as many transistors leaking.
- **Layout:** the complex gate shares one precharge, foot, keeper and inverter, so it is about half the area.

## Files

| Path | Contents |
|---|---|
| `AOI321_Domino_Report.pdf` | Design, layout, simulation setup, delay, power, Monte Carlo |
| `slides/` | Final presentation (PDF + PPTX) |
| `netlists/` | Final Eldo testbenches of the non-complex gate (pre- and post-layout) |
| `images/` | Schematics, layouts, DRC/LVS, waveforms, tables, Monte Carlo plots |
| `assignments/` | Individual course assignments 1 and 2 (report, netlists, all figures) |

## Course Assignments

| # | Assignment | Folder |
|---|---|---|
| 1 | CMOS inverter: sizing, 13-track layout, DRC/LVS/PEX, pre- vs post-layout delay and power at SS 1.08 V 125 °C | [`assignments/assignment-1-cmos-inverter`](assignments/assignment-1-cmos-inverter) |
| 2 | Three-input CMOS NAND: logical-effort sizing, 6 PVT corners, 13-track layout, PEX, 100-run Monte Carlo | [`assignments/assignment-2-nand3`](assignments/assignment-2-nand3) |

## Team

- **Complex:** Aditya Gautam (2024030), Shruti Shekhar (2024547)
- **Non-complex:** Nikhil Kumar Thakur (2024383), Jahanvi Kardam (2024274)
