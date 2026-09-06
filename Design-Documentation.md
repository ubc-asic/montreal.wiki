We co-designed the Montréal SoC architecture to address the SPI memory bottleneck.

## Overview

### Functional RISCV-V CORE

| Module          | Author           | Last updated            | Comments |
| --------------- | ---------------- | ----------------------- | -------- |
| Register File   | Warrick Lo       | 11 August 2026 (v0.3.1) |          |
| Functional Unit | Warrick Lo       | 11 August 2026 (v0.1.1) |          |
| ALU             | Dariell Sugiaman | 08 August 2026 (v0.1.2) |          |
| Shifter         | Warrick Lo       | 08 August 2026 (v0.1.1) |          |
| Load/Store Unit | Warrick Lo       |                         |          |
| Control Unit    | Colin Yeung      |                         |          |

### I/O BLOCK

| Module          | Author               | Last updated   | Comments                      |
| --------------- | -------------------- | -------------  | ----------------------------- |
| QSPI Controller | Chathil Rajamanthree | 24 August 2026 | RTL in progress. Updated FSM. |
| UART Controller | Pouya Hatami         | 04 Sep.   2026 |                               |
| IO Bus Interconnect | Chathil Rajamanthree |  |                               |
| Common Register bank | Chathil Rajamanthree |  |                               |

## Memory map

The following is the proposed address space (32 bits wide) for Montréal.

<table>
  <tr>
    <th>Start</th>
    <th>End</th>
    <th>Description</th>
    <th>Notes</th>
  </tr>
  <tr>
    <td><code>0x0000_0000</code></td>
    <td><code>0x00FF_FFFF</code></td>
    <td>QSPI flash</td>
    <td rowspan="2">Off-chip non-volatile memory</td>
  </tr>
  <tr>
    <td><code>0x0100_0000</code></td>
    <td><code>0x1FFF_FFFF</code></td>
    <td><strong>Reserved</strong></td>
  </tr>
  <tr>
    <td><code>0x2000_0000</code></td>
    <td><code>0x207F_FFFF</code></td>
    <td>QSPI PSRAM 0</td>
    <td rowspan="3">Off-chip volatile memory</td>
  </tr>
  <tr>
    <td><code>0x2080_0000</code></td>
    <td><code>0x20FF_FFFF</code></td>
    <td>QSPI PSRAM 1</td>
  </tr>
  <tr>
    <td><code>0x2100_0000</code></td>
    <td><code>0x3FFF_FFFF</code></td>
    <td><strong>Reserved</strong></td>
  </tr>
  <tr>
    <td><code>0x4000_0000</code></td>
    <td><code>0x4000_0FFF</code></td>
    <td>UART 0</td>
    <td rowspan="2">On-chip peripherals</td>
  </tr>
  <tr>
    <td><code>0x4000_1000</code></td>
    <td><code>0xFFFF_FFFF</code></td>
    <td><strong>Reserved</strong></td>
  </tr>
</table>

> [!CAUTION]
> Address map is **unstable** and is subject to change.

## Datapath

The datapath uses a sequential, 8-bit-at-a-time architecture. Each group of 8 bits is mentioned herein and in the source code as a 'slice'.

