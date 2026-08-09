### Functional RISCV-V CORE

| Module | Author | Last updated |
| :---   | :--- | :--- |
| Register File| Warrick Lo| |
| ALU | Dariell Sugiaman| |
| Shifter | Warrick Lo| |
| Control Unit| Rishi Singh| |

### I/O BLOCK
| Module | Author | Last updated |
| :---   | :--- | :--- |
| QSPI Controller| Chathil Rajamanthree| 8 Aug 26|
| UART Controller| Pouya Hatami| |


# QSPI Controller

<img width="4000" height="400" alt="image" src="https://github.com/user-attachments/assets/712c3035-7e04-4e8f-96bf-5fa5c877e87d" />

Instruction Fetch state of the control unit is expected to assert `IFETCH_REQ`.
Memory Decode state state asserts `DFETCH_REQ`/`DWRITE_REQ`.

REQ.QSPI.DR.1: `IFETCH_REQ` and either `DFETCH_REQ` or `DWRITE_REQ` cannot be asserted in the same cycle. -> should be a control unit DR.





