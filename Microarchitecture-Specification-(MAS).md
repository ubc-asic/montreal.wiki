**Project:** RV32E Multicycle/Pipelined CPU  
**Target:** TinyTapeout  
**Verification:** UVM + Formal  
**Revision:** 0.1 (Draft)  
**Status:** Work In Progress

---
 
## Table of Contents
 
1. [Introduction](#1-introduction)
   - [Block Diagram](#11-block-diagram)
2. [Interfaces](#2-interfaces)
   - [Clock Signals](#21-clock-signals)
   - [Reset Signals](#22-reset-signals)
   - [Other Signals](#23-other-signals)
3. [Requirements](#3-requirements)
   - [Functional Requirements](#31-functional-requirements)
   - [Performance Requirements](#32-performance-requirements)
   - [Area Requirements](#33-area-requirements)
4. [Design Details](#4-design-details)
   - [Pipeline Architecture](#41-pipeline-architecture)
   - [Datapath](#42-datapath)
   - [Control Unit](#43-control-unit)
   - [Memory Architecture](#44-memory-architecture)
   - [QSPI Interface](#45-qspi-interface)
   - [Boot Sequence](#46-boot-sequence)
5. [Registers](#5-registers)
   - [Register File](#51-register-file)
   - [Control and Status Registers (CSRs)](#52-control-and-status-registers-csrs)
   - [Internal Pipeline Registers](#53-internal-pipeline-registers)
6. [Verification Plan](#6-verification-plan)
7. [Open Questions](#7-open-questions)
---

## 1. Introduction
 
This document describes the microarchitecture of a RISC-V RV32E processor targeting the [TinyTapeout](https://tinytapeout.com/) shuttle. The design implements the RISC-V base integer ISA in its embedded variant (RV32E), with 16 general-purpose registers and a 32-bit data path.
 
The processor is a multicycle/pipelined implementation using a modified Harvard memory architecture. Instruction memory (IMEM) is fetched from an external QSPI flash device connected via the [QSPI PMOD](https://store.tinytapeout.com/products/QSPI-Pmod-p716541602). Data memory (DMEM) is a small on-chip SRAM. The chip is intended to be programmed and tested via the TinyTapeout carrier board's RP2040 over SPI.
 
**ISA:** RV32E (RV32I base, 16 registers)
**Supported extensions:** _(TBD — Zicsr, M-extension TBD)_
**Pipeline depth:** _(TBD — 3 or 5 stage)_
 
---
 
### 1.1 Block Diagram



---
 
## 2. Interfaces
 
TinyTapeout exposes a fixed port list. This section maps the CPU's logical signals to the physical TinyTapeout pins and documents their electrical and timing properties.
 
Signal names follow the pattern: **Ref Name** = logical name used inside the RTL; **Instantiated Name** = name as wired at `tb.dut` (TinyTapeout wrapper).
 
---
 
### 2.1 Clock Signals
 
| Ref Signal Name | Instantiated Name | Direction | Type   | Driving Edge | Description |
|-----------------|-------------------|-----------|--------|-------------|-------------|
|         |            | | | ||
 
 
---

### 2.2 Reset Signals
 
| Ref Signal Name | Instantiated Name | Direction | Type   | Assert Level | Deassertion Edge  | Description |
|-----------------|-------------------|-----------|--------|-------------|-------------------|-------------|
|         |           | |   |   |  |  |
 
> **Reset release timing:** `rst_n` must be deasserted synchronously with respect to `clk` after the QSPI flash power-up time has elapsed (see §4.6 Boot Sequence).
 
---

### 2.3 Other Signals
 
The table below covers all remaining interface signals. TinyTapeout provides 8 dedicated input bits (`ui_in[7:0]`), 8 bidirectional bits (`uio[7:0]`), 8 dedicated output bits (`uo_out[7:0]`), and miscellaneous control lines.
 
| Ref Signal Name    | Instantiated Name   | Direction | Width | Reset Value | Description |
|--------------------|---------------------|-----------|-------|-------------|-------------|
| `qspi_sck`         |         | Output    | 1     | `0`         | QSPI serial clock to flash. Derived from `clk` via clock-enable gating (not a separate clock domain). |
| `qspi_cs_n`        |          | Output    | 1     | `1`         | QSPI chip-select, active-low. Held high during reset and idle. |
| `qspi_io[0]`       |             | Bidir     | 1     | `Z`         | QSPI data line 0 (MOSI in SPI mode, IO0 in quad mode). |
| `qspi_io[1]`       |           | Bidir     | 1     | `Z`         | QSPI data line 1 (MISO in SPI mode, IO1 in quad mode). |
| `qspi_io[2]`       |             | Bidir     | 1     | `Z`         | QSPI data line 2 (IO2 / WP# in quad mode). |
| `qspi_io[3]`       |             | Bidir     | 1     | `Z`         | QSPI data line 3 (IO3 / HOLD# in quad mode). |
| `uio_oe[3:0]`      |        | Output    | 4     | `4'b0000`   | Output-enable for QSPI bidir lines. Driven high when transmitting (command/address phases), low during read data phase. |
| `dbg_tx`           |          | Output    | 1     | `1`         | Debug UART TX (115200 8N1, optional). Reserved; tied high if unused. |
| `halt`             |          | Output    | 1     | `0`         | Asserted when the CPU has executed an `EBREAK` or entered an unrecoverable fault state. |
| `spare_in[3:0]`    |       | Input     | 4     | —           | Spare inputs. Reserved for future use (boot mode select, debug straps). Internally pulled to logic 0. |
 
> **QSPI PMOD pinout:** The QSPI PMOD is connected to the `uio` bidir port. Verify PMOD connector orientation against TinyTapeout carrier board schematic before tapeout. `uio[4:7]` are currently unallocated.
 
---
## 3. Requirements
 
### 3.1 Functional Requirements
 
#### 3.1.1 Reset and Initialization
 
| ID      | Requirement |
|---------|-------------|
| `FR-001` | The design shall support asynchronous assert and synchronous deassertion of `rst_n`. |
| `FR-002` | On deassertion of `rst_n`, the program counter (`PC`) shall be initialized to the boot address `0x0000_0000`. |
| `FR-003` | All 16 general-purpose registers shall have an architecturally undefined reset value. The register file need not be reset. |
| `FR-004` | The QSPI controller shall hold `qspi_cs_n` high and all `qspi_io` lines in high-impedance during reset assertion. |
| `FR-005` | The `halt` output shall be deasserted (`0`) on reset deassertion. |
 
#### 3.1.2 Clocking
 
| ID      | Requirement |
|---------|-------------|
| `FR-010` | The design shall operate from a single synchronous clock domain (`clk`). |
| `FR-011` | No combinational paths shall exist between `clk` and any registered output. |
| `FR-012` | The QSPI serial clock (`qspi_sck`) shall be derived from `clk` using a clock-enable scheme, not a divided clock signal, to remain in the same clock domain. |
 
#### 3.1.3 ISA and Instruction Set
 
| ID      | Requirement |
|---------|-------------|
| `FR-020` | The processor shall implement the full RV32E base integer ISA (32-bit instructions, 16 registers x0–x15). |
| `FR-021` | The processor shall correctly handle `EBREAK` by asserting `halt` and stalling indefinitely. |
| `FR-022` | Misaligned instruction fetch (PC not 4-byte aligned) shall result in a detectable fault condition. Behavior TBD (stall / halt). |
| `FR-023` | The processor shall implement load/store byte (`LB`, `LBU`, `SB`), halfword (`LH`, `LHU`, `SH`), and word (`LW`, `SW`) accesses. |
 
#### 3.1.4 Memory
 
| ID      | Requirement |
|---------|-------------|
| `FR-030` | Instruction fetches shall be served exclusively from the QSPI flash via the QSPI controller. No instruction cache is required for v0.1. |
| `FR-031` | Data memory accesses (load/store) shall target the on-chip SRAM only. No data cache is required. |
| `FR-032` | The DMEM address space shall be separate from the IMEM address space (modified Harvard architecture). |
| `FR-033` | DMEM size shall be determined by area budget (see §3.3). |
 
#### 3.1.5 General Integration
 
| ID      | Requirement |
|---------|-------------|
| `FR-040` | The design shall fit within the TinyTapeout tile boundary without modifications to the carrier board. |
| `FR-041` | The top-level module shall be named `tt_um_rv32e_cpu` and shall expose the standard TinyTapeout port list. |
| `FR-042` | The design shall be simulation-clean (no X-propagation from reset state on controlled signals) within 2 clock cycles of `rst_n` deassertion. |
 
---
 
### 3.2 Performance Requirements
 
| ID      | Parameter              | Target           | Notes |
|---------|------------------------|------------------|-------|
| `PR-001` | Clock frequency        | ≥ 25 MHz         | Limited by QSPI flash max SCK and critical path through ALU. |
| `PR-002` | CPI (cache hit)        | TBD              | Target ≤ 5 CPI average including QSPI fetch latency. |
| `PR-003` | QSPI clock frequency   | ≤ 50 MHz SCK     | Constrained by PMOD flash device (e.g., W25Q32). |
| `PR-004` | QSPI fetch latency     | TBD cycles       | Dependent on flash read command used (Fast Read vs. Quad Fast Read). |
| `PR-005` | DMEM access latency    | 1 cycle (SRAM)   | Single-cycle synchronous SRAM access assumed. |
 
---
 
### 3.3 Area Requirements
 
TinyTapeout provides approximately **1000 standard cell equivalents (SCEs)** per tile (exact figure depends on process and shuttle). The baseline allocation is:
 
| Block            | Estimated Area (SCE) | Notes |
|------------------|---------------------|-------|
| Pipeline datapath | TBD                 | ALU, forwarding mux, registers |
| Register file (16×32) | ~200           | Implemented as flop array |
| Control unit      | TBD                 | FSM + decode logic |
| QSPI controller   | ~100–150            | Shift register + state machine |
| On-chip SRAM      | TBD                 | Size to be determined by remaining budget |
| Misc (glue, IOs)  | ~50                 | |
| **Total**         | **≤ 1000**          | Hard limit — must fit one TinyTapeout tile |
 
> **Area constraint:** SRAM size will be set after synthesis estimates for the remaining blocks are available. Minimum viable SRAM is 256 bytes (64 words × 32-bit).
 
---
 
## 4. Design Details
 
### 4.1 Pipeline Architecture
 
The processor uses a **_(3 or 5-stage TBD)_** pipeline. The tentative 5-stage partition is:
 
| Stage | Name       | Description |
|-------|------------|-------------|
| IF    | Fetch      | Issue QSPI read; update PC. Stall on QSPI latency. |
| ID    | Decode     | Decode instruction; read register file; generate immediates. |
| EX    | Execute    | ALU operation; branch/jump target computation; address generation. |
| MEM   | Memory     | DMEM read/write; load data alignment. |
| WB    | Writeback  | Write result to register file. |
 
**Hazard handling:**
 
- **Data hazards:** Full forwarding from EX/MEM and MEM/WB stages to EX stage. Load-use hazard requires 1-cycle stall.
- **Control hazards:** Flush on taken branch (1–2 cycle penalty, TBD). Branch resolved in EX stage.
- **Structural hazards:** QSPI fetch stalls the entire pipeline via a stall signal from the IF stage.
> **Multicycle option:** If area permits, a multicycle (non-pipelined) implementation of the execute stage may be used for multiply (if M-extension is added). TBD.
 
---
 
### 4.2 Datapath
 
The datapath implements:
 
- **ALU:** Supports ADD, SUB, AND, OR, XOR, SLL, SRL, SRA, SLT, SLTU. Single-cycle combinational.
- **Immediate generator:** Sign-extends and reorders immediate bits for all RV32E immediate formats (I, S, B, U, J).
- **Branch comparator:** Evaluates BEQ, BNE, BLT, BLTU, BGE, BGEU. Implemented as a separate combinational block fed directly from register file outputs (before EX stage) to minimize taken-branch penalty.
- **PC logic:** Supports PC+4 (sequential), PC+imm (branch/JAL), rs1+imm (JALR).
- **Forwarding unit:** Detects RAW hazards and selects correct operand source for EX stage MUXes.
- **Hazard unit:** Generates stall and flush control signals.
---
 
### 4.3 Control Unit
 
The control unit is a combinational decode block (not a sequential FSM for in-order instructions) that generates the following control signals from the instruction word:
 
| Signal         | Width | Description |
|----------------|-------|-------------|
|||
|||
|||
|||
 
---
 
### 4.4 Memory Architecture
 
#### IMEM (QSPI Flash — External)
 


#### DMEM (On-Chip SRAM — Internal)
 


---
 
### 4.5 QSPI Interface
 
 
**Controller state machine:**
 
---
 
### 4.6 Boot Sequence
 

---
 
## 5. Registers
 
### 5.1 Register File
 
The RV32E register file contains **16 × 32-bit** general-purpose registers, `x0`–`x15`. Register `x0` is hardwired to zero.
 
| Register | ABI Name | Role (RISC-V calling convention) |
|----------|----------|---------------------------------|
| x0       | zero     |  |
| x1       |       |  |
| x2       |       |  |
| x3       |       |  |
| x4       |       |  |
| x5       |       |  |
| x6       |       |  |
| x7       |       |  |
| x8       |       |  |
| x9       |       |  |
| x10      |       |  |
| x11      |       |  |
| x12      |       |  |
| x13      |       |  |
| x14      |       |  |
| x15      |       |  |
 
**Implementation notes:**
 
- Implemented as a synchronous flop array (not a latch-based or SRAM macro). Two read ports (for rs1, rs2), one write port (WB stage).
- Register file is **not reset** on `rst_n`. x0 zero behavior is enforced by gating the write enable and tying the read data to zero in RTL, not by resetting flops.
- Write occurs on the rising edge of `clk` in the WB stage. Reads are combinational (asynchronous).
---

 
### 5.3 Internal Pipeline Registers
 
Each pipeline stage boundary has a set of registered fields. The table below lists the key fields carried in each inter-stage register. All pipeline registers are reset to a safe "NOP bubble" state on `rst_n` assertion or pipeline flush.
 
#### IF/ID Register
 
| Field       | Width | Reset Value | Description |
|-------------|-------|-------------|-------------|
| `instr`     | 32    |  |
|         |     |      |  |
|         |     |      |  |
 
#### ID/EX Register
 
| Field        | Width | Reset Value | Description |
|--------------|-------|-------------|-------------|

#### EX/MEM Register
 
| Field        | Width | Reset Value | Description |
|--------------|-------|-------------|-------------|

#### MEM/WB Register
 
| Field        | Width | Reset Value | Description |
|--------------|-------|-------------|-------------|
 
---
 
## 6. Verification Plan
 
### 6.1 UVM Testbench
 
The verification environment follows the [lowRISC DV Coding Style Guide](DVCodingStyle.md) and UVM methodology.
 
**Top-level structure (`rv32e_cpu/dv/`):**
 
```
verif/uvm/
  env/
    rv32e_env.sv
    rv32e_env_pkg.sv
    rv32e_env_cfg.sv
    rv32e_env_cov.sv
    rv32e_scoreboard.sv
    rv32e_virtual_sequencer.sv
    seq_lib/
      rv32e_base_vseq.sv
      rv32e_sanity_vseq.sv
      rv32e_isa_vseq.sv       // Full ISA directed + random
      rv32e_mem_stress_vseq.sv
  tb/
    tb.sv
  tests/
    rv32e_base_test.sv
    rv32e_test_pkg.sv
```
 
**Agents required:**
 
| Agent          | Interface       | Mode   | Notes |
|----------------|-----------------|--------|-------|
| `qspi_agent`   | QSPI PMOD       | Device | Flash model; responds to read commands with pre-loaded binary. |
| `cpu_dbg_agent`| Debug UART / halt | Monitor | Observes halt, dbg_tx. |
 
**Scoreboard:** The reference model is a simple instruction-set simulator (ISS) — either a C model via DPI or a SV behavioral model — that executes the same instruction stream and compares register file state and memory writes at each writeback event.
 
### 6.2 Formal Verification Targets
 
Formal verification (SymbiYosys) will be used for the following modules:
 
| Module          | Properties to verify |
|-----------------|---------------------|
| `alu`           | Arithmetic correctness for all opcodes; no X-propagation. |
| `imm_gen`       | Correct immediate extraction for all RV32E formats (I/S/B/U/J). |
| `forwarding_unit` | Correct forwarding source selected for all RAW hazard cases. |
| `hazard_unit`   | Stall and flush asserted/deasserted correctly for load-use and branch hazards. |
| `qspi_controller` | Protocol correctness: CS/SCK/IO timing relationships; no SCK glitches. |
| `rv32e_cpu` (top) | RISCV-Formal interface properties (`rvfi_*`) — TBD if time permits. |
 
---
 
## 7. Open Questions
 
| ID    | Question | Owner |
|-------|----------|-------|

