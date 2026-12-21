# 512-bit 6T SRAM from a Custom Cell Library

A 512-bit SRAM designed transistor by transistor in Cadence Virtuoso (gpdk045, 45 nm). Every block, from the 6T bit cell, precharge, sense amp and write driver to the decoder, column mux and output register, was drawn by hand as schematic and layout. It was then assembled into four interleaved banks, verified DRC/LVS clean, and timed on the extracted layout.

*USC EE577A (VLSI System Design), Spring 2026 · 2-person team: Parker Chang, Saroj Gupta*

![SRAM architecture](docs/sram_architecture.drawio.svg)

## Results

Post-layout, extracted (Cadence Quantus) and simulated:

| Metric | Value |
|---|---|
| Capacity | 512 bits = 32 words × 16 bits, in 4 banks of 8 × 16 |
| Area | **1,472.0 µm²** |
| Max clock frequency | **390 MHz** |
| Read delay / write delay | 2.57 ns / 2.01 ns |
| Read energy / write energy | 162.25 fJ / 191.25 fJ |
| Leakage power | 1.2325 µW |
| Physical verification | DRC and LVS clean (Cadence Pegasus) on every cell and on the full array |

**Schematic-level timing** (from the earlier pre-layout stage)

| Path | Delay |
|---|---|
| Row decoder (enable → wordline) | 1.06 ns |
| Sense amplifier | 1.06 ns |
| Bitline development | 2.06 ns |
| Read | 0.97 ns |

The bit cell's read and write static noise margins were characterized with butterfly curves (`docs/read_snm.png`, `docs/write_snm.png`).

## How it works

- **Array:** four banks of 8 rows × 16 columns of 6T cells. Each 16-bit word is **interleaved across the banks**, 4 bits per bank, so a column mux in each bank picks 4 of its 16 columns.
- **Addressing:** 5 address bits. `A[4:2]` drive a 3-to-8 row decoder with wordline enable, and `A[1:0]` select the column.
- **Write:** both bit lines are precharged high. When `write_en` rises, the write driver pulls the bit line on the `data_in` side low, which flips the cell.
- **Read:** the bit lines are precharged, the wordline is asserted, and one bit line drops about 100 mV. `sense_en` then fires the sense amplifier, which amplifies the split to full swing. The result is captured by an output latch and register.
- **Verification:** a functional testbench writes and reads back a sequence of 16-bit words and checks every output. The waveform is in `docs/functional_waveform.png`.

![Full 512-bit SRAM layout](docs/sram_512_layout.png)

| | |
|---|---|
| ![6T cell schematic](docs/cell_6t_schematic.png) | ![SRAM bank layout](docs/sram_bank_layout.png) |
| 6T bit cell schematic | One 8 × 16 bank, layout |
| ![LVS clean](docs/sram_512_lvs_clean.png) | ![Functional waveform](docs/functional_waveform.png) |
| Full array: LVS clean | Write/read functional test |

## Cell library

All cells are hand-drawn schematic, symbol and layout, each passing DRC and LVS:

| Cell | Folder |
|---|---|
| 6T SRAM bit cell | `SRAM_cell/` |
| Precharge | `precharge_cell/` |
| Sense amplifier | `sense_amp_cell/` |
| Write driver | `write_driver_cell/` |
| 4:1 mux / column mux | `mux_4to1/`, `column_mux/` |
| 3-to-8 decoder, wordline enable | `dec_3to8/`, `WL_enable/` |
| Output latch / register | `output_latch/`, `output_reg/` |
| NAND2 | `NAND2X1/` |
| Bank and full array | `SRAM_bank/`, `SRAM_512/` |

Layout templates used to build the cells are in `cellTmpl*/`.

## Tools and flow

Cadence Virtuoso (schematic and layout) → Pegasus (DRC/LVS) → Quantus (parasitic extraction) → post-layout simulation driven by hand-written `.vec` stimulus files, with sweeps over transistor sizing. Process: gpdk045.

## Team

Designed jointly by Parker Chang and Saroj Gupta. We worked closely on every stage: cell schematics and layout, array assembly, DRC/LVS, and post-layout characterization, with roughly equal contribution.

## Opening the library

Copy the folder into your Virtuoso workspace, add it to `cds.lib` (`DEFINE <libname> <path>`) with gpdk045 attached, and open `SRAM_512` → `layout`.
