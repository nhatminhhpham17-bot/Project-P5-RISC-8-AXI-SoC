# Project P5 — RISC-8 AXI SoC (RTL-to-GDSII on Sky130)

**Author:** Pham Xuan Nhat Minh (`HE200288`)  
**Program:** FPT University — HCL GUVI Semiconductor & VLSI OJT Program  
**PDK & Target:** SkyWater Sky130 (`sky130_fd_sc_hd`, 130 nm) | Target Frequency: **100 MHz**  
**Top Module:** `risc8_soc_top`  
**Toolchain:** Icarus Verilog, GTKWave, Yosys, OpenSTA, LibreLane, Magic / KLayout  
**Signoff Run:** `run_100mhz_clean` (Run 2 — Optimized, Multi-Corner Clean)

## Architecture & RTL Modules (`src/` — 20 Modules)

- **Top-Level & CPU Core:** `risc8_soc_top.v`, `risc8_pipe.v` (5-stage pipeline: IF, ID, EX, MEM, WB with forwarding & hazard control), `alu.v`, `regfile.v`, `prog_rom.v` (256 × 16-bit instruction ROM).
- **AMBA Interconnect:** `axil_master.v`, `axil_interconnect.v` (32-bit 1-to-4 crossbar + `DECERR`), `axil2apb.v`, `axil2reg8.v`.
- **AXI4-Lite Slaves:** `axil_ram.v` (`0x00–0x0F`), `axil_adc.v` + `adc_periph.v` + `adc_sar.v` + `adc_to_bcd.v` (`0x10–0x13`), `axil_timer.v` + `gp_timer.v` (`0x30–0x3A`).
- **APB Peripherals:** `apb_gpio.v` (`0xE0`), `apb_uart.v` + `uart_tx.v` + `uart_rx.v` (`0xF0 / 0xF4 / 0xF8`).

## Repository Structure

```text
.
├── src/            # 20 synthesizable Verilog RTL modules
├── tb/             # Full-chip testbench (tb_soc.v) & AMBA protocol checker (amba_checker.v)
├── scripts/        # RTL/GLS sim, experiments, Yosys synth, OpenSTA, LEC, and waveform scripts
├── constraints/    # Timing constraints (SDC)
├── config.json     # LibreLane RTL-to-GDSII flow configuration
├── reports/        # Synthesis, Pre-Layout STA, LEC logs, and Run 1 / Run 2 metrics JSON
├── results/        # Synthesized netlist (risc8_soc_top.synth.v) & final GDSII (risc8_soc_top.gds)
├── sim/            # Simulation waveform (tb_soc.vcd) & flattened gate-level netlist
├── gtkw/           # GTKWave save files
├── slide_assets/   # Exported waveforms, Yosys schematic, layout & signoff captures
└── README.md
```

## Verification Summary

### 1. Full-Chip RTL Simulation & Architectural Experiments
- **Baseline (`none`):** `TEST PASSED` at `60.85 µs` — `56` AXI4-Lite writes, `608` reads, `552` APB transfers (`0` error responses, `0` protocol errors); `1,956` instructions in `6,075` cycles (`CPI = 3.10`).
- **Peripherals Verified:** UART TX (`"OK"`, `"625mV"` ×3, `"296mV"`), GPIO (`0xA0`, `0x4C`), PWM `25%` & `50%` duty cycles, and input-capture `timer_irq = 1`.

| Experiment | CPI | Freeze | Flush | Stall | Errors | Result |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `none` (Baseline) | `3.10` | `2,432` | `546` | `592` | `0` | PASS |
| `NO_FORWARDING` | `4.03` | `1,869` | `400` | `1,909` | `0` | PASS |
| `APB_WAIT` | `3.60` | `2,980` | `456` | `501` | `0` | PASS |
| `AXI_WAIT` | `3.20` | `2,559` | `527` | `573` | `0` | PASS |
| `APB_WAIT+AXI_WAIT` | `3.73` | `3,102` | `437` | `483` | `0` | PASS |

