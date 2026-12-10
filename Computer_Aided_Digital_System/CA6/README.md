# Eyeriss-Inspired CNN Accelerator: A Parameterizable Array of Processing Elements

A Verilog implementation of a multi-PE convolution accelerator in the style of the [Eyeriss](https://eyeriss.mit.edu/) architecture, developed as the extra-credit project of a Computer-Aided Design of Digital Systems course. The design chains a configurable number of Eyeriss-style Processing Elements (PEs), feeds them from a shared Global Buffer under a dedicated controller, accumulates partial sums from PE to PE, and writes the final convolution result back to the buffer.

**Institution:** University of Tehran, School of Electrical and Computer Engineering
**Course:** Computer-Aided Design of Digital Systems (Winter 1403 / 2024–25)
**Authors:** Babak Hosseini Mohtasham, Kiarash Khorasani
**Assignment specification:** [`doc/CAD-CA6.pdf`](./doc/CAD-CA6.pdf) (Persian) · **Project report:** [`doc/Report_CAD6_810101408_810101413.pdf`](./doc/Report_CAD6_810101408_810101413.pdf) (Persian)

---

## Overview

Eyeriss accelerates convolutional layers with a 2-D grid of PEs, each of which performs a 1-D convolution of one filter row against one input-feature-map (ifmap) row, so that the results can be accumulated along the array into 2-D (and higher-dimensional) convolutions. This project builds the array-level integration on top of a single PE designed in the course's earlier assignments (a datapath in CA4 and its controllers in CA5).

**Objectives:**

1. Build a `PE_generator` module that, given a parameter `N`, instantiates `N` PEs and connects them into a chain through partial-sum (psum) FIFOs.
2. Implement a Global Buffer that holds filters and input data in one half and receives results in the other half (32 KB in the specification: 16 KB for inputs and filters, 16 KB for outputs).
3. Design a controller that loads each PE's filter and ifmap row, starts all PEs together, waits for completion, and drains the accumulated output to the Global Buffer.
4. Verify the array in ModelSim on the Eyeriss v1 PE scenarios given in the assignment.

## Architecture

```
                 ┌──────────────── Global Buffer (read side) ────────────────┐
                 │                                                           │
          filter / ifmap FIFOs (one pair per PE, written by the controller)   │
                 │            │            │                                 │
              ┌──▼──┐      ┌──▼──┐      ┌──▼──┐                              │
   0 ───────► │ PE0 │ ───► │ PE1 │ ───► │ PE2 │ ──► … ──► PE(N-1)            │
              └──┬──┘ psum └──┬──┘ psum └──┬──┘ FIFO         │               │
                 └──── psum FIFOs (valid/ready handshake) ───┘               │
                                                              ▼              │
                                                  Global Buffer (write side, upper half)
```

| Component | Description |
|---|---|
| **`PE_generator`** (top level) | Parameterized by `N`, data/address widths, buffer depths. Uses a Verilog `generate` loop to instantiate `N` PEs, each with its own filter FIFO, ifmap FIFO, and psum FIFO. PE *i*'s psum FIFO feeds PE *i+1*'s psum input, so partial sums accumulate along the chain; the last PE's FIFO feeds the Global Buffer |
| **`Controller_PE_generator`** | 8-state FSM (`IDLE → WAIT → FILTER → START → IFMAP → RUN → WRITE_OUTPUT → DONE`). Loads every PE's filter row, pulses start for all PEs, streams one ifmap row to each PE so they begin working almost simultaneously, switches the PEs into psum-accumulation mode, then drains the last PE's results into the output half of the buffer. Address generation uses counters over filter index, ifmap index, and PE index |
| **`Global_buffer`** | Parameterized memory (`DATA_WIDTH`, `ADDR_WIDTH`, `DEPTH`). Inputs and filters occupy the lower half; the controller's write-address counter starts at the midpoint, so outputs go to the upper half. Initialized from a hex file on reset |
| **`Processing_element`** | Eyeriss-style PE from the earlier assignments: filter scratchpad (SRAM-type), ifmap and psum scratchpads (register-type), read-address generator, a pipelined multiply–accumulate datapath, a 12-state main control unit, valid/ready handshaking on its FIFO interfaces, and zero-skipping for zero-valued ifmap entries |
| **`Circular_buffer`** | Parameterized FIFO (separate datapath and controller) used between the Global Buffer and each PE, and between PEs |

**PE operating modes.** The PE supports the three Eyeriss v1 scenarios shown in the assignment's worked examples: (1) one filter shared across two interleaved ifmaps, (2) one ifmap shared across two interleaved filters, and (3) interleaved filters and ifmaps together. For this assignment the PE gained start-of-row / end-of-row signals so it can read directly from a file-initialized buffer without external framing.

## Repository Structure

| Path | Description |
|---|---|
| [`src/hdl/`](./src/hdl) | All Verilog sources: `PE_generator.v` (top), `Controller_PE_generator.v`, `Global_buffer.v`, `Processing_element.v` and its submodules (`Main_control_unit.v`, `Pipeline.v`, `Read_address_generator.v`, scratchpads, read/write buffer controllers), and the FIFO modules |
| [`sim/tb/`](./sim/tb) | Testbenches: array-level `Processing_element_tb2.v` (mode 2) and `Processing_element_tb3.v` (mode 3), plus unit testbenches for the scratchpads, buffer controllers, and read-address generator |
| [`sim/mode2.txt`](./sim/mode2.txt), [`sim/mode3.txt`](./sim/mode3.txt) | Global Buffer memory images (filters, ifmaps, and the reference outputs) for the two array-level tests |
| [`sim/sim_top.tcl`](./sim/sim_top.tcl) | ModelSim script that compiles the design and runs the selected testbench |
| [`sim/examples.pdf`](./sim/examples.pdf) | Worked PE scenarios from the assignment, used as reference data |
| [`doc/`](./doc) | Assignment specification and project report |

## Test Configurations

Both array-level tests use `N = 3` PEs, 16-bit signed data, stride 1, and a 1000-word Global Buffer:

| Test | Mode | Filter size (per PE) | Ifmap size (per PE) | Scenario |
|---|---|---|---|---|
| `Processing_element_tb2` | 2 | 5 (two interleaved filters → 10) | 10 | One ifmap shared by two filters; 6 outputs per filter, interleaved |
| `Processing_element_tb3` | 3 | 6 (two filters of 3, interleaved) | 10 (two ifmaps of 5, interleaved) | Both interleaved; 5 outputs after accumulation across the 3 PEs |

Each memory image stores the PE filters, then the PE ifmap rows, then the reference output values that the accumulated result should equal.

## Verification

Verification is done by simulation in ModelSim. The project report describes the final check as running the integrated array on the combination of the two test cases from the previous assignment and confirming that the accumulated output equals the sum of the individual per-PE results.

The testbenches are stimulus-only (reset, pulse `Start`, run for a fixed time, `$stop`) and results are inspected in the waveform against the reference outputs stored in the memory images; they do not contain self-checking assertions. Quantitative hardware metrics (synthesis area, clock frequency, cycle counts, power) were not part of this assignment and are not reported.

## Reproducing the Simulation

1. Open ModelSim and `cd` into the `sim/` directory.
2. Select the testbench by editing `set TB` in [`sim_top.tcl`](./sim/sim_top.tcl) (`Processing_element_tb2` or `Processing_element_tb3`).
3. Make sure the memory image matches the testbench: [`Global_buffer.v`](./src/hdl/Global_buffer.v) currently loads `mode3.txt` on reset, so change the `$readmemh` file name to `mode2.txt` to run the mode 2 test.
4. Run `do sim_top.tcl`. The script compiles all sources and runs the simulation; the final results appear in the Global Buffer's upper half (starting at address 500 for the 1000-word configuration).

## Notes on Scope

- The array is a **1-D chain of `N` PEs** (one column of an Eyeriss-style array, with partial sums accumulating along the chain), not the full 12 × 14 two-dimensional grid or its network-on-chip.
- The Global Buffer is **parameterized by depth**: the specification calls for 32 KB split evenly between inputs and outputs, while the provided testbenches simulate it at 1000 × 16-bit words to keep simulation fast.
- Array-level tests cover **modes 2 and 3**; mode 1 is implemented in the PE but not exercised by an array-level testbench.
- The PE and its submodules come from the course's earlier assignments; this assignment's own contributions are the Global Buffer, the array controller, the `PE_generator` integration, and small PE modifications.
- The assignment PDF and project report are written in Persian.