The instructions are fetched via QSPI/QPI [[1]](#footnote-1). Thus, a fetch will take 8 clock cycles to complete (in burst mode). By processing the operation simultaneously with the next fetch (decode, execute, and writeback stages), we can cut the cycles per instruction (CPI) in half. To further decrease combinational logic, we split the decode, execute, and writeback into 4 separate runs.

## Register file

**Specification:** [MAS-REGFILE v0.3](https://ubc-asic.github.io/montreal/uarch/regfile.html)

The register file (regfile) has two read ports and one write port. Read and write operations are performed on a single slice only. The slice is selected using 'slice_sel_i'.

**Verification:** formal

**See also:** [GH-10](https://github.com/ubc-asic/montreal/pull/10), [GH-13](https://github.com/ubc-asic/montreal/pull/13), [GH-14](https://github.com/ubc-asic/montreal/issues/14)

## Functional unit

> [!NOTE]
> The functional unit **WILL BE RENAMED** to the integer execution unit (IEU) in the next version.

> [!WARNING]
> Be advised: version 0.2 will undergo heavy refactoring of the code.

**Specification:** [MAS-FU v0.1](https://ubc-asic.github.io/montreal/uarch/fu.html)

The functional unit (FU) is the high-level wrapper for the arithmetic logic unit and shifter. Its purpose is to abstract most of the implementation-level details away from the rest of the RISC-V core.

The module employs a ready/valid handshake to communicate. The 'valid_i' signal should be asserted when valid control signals, namely 'fu_op', are presented to the module. When the FU is ready to receive data, 'ready_o' will be asserted by the module. An instruction only begins to process when both 'valid_i' and 'ready_o' are asserted. At this point, the cycle count 'cycle_i' **MUST** be set to 0 on the next clock edge, and subsequent clock edges will increment the cycle count by 1. After the module is finished processing the instruction, 'ready_o' will once again be asserted.

The read and write slice indices 'rslice' and 'wslice' are outputs that should be connected to the datapath.

**Verification:** testbench

**See also:** [GH-16](https://github.com/ubc-asic/montreal/pull/16), [GH-17](https://github.com/ubc-asic/montreal/pull/17)

> [!IMPORTANT]
> The cycle count 'cycle_i' must be implemented correctly. The count must start at 0 after the FU starts processing the instruction, and must increment by 1 on each subsequent clock.

## Arithmetic logic unit

**Specification:** [MAS-FU v0.1](https://ubc-asic.github.io/montreal/uarch/fu.html)

The arithmetic logic unit (ALU) handles the ADD, SUB, XOR, OR, AND, SLT, and SLTU operations (including their respective R-type and I-type instructions).

**See also:** [GH-16](https://github.com/ubc-asic/montreal/pull/16)

## Shifter

**Specification:** [MAS-FU v0.1](https://ubc-asic.github.io/montreal/uarch/fu.html)

The shifter handles the SLL, SRL, and SRA operations (including their respective R-type and I-type instructions).

For more details of the shifter algorithm, see merge request [GH-17](https://github.com/ubc-asic/montreal/pull/17) for pseudocode and an activity diagram.

**The following is handled by the functional unit:**
SLL takes 4 clock cycles to complete; SRL and SRA take 5 clock cycles. For the right shifts, the first cycle will fetch slice 0 from the datapath (regfile or immediate register), since the shift amount (shamt) is stored in the least significant slice (bits 4:0). After shamt is latched, the shift is performed starting at the most significant slice (slice 3).

**Verification:** testbench

**See also:** [GH-17](https://github.com/ubc-asic/montreal/pull/17)

## QSPI Controller

> [!CAUTION]
> RTL IN PROGRESS. FSM SUBJECT TO CHANGE.

### Overview

`qspi_controller` is a dedicated FSM that serialises instruction fetch and data memory accesses from the core datapath over a shared QSPI PMOD interface (one FLASH device for IMEM, two RAM devices for DMEM). It exposes a simple req/ack handshake to the controlling module and multiplexes both memory ports onto a single physical QSPI bus, since only one transaction can be in flight on the bus at a time.


<img width="4000" height="380" alt="image" src="https://github.com/user-attachments/assets/27f9ee8c-8647-4371-8bf8-e894aeb0907a" />

Instruction Fetch state of the control unit is expected to assert `IFETCH_REQ`.
Memory Decode state state asserts `DFETCH_REQ`/`DWRITE_REQ`.

| State   | Purpose                                             | Advances to `next_state` when |
|---------|------------------------------------------------------|--------------------------------|
| `INIT`  | Power-on / reset init sequence for the QSPI device.   | `init_done` |
| `IDLE`  | Waiting for a request.                                | `ifetch_req_in \|\| dmem_req_in` → `CMD` |
| `CMD`   | Shifts out the 8-bit command byte, nibble at a time (2 cycles). | `cmd_done` → `ADDR` |
| `ADDR`  | Shifts out the address (IMEM or DMEM, depending on `req_q.xact`), nibble at a time. | `addr_done` → `DUMMY` |
| `DUMMY` | Dummy/turnaround cycles required by the flash/RAM device before data phase. | `dummy_done` → `RX` (ifetch or load) or `TX` (store) |
| `RX`    | Shifts in read data (ifetch or load).                 | `rx_done` → `DONE` |
| `TX`    | Shifts out write data (store).                        | `tx_done` → `DONE` |
| `DONE`  | Transaction complete; one-cycle pulse state.          | unconditional → `IDLE` |

#### Transaction (`xact_t`) types

| Enum          | Trigger                          | Command byte (`config_pkg`) |
|----------------|-----------------------------------|-------------------------------|
| `XACT_IFETCH`  | `ifetch_req_in`                   | `IFETCH_CMD` = `8'hEB` (quad I/O fast read) |
| `XACT_DREAD`   | `dmem_req_in && !dmem_we_in`      | `DREAD_CMD` = `8'h0B` (fast read) |
| `XACT_DWRITE`  | `dmem_req_in && dmem_we_in`       | `DWRITE_CMD` = `8'h38` (quad write) |

On entry to `CMD`, the request is latched into `req_q` (transaction type,
address, write data, command byte), giving the rest of the FSM a stable
view of the transaction for its duration.


REQ.QSPI.DR.1: `IFETCH_REQ` and either `DFETCH_REQ` or `DWRITE_REQ` cannot be asserted in the same cycle — should be a control unit DR.

***

<a name="footnote-1">[1]</a>: QSPI uses one line for commands and addresses, and four lines for data; QPI uses four lines for commands, addresses, and data.