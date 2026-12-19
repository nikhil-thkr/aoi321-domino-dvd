# Assignment 1: CMOS Inverter, 13-Track Layout, Pre- and Post-Layout Characterisation

Digital VLSI Design, IIIT Delhi (Prof. Anuj Grover), Monsoon 2026. Nikhil Kumar Thakur (2024383). 65 nm CMOS, Cadence Virtuoso, Calibre and Eldo.

Full report: [`Nikhil_2024383_Assignment1_report.pdf`](Nikhil_2024383_Assignment1_report.pdf)

## 1. Aim

The assignment covers the full flow for one standard cell:

1. Size a CMOS inverter so that it meets a delay target at the worst corner.
2. Draw it as a 13-track standard cell.
3. Check the layout with DRC and LVS, and extract its parasitics (PEX).
4. Simulate the schematic and the extracted layout, then compare delay and power.

## 2. Specification

| Item | Value |
|---|---|
| Delay target | tpLH ≈ tpHL < 60 ps |
| Corner | Slow-Slow (SS) |
| Supply | VDD = 1.08 V |
| Temperature | 125 °C |
| Load | CL = 20 fF |
| Input | Pulse 0 → 1.08 V, 20 ps rise and fall, 5 ns high, 10 ns period |
| Measured | tpLH, tpHL, tp, rise and fall time, dynamic power, static power |

## 3. Schematic and Sizing

| Device | Type | W | L | Fingers |
|---|---|---|---|---|
| M0 (pull-up) | `psvtlp` PMOS | 1.65 µm | 60 nm | 3 |
| M1 (pull-down) | `nsvtlp` NMOS | 0.90 µm | 60 nm | 3 |

The PMOS is wider than the NMOS so that the rising and falling delays come out almost equal. Before moving to Eldo, the schematic was first checked in ADE L (Spectre).

| Sized schematic | ADE L transient (in / out) |
|---|---|
| ![schematic](images/03_schematic_sized.png) | ![ADE L](images/06_ade_transient_schematic.png) |

The other figures for this step:
- ADE L stimulus setup: [`05_ade_stimuli.png`](images/05_ade_stimuli.png)
- Schematic in ADE L: [`04_schematic_ade_l.png`](images/04_schematic_ade_l.png)
- Exported netlist: [`07_extracted_netlist.png`](images/07_extracted_netlist.png)

## 4. Layout (13 Tracks)

The cell is 13 tracks tall, with a 0.2 µm pitch, so the cell height is 2.6 µm:

- **PMOS / N-well half:** 7 tracks, 1.4 µm, from the VDD rail centreline down to the PMOS active region.
- **NMOS / P-substrate half:** 6 tracks, 1.2 µm, from the VSS rail centreline up to the NMOS active region.
- **Layers used:** OD (active), PO (poly), NWELL, CO (contact), M1, NP and PP.

| 13-track layout | Ruler check (2.6 µm = 1.4 + 1.2 µm) |
|---|---|
| ![layout](images/09_layout_13_track.png) | ![rulers](images/10_layout_ruler_measurements.png) |

| Device | Total width | Height | Active area |
|---|---|---|---|
| PMOS | 1.36 µm | 1.4 µm | 1.904 µm² |
| NMOS | 1.36 µm | 1.2 µm | 1.632 µm² |
| **Total** | | | **3.536 µm²** |

The other layout figures:
- Visible layers: [`08_layout_layers.png`](images/08_layout_layers.png)
- Layer palette: [`11_layer_palette.png`](images/11_layer_palette.png)

## 5. Physical Verification

| DRC: clean | LVS: netlists match |
|---|---|
| ![DRC](images/18_drc_clean.png) | ![LVS](images/19_lvs_clean.png) |

Calibre xRC extracted the parasitic resistances and capacitances. The post-layout simulation uses this extracted netlist (`inv.pex.spi`):

- Resistances: [`31_parasitic_resistances.png`](images/31_parasitic_resistances.png)
- Capacitances: [`32_parasitic_capacitances.png`](images/32_parasitic_capacitances.png)
- Coupling netlist `inv.pex.spi.inv.pxi`: [`33_parasitic_coupling_pxi.png`](images/33_parasitic_coupling_pxi.png)

## 6. Simulation Setup (Eldo)

Each testbench does four things:

1. Loads the 65 nm model file.
2. Instantiates the inverter: the schematic netlist for the pre-layout run, or the PEX netlist for the post-layout run.
3. Sets the SS, 1.08 V, 125 °C corner and adds the 20 fF load.
4. Adds `.measure` statements for the quantities below.

- **Delays:** tpLH and tpHL, measured at the 50 % points.
- **Rise and fall times.**
- **Supply current**, integrated over:
  - stable-low and stable-high regions, for static power;
  - the switching spikes, for dynamic power.

The decks are shown in the report as screenshots:
- Pre-layout: `20`–`24_cir_pre_layout_*.png`
- Post-layout: `25`–`29_cir_post_layout_*.png`

## 7. Results

| Parameter | Pre-layout | Post-layout | Change |
|---|---|---|---|
| tpLH | 50.87 ps | 52.48 ps | +3.15 % |
| tpHL | 50.88 ps | 52.04 ps | +2.27 % |
| tp (average) | 50.88 ps | 52.26 ps | +2.71 % |
| Rise time | 70.24 ps | 71.91 ps | +2.37 % |
| Fall time | 67.02 ps | 68.48 ps | +2.18 % |
| Dynamic power | 2.77 µW | 2.76 µW | −0.41 % |
| Static power | 49.78 nW | 79.65 nW | +60.02 % |

| Pre-layout waveforms | Post-layout waveforms |
|---|---|
| ![pre](images/14_waveforms_pre_layout.png) | ![post](images/15_waveforms_post_layout.png) |

The Eldo output logs and the supply current:
- Pre-layout log: [`12_eldo_results_pre_layout.png`](images/12_eldo_results_pre_layout.png)
- Post-layout log: [`13_eldo_results_post_layout.png`](images/13_eldo_results_post_layout.png)
- Supply current I(Vsup): [`17_supply_current_ivsup.png`](images/17_supply_current_ivsup.png)
- Dynamic power log: [`30_dynamic_power_log.png`](images/30_dynamic_power_log.png)

## 8. Observations

- **Timing:** both delays stay under 60 ps after layout, with about 8 ps of slack left.
  - Extraction adds RC on the input and output nets, so both edges slow down by about 2–3 %.
  - tpLH and tpHL stay balanced after extraction.
- **Dynamic power is almost unchanged:** it is set mainly by the 20 fF load, CL·VDD²·f. The few fF of wiring capacitance hardly matter.
- **Static power rises by 60 %:** extraction adds drain and source diffusion areas and junction diodes, which add leakage paths in the off state.

## 9. Files

| Path | Contents |
|---|---|
| `Nikhil_2024383_Assignment1_report.pdf` | Full report: sizing, layout, DRC/LVS, PEX, Eldo decks, results |
| `images/01`–`07` | Virtuoso setup, schematic, ADE L stimulus and transient, netlist |
| `images/08`–`11` | Layout, 13-track ruler check, layer palette |
| `images/12`–`17` | Eldo result logs, waveforms, supply current |
| `images/18`–`19` | DRC and LVS reports |
| `images/20`–`30` | Pre- and post-layout Eldo decks and power logs |
| `images/31`–`33` | Extracted parasitic R, C and coupling netlist |
