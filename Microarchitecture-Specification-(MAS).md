**Project:** RV32E Multicycle/Pipelined CPU  
**Target:** TinyTapeout  
**Verification:** UVM + Formal  
**Revision:** 0.1 (Draft)  
**Status:** Work In Progress

---

## Table of Contents

1. [Overview](#1-overview)
2. [ISA Summary](#2-isa-summary)
3. [Top-Level Block Diagram](#3-top-level-block-diagram)
4. [Clocks](#4-clocks)
5. [Resets](#5-resets)
6. [Memory Architecture](#4-memory-architecture)
7. [Pipeline Architecture](#5-pipeline-architecture)
8. [Datapath](#6-datapath)
9. [Control Unit](#7-control-unit)
10. [QSPI Interface](#8-qspi-interface)
11. [Boot Sequence](#9-boot-sequence)
12. [Verification Plan](#10-verification-plan)
13. [Area Budget](#11-area-budget)
14. [Open Questions](#12-open-questions)

---

## 1. Overview

This document describes the microarchitecture of a RISC-V RV32E processor targeting the [TinyTapeout](https://tinytapeout.com/) shuttle. The design is a multicycle/pipelined implementation using a modified Harvard memory architecture. Instruction memory (IMEM) is fetched via an external QSPI flash device through the [QSPI PMOD](https://store.tinytapeout.com/products/QSPI-Pmod-p716541602) connector. Data memory (DMEM) is a small on-chip SRAM. The chip is intended to be programmed and tested via the TinyTapeout carrier board's RP2040 over SPI.

## 2. ISA Summary

## 3. Top-Level Block Diagram

## 4. Clocks

## 5. Resets

## 6. Memory Architecture

## 7. Pipeline Architecture

## 8. Datapath

## 9. Control Unit

## 10. QSPI Interface

## 11. Boot Sequence

## 12. Boot Sequence

## 13. Area Budget

## 14. Open Questions 

