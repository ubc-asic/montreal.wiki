# RV32E Multicycle CPU — Microarchitecture Specification

**Project:** RV32E Multicycle CPU  
**Target:** TinyTapeout  
**Revision:** 0.4 (Draft)  
**Status:** Work In Progress

## Table of Contents

1. [Introduction](#1-introduction)
   - [Block Diagram](#11-block-diagram)
2. [Interfaces](#2-interfaces)
   - [Clock Signals](#21-clock-signals)
   - [Reset Signals](#22-reset-signals)
   - [TinyTapeout I/O Mapping](#23-tinytapeout-io-mapping)
3. [Requirements](#3-requirements)
   - [Functional Requirements](#31-functional-requirements)
   - [Performance Requirements](#32-performance-requirements)
   - [Area Requirements](#33-area-requirements)
4. [Design Details](#4-design-details)
   - [Multicycle Architecture](#41-multicycle-architecture)
   - [Datapath](#42-datapath)
   - [Control Unit](#43-control-unit)
   - [Memory Architecture](#44-memory-architecture)
   - [QSPI Interface](#45-qspi-interface)
   - [Boot Sequence](#46-boot-sequence)
   - [UART TX Peripheral](#47-uart-tx-peripheral)
   - [MMIO Address Decoder](#48-mmio-address-decoder)
5. [Registers](#5-registers)
   - [Register File](#51-register-file)
   - [Internal Pipeline Registers](#52-internal-pipeline-registers)
   - [MMIO Register Map](#53-mmio-register-map)
6. [Open Questions](#6-open-questions)

---

## 1. Introduction

This document describes the microarchitecture of a RISC-V RV32E processor targeting the [TinyTapeout](https://tinytapeout.com/) shuttle. The design implements the RISC-V base integer ISA in its embedded variant (RV32E), with 16 general-purpose registers and a 32-bit data path.

The processor is a multicycle implementation using a chunked 8-bit internal datapath — the ALU and register file operate on 8-bit slices per cycle, controlled by a hardware counter that sequences four chunks to complete each 32-bit operation. Instruction memory (IMEM) is fetched from an external QSPI flash device connected via the [QSPI PMOD](https://store.tinytapeout.com/products/QSPI-Pmod-p716541602). Data memory (DMEM) is partitioned within the same QSPI flash device at a separate, non-overlapping address region. A memory-mapped I/O (MMIO) region provides access to a UART TX peripheral and GPIO.

**ISA:** RV32E (RV32I base, 16 registers x0–x15)  
**Datapath width:** 8-bit internal chunks (4 cycles per 32-bit operand)  
**Memory:** Unified QSPI flash for IMEM and DMEM (address-partitioned); MMIO region for UART TX and GPIO

### 1.1 Block Diagram

> _(Attach rendered schematic here — see attached image for current working draft)_

---

## 2. Interfaces

TinyTapeout exposes a fixed port list reproduced below. All CPU signals are mapped onto this fixed set of pins. Signal names follow the pattern:

- **Ref Name** — logical name used inside the RTL
- **Instantiated Name** — name as wired at `tb.dut` (TinyTapeout wrapper)

The TinyTapeout top-level port declaration is:

```systemverilog
module tt_um_rv32e_cpu (
    input  wire [7:0] ui_in,    // Dedicated inputs
    output wire [7:0] uo_out,   // Dedicated outputs
    input  wire [7:0] uio_in,   // IOs: Input path
    output wire [7:0] uio_out,  // IOs: Output path
    output wire [7:0] uio_oe,   // IOs: Enable path (active high: 0=input, 1=output)
    input  wire       ena,      // Always 1 when the design is powered
    input  wire       clk,      // Clock
    input  wire       rst_n     // Active-low reset
);
```

### 2.1 Clock Signals

| Ref Signal Name | Instantiated Name | Direction | Type | Driving Edge | Description |
|-----------------|-------------------|-----------|------|--------------|-------------|
| `clk` | `clk` | Input | Wire | Rising | Single system clock. All registers and pipeline stages are clocked on the rising edge. |

### 2.2 Reset Signals

| Ref Signal Name | Instantiated Name | Direction | Type | Assert Level | Deassertion Edge | Description |
|-----------------|-------------------|-----------|------|--------------|------------------|-------------|
| `rst_n` | `rst_n` | Input | Wire | Active-Low | Rising (`clk`) | Asynchronous assert, synchronous deassertion. Resets all pipeline registers, PC, QSPI controller FSM, and UART TX to their safe initial states. |

### 2.3 TinyTapeout I/O Mapping

TinyTapeout provides **8 dedicated inputs** (`ui_in[7:0]`), **8 dedicated outputs** (`uo_out[7:0]`), and **8 bidirectional IOs** (`uio[7:0]`). The total available pad budget is **24 signal pins** (excluding `clk`, `rst_n`, `ena`).

#### Master Pin Allocation Table

This table is the single source of truth for pad assignment. Every pin appears exactly once.

| Pin | Direction | Status | Peripheral | Ref Signal | Description |
|-----|-----------|--------|------------|------------|-------------|
| `uio[0]` | Output | **USED** | QSPI | `qspi_sck` | QSPI serial clock. Clock-enable gated from `clk`. |
| `uio[1]` | Output | **USED** | QSPI | `qspi_cs_n` | QSPI chip-select, active-low. |
| `uio[2]` | Bidir | **USED** | QSPI | `qspi_io[0]` | QSPI IO0 (MOSI / Quad IO0). |
| `uio[3]` | Bidir | **USED** | QSPI | `qspi_io[1]` | QSPI IO1 (MISO / Quad IO1). |
| `uio[4]` | Bidir | **USED** | QSPI | `qspi_io[2]` | QSPI IO2 (Quad IO2 / WP#). |
| `uio[5]` | Bidir | **USED** | QSPI | `qspi_io[3]` | QSPI IO3 (Quad IO3 / HOLD#). |
| `uio[6]` | Output | **USED** | UART TX | `uart_tx` | UART TX, 8N1. Idle high. |
| `uio[7]` | Input | **AVAILABLE** | — | _(reserved)_ | Spare. Internally tied to 0. Boot strap / future RX. |
| `uo_out[0]` | Output | **USED** | CPU | `halt` | Asserted on `EBREAK` or unrecoverable fault. |
| `uo_out[1]` | Output | **USED** | GPIO | `gpio_out[0]` | MMIO-writable general-purpose output bit 0. |
| `uo_out[2]` | Output | **USED** | GPIO | `gpio_out[1]` | MMIO-writable general-purpose output bit 1. |
| `uo_out[3]` | Output | **USED** | GPIO | `gpio_out[2]` | MMIO-writable general-purpose output bit 2. |
| `uo_out[4]` | Output | **USED** | GPIO | `gpio_out[3]` | MMIO-writable general-purpose output bit 3. |
| `uo_out[5]` | Output | **USED** | GPIO | `gpio_out[4]` | MMIO-writable general-purpose output bit 4. |
| `uo_out[6]` | Output | **USED** | GPIO | `gpio_out[5]` | MMIO-writable general-purpose output bit 5. |
| `uo_out[7]` | Output | **USED** | GPIO | `gpio_out[6]` | MMIO-writable general-purpose output bit 6. |
| `ui_in[0]` | Input | **USED** | GPIO | `gpio_in[0]` | MMIO-readable general-purpose input bit 0. |
| `ui_in[1]` | Input | **USED** | GPIO | `gpio_in[1]` | MMIO-readable general-purpose input bit 1. |
| `ui_in[2]` | Input | **USED** | GPIO | `gpio_in[2]` | MMIO-readable general-purpose input bit 2. |
| `ui_in[3]` | Input | **USED** | GPIO | `gpio_in[3]` | MMIO-readable general-purpose input bit 3. |
| `ui_in[4]` | Input | **USED** | GPIO | `gpio_in[4]` | MMIO-readable general-purpose input bit 4. |
| `ui_in[5]` | Input | **USED** | GPIO | `gpio_in[5]` | MMIO-readable general-purpose input bit 5. |
| `ui_in[6]` | Input | **USED** | GPIO | `gpio_in[6]` | MMIO-readable general-purpose input bit 6. |
| `ui_in[7]` | Input | **USED** | GPIO | `gpio_in[7]` | MMIO-readable general-purpose input bit 7. |

**Pin budget summary:**

| Port | Total Pins | Used | Available |
|------|-----------|------|-----------|
| `uio[7:0]` | 8 | 7 | **1** (`uio[7]`) |
| `uo_out[7:0]` | 8 | 8 | **0** |
| `ui_in[7:0]` | 8 | 8 | **0** |
| **Total** | **24** | **23** | **1** |

> ⚠️ **`uio[7]` is the only remaining spare pin.** It is reserved for UART RX if added in a future revision. Do not assign it to any other function without updating this table.

> ⚠️ **`uio` pin assignment TBD (OQ-003).** The `uio[0..5]` QSPI mapping must be confirmed against the physical QSPI PMOD connector orientation on the TinyTapeout carrier board before tapeout. `uio_oe` drive logic must match the final assignment.

#### `uio[7:0]` — Bidirectional IO Detail

| Bit | Ref Signal | Dir | `uio_oe` | Reset | Description |
|-----|------------|-----|----------|-------|-------------|
| `uio[0]` | `qspi_sck` | Out | `1` (always) | `0` | QSPI clock. |
| `uio[1]` | `qspi_cs_n` | Out | `1` (always) | `1` | QSPI chip-select. |
| `uio[2]` | `qspi_io[0]` | Bidir | `1` during CMD/ADDR, `0` during DATA | `Z` | QSPI IO0. |
| `uio[3]` | `qspi_io[1]` | Bidir | `0` (input during SPI), `1` during Quad TX | `Z` | QSPI IO1. |
| `uio[4]` | `qspi_io[2]` | Bidir | `0` (input during SPI), `1` during Quad TX | `Z` | QSPI IO2. |
| `uio[5]` | `qspi_io[3]` | Bidir | `0` (input during SPI), `1` during Quad TX | `Z` | QSPI IO3. |
| `uio[6]` | `uart_tx` | Out | `1` (always) | `1` | UART TX serial output. Idle high (mark state). |
| `uio[7]` | _(reserved)_ | In | `0` (always) | — | Spare input. Internally tied to 0. |

#### `uo_out[7:0]` — Dedicated Output Detail

| Bit | Ref Signal | Peripheral | Reset | Description |
|-----|------------|------------|-------|-------------|
| `uo_out[0]` | `halt` | CPU | `0` | CPU halt flag. Asserted on `EBREAK` or fault. |
| `uo_out[1]` | `gpio_out[0]` | GPIO | `0` | General-purpose output. CPU writes via `SW` to `MMIO_GPIO_OUT`. |
| `uo_out[2]` | `gpio_out[1]` | GPIO | `0` | General-purpose output. |
| `uo_out[3]` | `gpio_out[2]` | GPIO | `0` | General-purpose output. |
| `uo_out[4]` | `gpio_out[3]` | GPIO | `0` | General-purpose output. |
| `uo_out[5]` | `gpio_out[4]` | GPIO | `0` | General-purpose output. |
| `uo_out[6]` | `gpio_out[5]` | GPIO | `0` | General-purpose output. |
| `uo_out[7]` | `gpio_out[6]` | GPIO | `0` | General-purpose output. |

#### `ui_in[7:0]` — Dedicated Input Detail

| Bit | Ref Signal | Peripheral | Description |
|-----|------------|------------|-------------|
| `ui_in[0]` | `gpio_in[0]` | GPIO | General-purpose input. CPU reads via `LW` from `MMIO_GPIO_IN`. |
| `ui_in[1]` | `gpio_in[1]` | GPIO | General-purpose input. |
| `ui_in[2]` | `gpio_in[2]` | GPIO | General-purpose input. |
| `ui_in[3]` | `gpio_in[3]` | GPIO | General-purpose input. |
| `ui_in[4]` | `gpio_in[4]` | GPIO | General-purpose input. |
| `ui_in[5]` | `gpio_in[5]` | GPIO | General-purpose input. |
| `ui_in[6]` | `gpio_in[6]` | GPIO | General-purpose input. |
| `ui_in[7]` | `gpio_in[7]` | GPIO | General-purpose input. |

---

## 3. Requirements

### 3.1 Functional Requirements

#### 3.1.1 Reset and Initialization

| ID | Requirement |
|----|-------------|
| `DR-001` | The design shall support asynchronous assert and synchronous deassertion of `rst_n`. |
| `DR-002` | On deassertion of `rst_n`, the program counter (`PC`) shall be initialized to `0x00_0000`. |
| `DR-003` | All 16 general-purpose registers shall have an architecturally undefined reset value. The register file need not be reset. |
| `DR-004` | The QSPI controller shall hold `qspi_cs_n` high and all `qspi_io` lines in high-impedance during reset assertion. |
| `DR-005` | The `halt` output shall be deasserted (`0`) on reset deassertion. |
| `DR-006` | The UART TX output (`uart_tx`) shall be held high (idle/mark state) during and immediately after reset deassertion. |
| `DR-007` | All GPIO outputs (`gpio_out[6:0]`) shall be deasserted (`0`) on reset deassertion. |

#### 3.1.2 Clocking

| ID | Requirement |
|----|-------------|
| `DR-010` | The design shall operate from a single synchronous clock domain (`clk`). |
| `DR-011` | No combinational paths shall exist between `clk` and any registered output. |
| `DR-012` | The QSPI serial clock (`qspi_sck`) shall be derived from `clk` using a clock-enable scheme, not a divided clock signal, to remain in the same clock domain. |
| `DR-013` | The UART TX baud-rate clock shall be derived from `clk` using a clock-enable counter, not a divided clock signal. |

#### 3.1.3 ISA and Instruction Set

| ID | Requirement |
|----|-------------|
| `DR-020` | The processor shall implement the full RV32E base integer ISA (32-bit instructions, 16 registers x0–x15). |
| `DR-021` | The processor shall correctly handle `EBREAK` by asserting `halt` and stalling indefinitely. |
| `DR-022` | Misaligned instruction fetch (PC not 4-byte aligned) shall result in a detectable fault condition. Behavior TBD (stall / halt). |
| `DR-023` | The processor shall implement load/store byte (`LB`, `LBU`, `SB`), halfword (`LH`, `LHU`, `SH`), and word (`LW`, `SW`) accesses. |

#### 3.1.4 Memory

| ID | Requirement |
|----|-------------|
| `DR-030` | Instruction fetches shall be served exclusively from the IMEM partition of the QSPI flash (see §4.4 for address map). |
| `DR-031` | Data memory accesses (load/store) shall target either the DMEM partition of the QSPI flash or the MMIO region, based on the effective address (see §4.4 for address map). |
| `DR-032` | IMEM, DMEM, and MMIO address regions shall be non-overlapping and statically determined at design time. |
| `DR-033` | No instruction cache or data cache is required for v0.1. All QSPI accesses are uncached. |

#### 3.1.5 QSPI Controller

| ID | Requirement |
|----|-------------|
| `DR-050` | The QSPI controller shall support standard SPI (single-bit MOSI/MISO) for the command and address phases. |
| `DR-051` | The QSPI controller shall support Quad SPI (4-bit IO) for the data read phase to reduce instruction fetch latency. |
| `DR-052` | The QSPI controller shall issue the standard `03h` (Read) command in SPI mode, or the `EBh` (Fast Read Quad I/O) command in Quad mode — selection TBD. |
| `DR-053` | The `qspi_sck` output shall have no glitches. The clock-enable gate shall only be opened and closed when `qspi_sck` is in its inactive (low) state. |
| `DR-054` | The `qspi_cs_n` signal shall be deasserted for a minimum of one full `clk` period between back-to-back transactions (CS# deselect time t_SHSL). |
| `DR-055` | The QSPI controller shall serialise its 24-bit address output from the PC register in MSB-first order. |
| `DR-056` | A completed QSPI fetch shall capture exactly 32 bits of instruction data into the Instruction Register before signalling the decode stage. |

#### 3.1.6 UART TX Peripheral

| ID | Requirement |
|----|-------------|
| `DR-070` | The UART TX peripheral shall implement 8N1 framing (1 start bit, 8 data bits, 1 stop bit, no parity). |
| `DR-071` | The UART baud rate shall be 115200 baud, derived from `clk` via a programmable baud-rate divider. The divider value shall be: `BAUD_DIV = floor(clk_freq_hz / 115200)`. At 25 MHz: `BAUD_DIV = 217`. |
| `DR-072` | A CPU store word (`SW`) to MMIO address `0xFF_0000` shall load the transmit data register with bits [7:0] of the store data and initiate a UART TX transaction if the transmitter is idle. If the transmitter is busy, the write shall be ignored (no FIFO in v0.1). |
| `DR-073` | A CPU load word (`LW`) from MMIO address `0xFF_0000` shall return the UART TX status in bit [0]: `0` = idle (ready to accept a new byte), `1` = busy (transmission in progress). Bits [31:1] shall return `0`. |
| `DR-074` | The UART TX output (`uart_tx`, `uio[6]`) shall remain high (idle/mark state) when no transmission is in progress and shall not glitch on reset deassertion. |

#### 3.1.7 GPIO

| ID | Requirement |
|----|-------------|
| `DR-080` | A CPU store word (`SW`) to MMIO address `0xFF_0004` shall write bits [6:0] of the store data to the GPIO output register, which is directly reflected on `uo_out[7:1]` (`gpio_out[6:0]`). |
| `DR-081` | A CPU load word (`LW`) from MMIO address `0xFF_0004` shall return the current value of `gpio_out[6:0]` in bits [6:0]. Bits [31:7] shall return `0`. |
| `DR-082` | A CPU load word (`LW`) from MMIO address `0xFF_0008` shall return the current sampled value of `gpio_in[7:0]` (`ui_in[7:0]`) in bits [7:0]. Bits [31:8] shall return `0`. GPIO inputs shall be registered (sampled on the rising edge of `clk`) before being presented to the CPU to prevent metastability. |
| `DR-083` | GPIO outputs shall not be writable from instruction fetch addresses (IMEM space). Stores to MMIO addresses must only occur in the data memory stage. |
| `DR-084` | All GPIO output bits shall reset to `0` on `rst_n` assertion. |

#### 3.1.8 General Integration

| ID | Requirement |
|----|-------------|
| `DR-040` | The design shall fit within the TinyTapeout tile boundary without modifications to the carrier board. |
| `DR-041` | The top-level module shall be named `tt_um_rv32e_cpu` and shall expose the standard TinyTapeout port list. |
| `DR-042` | The design shall be simulation-clean (no X-propagation from reset state on controlled signals) within 2 clock cycles of `rst_n` deassertion. |

### 3.2 Performance Requirements

| ID | Parameter | Target | Notes |
|----|-----------|--------|-------|
| `DR-060` | Clock frequency | ≥ 25 MHz | TinyTapeout target clock. Subject to synthesis results. |
| `DR-061` | Instruction throughput | TBD CPI | Dependent on QSPI fetch latency and multicycle ALU depth. |
| `DR-062` | QSPI fetch latency | TBD cycles | Dependent on flash device timing and SPI/Quad mode selection. |

### 3.3 Area Requirements

TinyTapeout provides approximately **1000 standard cell equivalents (SCEs)** per tile. The baseline allocation is:

| Block | Estimated Area (SCE) | Notes |
|-------|---------------------|-------|
| Register File | TBD | 16 × 32-bit, 2R/1W, flop-based. |
| ALU (8-bit slice) | TBD | Operates on 8-bit chunks; 4 cycles per 32-bit op. |
| Control Unit | TBD | Combinational decode + sequencer FSM. |
| QSPI Controller | TBD | SPI/Quad FSM + shift register. |
| PC + IR | TBD | 24-bit PC, 32-bit instruction register. |
| Inter-stage Registers | TBD | Inter-stage flops + muxes. |
| UART TX | ~40–50 | Baud counter + 10-bit shift register + state machine. |
| MMIO Address Decoder | ~10–15 | Combinational decode of address[23:0]. |
| GPIO Registers | ~10 | 7-bit output flop array + 8-bit input synchroniser. |
| **Total** | **TBD** | Must remain ≤ 1000 SCE. |

---

## 4. Design Details

### 4.1 Multicycle Architecture

The processor uses a multicycle execution model with an 8-bit internal datapath. A hardware `COUNTER` sequences the design through four 8-bit chunks per 32-bit operation, controlled by the Control Unit. The effective instruction-level stages are:

| Stage | Name | Description |
|-------|------|-------------|
| IF | Instruction Fetch | PC presented to QSPI controller; serial fetch of 32-bit instruction over SPI/Quad interface into Instruction Register. |
| ID | Instruction Decode | Control Unit decodes IR; register file reads rs1 and rs2 (as 8-bit chunks, gated by CHUNK_SEL). Immediate generation (SIGN EXT, ZERO EXT, IMM<<12). |
| EX | Execute | ALU operates on 8-bit slices of OP1 and OP2 for four iterations (COUNTER = 0..3). CARRY_IN chained between iterations. Result accumulated into 32-bit output register. |
| MEM | Memory Access | MMIO address decoder evaluates effective address. Routes to: QSPI controller (DMEM), UART TX register, GPIO registers, or DMEM, as appropriate. |
| WB | Write Back | Result muxed from ALU output or memory read data; written to register file (chunked). |

**Chunk counter:** A 2-bit `COUNTER` (values 0–3) selects which 8-bit slice of each 32-bit value is being processed. `CHUNK_SEL` is derived directly from `COUNTER` and is broadcast to the register file read ports, the immediate muxes, and the ALU output accumulator.

**Hazard handling:** TBD — stall conditions for QSPI fetch latency and load-use hazards to be documented once timing is finalised.

### 4.2 Datapath

The datapath comprises the following functional blocks:

**SPI Controller & PC**
- The SPI Controller drives `qspi_sck`, `qspi_cs_n`, and `qspi_io[3:0]`.
- The 24-bit PC register is loaded on instruction fetch completion (`WE` to PC asserted), and incremented by +4 each cycle after a successful fetch (`PCNext = PC + 4`).
- The PC feeds directly as the 24-bit QSPI address; MSB-first serialisation is performed inside the SPI controller.

**Instruction Register (IR)**
- 32-bit register capturing the fetched instruction word from the SPI controller.
- Feeds the Control Unit (full 32 bits) and the immediate extraction logic (`IMM12 = ir[31:20]`, `IMM20 = ir[31:12]`).

**Register File**
- 16 × 32-bit, two read ports (rs1, rs2), one write port (WB).
- Read and write addressing via `RADDR[0]`, `RADDR[1]`, `WADDR` (4-bit each for RV32E).
- Data transferred in 8-bit chunks, selected by `CHUNK_SEL` (2-bit, driven by `COUNTER`).
- `WEW` (write enable, chunked) is gated to prevent writes when the destination is `x0`.
- Reads are combinational (asynchronous); writes occur on the rising `clk` edge.

**Immediate Generation**
- `SIGN EXT` — Sign-extends `IMM12[11:0]` to 8-bit chunk output per `CHUNK_SEL`. Used for I-type and S-type instructions.
- `ZERO EXT` — Zero-extends `IMM12[11:0]` to 8-bit chunk output per `CHUNK_SEL`. Used for shift-amount fields.
- `IMM << 12` — Shifts `IMM20[19:0]` left by 12 to form the upper-immediate, outputs 8-bit chunk per `CHUNK_SEL`. Used for U-type (`LUI`, `AUIPC`) and J-type (`JAL`).

**OP1 / OP2 Muxes**
- `OP1` selects between the PC value (for `AUIPC`, `JAL`, branches) and `rs1` (all other instructions).
- `OP2` selects between `rs2`, `SxIMM` (sign-extended immediate), `ZxIMM` (zero-extended immediate), and `UIMM` (upper immediate), based on instruction type.

**ALU**
- 8-bit slice ALU operating on `OP1[chunk]` and `OP2[chunk]`.
- `CARRY_IN` is the `CARRY_OUT` from the previous chunk iteration (chained carry).
- `SHAMT` is derived from `{~shamt[31:5], shamt[4:0]}` — only the lower 5 bits are architecturally significant for RV32E shifts.
- `ALU_OP` is a 6-bit control field from the Control Unit selecting the operation.
- Outputs: 8-bit `OUT`, `CARRY_OUT`, and flags `N` (negative), `V` (overflow), `Z` (zero) accumulated across chunks.

**Output Mux**
- A final mux (`SEL`) selects between the ALU chunked output, DMEM read data, and MMIO read data, routing the correct value to the register file write port for the WB stage.

### 4.3 Control Unit

The control unit is a combinational decode block that observes the full 32-bit instruction word and the current `COUNTER` value to produce the following control signals:

| Signal | Width | Description |
|--------|-------|-------------|
| `alu_op` | 6 | ALU operation select. Encodes add, sub, AND, OR, XOR, SLT, SLTU, SLL, SRL, SRA. |
| `op1_sel` | 1 | OP1 mux select: `0` = rs1, `1` = PC. |
| `op2_sel` | 2 | OP2 mux select: `00` = rs2, `01` = SxIMM, `10` = ZxIMM, `11` = UIMM. |
| `out_sel` | 2 | Output mux select: `00` = ALU result, `01` = DMEM read data, `10` = MMIO read data. |
| `reg_we` | 1 | Register file write enable (gated with `x0` check and `CHUNK_SEL`). |
| `mem_we` | 1 | Data memory or MMIO write enable (store instructions). |
| `mem_re` | 1 | Data memory or MMIO read enable (load instructions). |
| `mem_size` | 2 | Memory access width: `00` = byte, `01` = halfword, `10` = word. |
| `mem_sign` | 1 | Memory sign extension: `1` = signed load (`LB`, `LH`), `0` = unsigned (`LBU`, `LHU`). |
| `branch` | 1 | Instruction is a branch; PC mux updated based on flag comparison. |
| `jump` | 1 | Instruction is `JAL` or `JALR`; PC loaded from ALU result. |
| `halt_req` | 1 | Instruction is `EBREAK`; assert `halt` output and stall permanently. |

### 4.4 Memory Architecture

The design uses a **modified Harvard architecture** in which IMEM and DMEM are logically separate but both physically reside in the external QSPI flash, partitioned by address. A third region, MMIO, maps to on-chip peripheral registers and is decoded combinationally from the effective address.

#### System Address Map

| Region | Base Address | End Address | Size | Routed To |
|--------|-------------|-------------|------|-----------|
| IMEM | `0x00_0000` | `0x7F_FFFF` | 8 MiB | QSPI flash (instruction fetches only) |
| DMEM | `0x80_0000` | `0xFE_FFFF` | ~7 MiB | QSPI flash (data load/store only) |
| MMIO | `0xFF_0000` | `0xFF_00FF` | 256 B | On-chip peripheral registers |

> ⚠️ **Address map is provisional (OQ-005).** Partition boundaries must be confirmed once IMEM binary size and DMEM size requirements are known. The MMIO base of `0xFF_0000` is fixed; IMEM/DMEM boundaries are TBD.

> ⚠️ **DMEM write strategy TBD (OQ-001).** Standard SPI NOR flash does not support byte-granular writes without an erase cycle. DMEM may be read-only in v0.1.

#### IMEM (QSPI Flash — External, Read-Only)

- 32-bit instruction words fetched via the QSPI controller.
- No cache in v0.1. Every fetch issues a new QSPI transaction.
- Fetch address = current PC value (24-bit, word-aligned, IMEM range only).

#### DMEM (QSPI Flash — External, TBD Write Support)

- Load/store operations in the DMEM address range route to the QSPI controller.
- Access width: byte, halfword, or word per `mem_size` control signal.

#### MMIO (On-Chip — Read/Write)

- Load/store operations in the MMIO address range route to on-chip peripheral registers.
- No QSPI transaction is issued for MMIO accesses.
- See §5.3 for the MMIO register map.

### 4.5 QSPI Interface

The QSPI controller is a dedicated FSM responsible for serialising instruction fetch and data memory accesses over the QSPI PMOD interface. It presents a simple request/acknowledge interface to the CPU datapath.

#### Controller State Machine

| State | Description |
|-------|-------------|
| `IDLE` | `qspi_cs_n` = 1; `qspi_sck` gated off. Awaiting fetch or data memory request from CPU. |
| `CS_ASSERT` | Assert `qspi_cs_n` = 0; SCK still inactive for ≥ 1 cycle (CS setup time). |
| `CMD` | Serialise 8-bit command (`03h`) MSB-first on `qspi_io[0]`; 8 SCK cycles. `uio_oe[2]` = 1. |
| `ADDR` | Serialise 24-bit address MSB-first; 24 SCK cycles. `uio_oe[2]` = 1. |
| `DATA` | Capture 32 bits on `qspi_io[1]` (SPI) or `qspi_io[3:0]` (Quad); SCK running. `uio_oe[2]` = 0. |
| `CS_DEASSERT` | `qspi_cs_n` = 1; SCK gated off. CS hold time satisfied. |
| `DONE` | Pulse `fetch_done` or `mem_done` to CPU; return to `IDLE`. |

#### CPU–Controller Interface (Internal Signals)

| Signal | Direction | Width | Description |
|--------|-----------|-------|-------------|
| `fetch_req` | CPU → Controller | 1 | Asserted for one cycle to request a new instruction fetch. |
| `fetch_addr` | CPU → Controller | 24 | Address to fetch from (PC value). |
| `fetch_done` | Controller → CPU | 1 | Pulsed when 32-bit instruction is available in `fetch_data`. |
| `fetch_data` | Controller → CPU | 32 | Fetched instruction word. |
| `mem_req` | CPU → Controller | 1 | Data memory access request (DMEM range). |
| `mem_addr` | CPU → Controller | 24 | DMEM physical address. |
| `mem_done` | Controller → CPU | 1 | Pulsed when data memory access is complete. |
| `mem_rdata` | Controller → CPU | 32 | Read data from DMEM. |

### 4.6 Boot Sequence

On deassertion of `rst_n`:

1. PC initialised to `0x00_0000`.
2. QSPI controller exits reset: `qspi_cs_n` = 1, SCK = 0, `qspi_io` = Hi-Z.
3. UART TX exits reset: `uart_tx` = 1 (idle/mark). Baud counter cleared.
4. GPIO outputs exit reset: `gpio_out[6:0]` = `7'h00`.
5. CPU issues `fetch_req` with `fetch_addr = 0x00_0000`.
6. QSPI controller sequences: CS_ASSERT → CMD → ADDR → DATA → CS_DEASSERT → DONE.
7. First instruction loaded into IR; execution begins at `0x00_0000`.

> **Flash pre-loading:** The QSPI flash must be pre-programmed with the RV32E binary before power-on. The binary image begins at flash address `0x00_0000`.

### 4.7 UART TX Peripheral

The UART TX peripheral is a memory-mapped peripheral located at MMIO base address `0xFF_0000`. It implements 8N1 framing at 115200 baud derived from `clk` via a baud-rate counter.

#### Architecture

Three internal components:

**Baud-rate counter:** A free-running down-counter, width `ceil(log2(BAUD_DIV))` = 8 bits at 25 MHz. Reloads from `BAUD_DIV` on each expiry. Generates a one-cycle `baud_tick` pulse at the target baud rate. The counter runs continuously while a transmission is in progress; it is held in reset when idle to save power (optional).

**TX shift register:** 10-bit register holding the complete frame `{stop, data[7:0], start}` = `{1'b1, tx_data[7:0], 1'b0}`. Shifts right by 1 on each `baud_tick`. `uart_tx` is driven from bit [0].

**TX state machine:**

| State | Description |
|-------|-------------|
| `TX_IDLE` | `uart_tx` = 1. `tx_busy` = 0. Awaiting a CPU write to `UART_DATA`. |
| `TX_ACTIVE` | Frame loaded into shift register. Shifts right on each `baud_tick` for 10 ticks (start + 8 data + stop). `tx_busy` = 1. |
| `TX_DONE` | Returns to `TX_IDLE` after stop bit has been held for one full baud period. |

#### Timing

At `clk` = 25 MHz and 115200 baud:

| Parameter | Value |
|-----------|-------|
| `BAUD_DIV` | 217 |
| Bits per frame | 10 (8N1) |
| Frame duration | 10 × 217 = 2170 clock cycles |
| Throughput | ~11,520 bytes/sec |

#### CPU Software Interface

To transmit a byte:

```c
// Poll until idle
while (*(volatile uint32_t *)0xFF0000 & 0x1);
// Write byte to transmit
*(volatile uint32_t *)0xFF0000 = byte_to_send;
```

### 4.8 MMIO Address Decoder

The MMIO address decoder is a purely combinational block that evaluates the 24-bit effective address from the ALU during the MEM stage and asserts one of three mutually exclusive select signals:

| Select Signal | Condition | Routes to |
|---------------|-----------|-----------|
| `imem_sel` | `addr[23]` = 0 | QSPI (instruction fetch, IF stage only) |
| `dmem_sel` | `addr[23]` = 1 AND `addr[23:8]` ≠ `16'hFF00` | QSPI (data access) |
| `mmio_sel` | `addr[23:8]` = `16'hFF00` | On-chip MMIO registers |

Within the MMIO region, a secondary decode on `addr[7:0]` selects the target register:

| `addr[7:0]` | Register | Access |
|-------------|----------|--------|
| `8'h00` | `UART_DATA` / `UART_STATUS` | R/W |
| `8'h04` | `GPIO_OUT` | R/W |
| `8'h08` | `GPIO_IN` | R only |
| Others | — | Returns 0; writes ignored |

The three select signals are guaranteed mutually exclusive by construction — no address can satisfy more than one condition. This property is verified formally (see VAS §2.4, VR-032).

---

## 5. Registers

### 5.1 Register File

The RV32E register file contains **16 × 32-bit** general-purpose registers, `x0`–`x15`. Register `x0` is hardwired to zero.

| Register | ABI Name | Role (RISC-V calling convention) |
|----------|----------|----------------------------------|
| x0 | zero | Hardwired zero. Writes ignored, reads return 0. |
| x1 | ra | Return address. |
| x2 | sp | Stack pointer. |
| x3 | gp | Global pointer. |
| x4 | tp | Thread pointer. |
| x5 | t0 | Temporary / alternate link register. |
| x6 | t1 | Temporary. |
| x7 | t2 | Temporary. |
| x8 | s0 / fp | Saved register / frame pointer. |
| x9 | s1 | Saved register. |
| x10 | a0 | Function argument / return value 0. |
| x11 | a1 | Function argument / return value 1. |
| x12 | a2 | Function argument. |
| x13 | a3 | Function argument. |
| x14 | a4 | Function argument. |
| x15 | a5 | Function argument. |

**Implementation notes:**

- Implemented as a synchronous flop array. Two read ports (rs1, rs2), one write port (WB stage).
- Register file is **not reset** on `rst_n`. x0 zero behaviour is enforced by gating `WEW` and returning `8'h00` for all chunk reads when `RADDR == 4'h0`.
- Data transferred in 8-bit chunks via `CHUNK_SEL`; full 32-bit value assembled over 4 cycles.
- Write occurs on the rising edge of `clk` in the WB stage. Reads are combinational.

### 5.2 Internal Pipeline Registers

Each inter-stage register is reset to a safe NOP-bubble state on `rst_n` assertion or pipeline flush.

#### IF/ID Register

| Field | Width | Reset Value | Description |
|-------|-------|-------------|-------------|
| `instr` | 32 | `32'h0000_0013` (NOP) | Fetched instruction word from QSPI. |
| `pc` | 24 | `24'h00_0000` | PC value of the fetched instruction. |
| `valid` | 1 | `0` | Valid instruction flag; cleared during stall/flush. |

#### ID/EX Register

| Field | Width | Reset Value | Description |
|-------|-------|-------------|-------------|
| `rs1_data` | 32 | `0` | Register file read data for rs1. |
| `rs2_data` | 32 | `0` | Register file read data for rs2. |
| `imm` | 32 | `0` | Sign/zero/upper-extended immediate. |
| `alu_op` | 6 | `0` | ALU operation code. |
| `op1_sel` | 1 | `0` | OP1 mux select. |
| `op2_sel` | 2 | `0` | OP2 mux select. |
| `rd_addr` | 4 | `0` | Destination register address. |
| `reg_we` | 1 | `0` | Register file write enable. |
| `mem_we` | 1 | `0` | Memory / MMIO write enable. |
| `mem_re` | 1 | `0` | Memory / MMIO read enable. |
| `mem_size` | 2 | `0` | Memory access size. |
| `pc` | 24 | `0` | PC of this instruction. |
| `valid` | 1 | `0` | Valid instruction flag. |

#### EX/MEM Register

| Field | Width | Reset Value | Description |
|-------|-------|-------------|-------------|
| `alu_result` | 32 | `0` | Accumulated ALU output. |
| `flags` | 3 | `0` | `{N, V, Z}` flags from ALU. |
| `rs2_data` | 32 | `0` | rs2 value for store data. |
| `rd_addr` | 4 | `0` | Destination register address. |
| `reg_we` | 1 | `0` | Register file write enable. |
| `mem_we` | 1 | `0` | Memory / MMIO write enable. |
| `mem_re` | 1 | `0` | Memory / MMIO read enable. |
| `mem_size` | 2 | `0` | Memory access size. |
| `valid` | 1 | `0` | Valid instruction flag. |

#### MEM/WB Register

| Field | Width | Reset Value | Description |
|-------|-------|-------------|-------------|
| `result` | 32 | `0` | Write-back data: ALU result, DMEM read data, or MMIO read data. |
| `rd_addr` | 4 | `0` | Destination register address. |
| `reg_we` | 1 | `0` | Register file write enable. |
| `valid` | 1 | `0` | Valid instruction flag. |

### 5.3 MMIO Register Map

All MMIO registers are 32-bit word-aligned. All accesses must use `LW` / `SW`. Sub-word accesses (`LB`, `LH`, `SB`, `SH`) to the MMIO region return/write undefined values.

| Address | Name | Access | Reset | Bits | Description |
|---------|------|--------|-------|------|-------------|
| `0xFF_0000` | `UART_DATA` | W | — | [7:0] | Write: load TX data register with byte [7:0] and begin transmission if idle. Write is ignored if `tx_busy` = 1. |
| `0xFF_0000` | `UART_STATUS` | R | `0` | [0] | Read: `tx_busy`. `0` = idle, `1` = transmitting. Bits [31:1] = `0`. |
| `0xFF_0004` | `GPIO_OUT` | R/W | `0` | [6:0] | Read/write GPIO output register. Reflected directly on `uo_out[7:1]`. Bits [31:7] = `0`. |
| `0xFF_0008` | `GPIO_IN` | R | — | [7:0] | Read sampled value of `ui_in[7:0]`. Registered input to prevent metastability. Bits [31:8] = `0`. Writes ignored. |

---

## 6. Open Questions

| ID | Question | Owner |
|----|----------|-------|
| OQ-001 | DMEM implementation: QSPI-mapped (read-only in v0.1?) vs. on-chip SRAM? If SRAM, what size fits within area budget? | TBD |
| OQ-002 | QSPI mode: SPI (`03h` Read) or Quad SPI (`EBh` Fast Read Quad I/O)? Quad reduces fetch latency but adds dummy cycle complexity. | TBD |
| OQ-003 | Final `uio[0..5]` QSPI pin-to-signal mapping — confirm against QSPI PMOD connector orientation on TinyTapeout carrier board. | TBD |
| OQ-004 | Pipeline depth: is the current multicycle-only design sufficient, or will instruction-level pipelining be added? | TBD |
| OQ-005 | Exact IMEM and DMEM partition base addresses and sizes in QSPI flash address space. | TBD |
| OQ-006 | Sub-chunk memory access strategy: for `LB`/`LH`, does the counter run all 4 chunks with end-of-transfer masking, or short-circuit after 1/2 chunks? | TBD |
| OQ-007 | RISCV-Formal (`rvfi_*`) interface: add in v0.1 or defer? | TBD |
| OQ-008 | UART TX FIFO: v0.1 discards writes when busy. Should a 1-byte or shallow FIFO be added given the area is available? | TBD |
| OQ-009 | `BAUD_DIV` compile-time constant or MMIO-programmable? Programmable divider adds ~5 SCE but allows baud rate changes without recompile. | TBD |