### 2. Synthesis, Pre-Layout STA, Formal LEC & GLS
- **Synthesis (Yosys + Sky130):** `614` `dfrtp_1` + `23` `dfstp_2` flip-flops; pre-layout chip area = `35,972 µm²`.
- **Pre-Layout STA (100 MHz):** Setup WNS = `+2.606 ns` (`TNS = 0.000 ns`), Hold WNS = `+0.114 ns` (`TNS = 0.000 ns`).
- **Formal LEC:** `781 / 781` `$equiv` cells proven (`0` unproven).
- **Gate-Level Simulation (GLS):** `TEST PASSED` at `279.245 µs` (`0.279 ms`), matching all RTL peripheral outputs.

## Physical Signoff Comparison (LibreLane — 100 MHz)

| Signoff Metric | Run 1 (`run_100mhz`) | Run 2 (`run_100mhz_clean`) |
| :--- | :--- | :--- |
| Die Size (µm) | `301.12 × 311.84` | `305.24 × 315.96` |
| Die Area (µm²) | `93,901.3000` | `96,443.6000` |
| Stdcell Count / Core Utilization | `5,278` / `64.28%` | `6,529` / `70.93%` |
| Setup Buffers Inserted | `0` | `15` |
| Total Wirelength (µm) | `127,382` | `154,103` |
| Setup WNS `nom_tt` (ns) | `+3.6270` | `+4.5864` |
| Setup WNS `max_ss` (ns) | `-0.6278` (FAIL) | `+0.5423` (PASS) |
| Hold WNS worst (ns) | `+0.0803` | `+0.1057` |
| Max Slew / Max Cap Violations | `18` / `2` | `0` / `0` |
| DRC (Magic / KLayout) / LVS / Antenna | `0` / `0` / `0` | `0` / `0` / `0` |
| Total Power / Worst IR Drop | `6.4 mW` / `0.1 mV` | `6.6 mW` / `0.1 mV` |

## Presentation Deliverable

- `P5_RISC8_AXI_SoC_HE200288_6.pptx` (19-slide defense presentation, 16:9)

## Note on Repository Size & Excluded Intermediate Run Files

- **Original Local Size:** The complete local project directory was **1.5 GB**.
- **Root Cause:** Nearly **98%** of the size came from the `runs/` directory containing two full 78-step LibreLane PnR runs:
  - `runs/run_100mhz` (Run 1 — Default): **681 MB**
  - `runs/run_100mhz_clean` (Run 2 — Optimized): **764 MB**
  - Each run stores dozens of intermediate OpenROAD databases, multi-corner parasitics/SPEF, full stage logs, and multiple copies of streamout GDSII files. In addition, the local copy of the third-party Sky130 Liberty file (`lib/sky130_fd_sc_hd__tt_025C_1v80.lib`, **13 MB**) and compiled simulation binaries (`*.out`) added unnecessary weight.
- **Why `runs/` and `lib/` Were Excluded:** Uploading 1.5 GB of intermediate EDA outputs is impractical for GitHub (which enforces strict web upload and repository size limits) and violates standard VLSI repository hygiene, where generated build artifacts and external PDK libraries are never committed to source control. Windows metadata (`*:Zone.Identifier`) was also cleaned before upload.
- **Impact Assessment (No Impact):** Excluding `runs/` and `lib/` does **not** affect functionality, verification integrity, or reproducibility:
  1. All 20 RTL modules (`src/`), testbenches (`tb/`), flow scripts (`scripts/`), timing constraints (`constraints/`), and `config.json` are included, allowing the entire RTL-to-GDSII flow to be reproduced cleanly with any standard Sky130 PDK installation.
  2. Every key signoff deliverable from both runs is preserved in the repository: the final Run 2 signoff-clean GDSII (`results/risc8_soc_top.gds`, `9.8 MB`), synthesized netlist (`results/risc8_soc_top.synth.v`), Run 1 and Run 2 signoff metrics (`reports/run1_100mhz_metrics.json`, `reports/run2_100mhz_clean_metrics.json`), pre-layout synthesis/STA/LEC reports, simulation waveforms (`sim/tb_soc.vcd`, `slide_assets/`), and the defense slide deck.
