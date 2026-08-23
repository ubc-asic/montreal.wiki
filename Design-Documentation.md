## Overview

### Functional RISCV-V CORE

| Module        | Author           | Last updated           | Comments                              |
| :------------ | :--------------- | :--------------------- | :------------------------------------ |
| Register File | Warrick Lo       | 18 June 2026 (v0.1.1)  | Separating R/W slice indices in v0.2. |
| ALU           | Dariell Sugiaman | 22 June 2026 (v0.1a)   | SLT/SLTU left unimplemented.          |
| Shifter       | Warrick Lo       | 8 August 2026 (v0.1.0) |                                       |
| Control Unit  | Rishi Singh      |                        |                                       |

### I/O BLOCK

| Module          | Author               | Last updated  | Comments        |
| :-------------- | :------------------- | :------------ | :-------------- |
| QSPI Controller | Chathil Rajamanthree | 8 August 2026 | Working on FSM  |
| UART Controller | Pouya Hatami         |               |                 |

## Datapath

The datapath uses a sequential, 8-bit-at-a-time architecture. Each group of 8 bits is mentioned herein and in the source code as a 'slice'.

The instructions are fetched via QSPI/QPI [[1]](#footnote-1). Thus, a fetch will take 8 clock cycles to complete (in burst mode). By processing the operation simultaneously with the next fetch (decode, execute, and writeback stages), we can cut the cycles per instruction (CPI) in half. To further decrease combinational logic, we split the decode, execute, and writeback into 4 separate runs.

## Register file

**Specification:** [MAS-REGFILE v0.3](https://ubc-asic.github.io/montreal/uarch/regfile.html)

The register file (regfile) has two read ports and one write port. Read and write operations are performed on a single slice only. The slice is selected using 'slice_sel_i'.

**Verification:** formal

**See also:** [GH-10](https://github.com/ubc-asic/montreal/pull/10), [GH-13](https://github.com/ubc-asic/montreal/pull/13), [GH-14](https://github.com/ubc-asic/montreal/issues/14)

> [!NOTE]
> Read and write slices will be separated in the next version. This is done to ensure compatibility with the functional unit for shifts (SLL, SRL, SRA), set less than (SLT, SLTU), and possibly the "Zicond" extension for integer conditional operations in the future (CZERO.EQZ, CZERO.NEZ).

> [!CAUTION]
> Version 0.3 does **NOT** have backwards compatibility with versions 0.1 and 0.2.

## Functional unit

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

<img width="4000" height="400" alt="image" src="https://github.com/user-attachments/assets/712c3035-7e04-4e8f-96bf-5fa5c877e87d" />

Instruction Fetch state of the control unit is expected to assert `IFETCH_REQ`.
Memory Decode state state asserts `DFETCH_REQ`/`DWRITE_REQ`.

REQ.QSPI.DR.1: `IFETCH_REQ` and either `DFETCH_REQ` or `DWRITE_REQ` cannot be asserted in the same cycle — should be a control unit DR.

***

<a name="footnote-1">[1]</a>: QSPI uses one line for commands and addresses, and four lines for data; QPI uses four lines for commands, addresses, and data.