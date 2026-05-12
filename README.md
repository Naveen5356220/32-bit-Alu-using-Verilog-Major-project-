# 32-Bit ALU Using Verilog

A fully functional **32-bit Arithmetic Logic Unit (ALU)** implemented in Verilog HDL, designed as a major digital design project. The ALU performs a comprehensive set of arithmetic, logical, shift, and comparison operations on 32-bit operands using a modular, synthesizable design.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Module Architecture](#module-architecture)
- [Operation Table](#operation-table)
- [Inputs & Outputs](#inputs--outputs)
- [File Structure](#file-structure)
- [Simulation & Testing](#simulation--testing)
- [Tools Used](#tools-used)
- [How to Run](#how-to-run)
- [Author](#author)

---

## Overview

An ALU (Arithmetic Logic Unit) is the core computational engine of any processor. This project implements a 32-bit ALU in Verilog using a hierarchical, subsystem-based design approach. The ALU is broken into four primary functional units — **Arithmetic**, **Logic (Boolean)**, **Comparison**, and **Shift** — each independently verified before integration into the top-level module.

The design is combinational (no clock required) and produces a 32-bit result alongside status flags.

---

## Features

- ✅ 32-bit wide operands (A and B inputs)
- ✅ Arithmetic operations: Addition, Subtraction
- ✅ Logical operations: AND, OR, XOR, XNOR, NAND, NOR, NOT
- ✅ Shift operations: Logical Left Shift (SHL), Logical Right Shift (SHR), Arithmetic Right Shift (SRA)
- ✅ Comparison operations: Equal (CMPEQ), Less Than (CMPLT), Less Than or Equal (CMPLE)
- ✅ Status flags: Zero (Z), Overflow (V), Negative (N), Carry (C)
- ✅ 6-bit operation select (FN) control input
- ✅ Modular design with separate testbenches per subsystem
- ✅ Fully synthesizable Verilog (compatible with Xilinx Vivado, Quartus, ModelSim)

---

## Module Architecture

The ALU is organized as a top-level module that instantiates four subsystems, each handling a category of operations. A multiplexer selects the output of the appropriate subsystem based on the FN control bits.

```
Top-Level: alu_32bit
├── arith_unit    — Addition, Subtraction (ripple-carry adder)
├── bool_unit     — Bitwise Boolean operations (AND, OR, XOR, etc.)
├── cmp_unit      — Comparison operations (EQ, LT, LE)
└── shift_unit    — Shift operations (SHL, SHR, SRA)
```

---

## Operation Table

| FN[5:0] | Operation            | Output Y[31:0]              |
|---------|----------------------|-----------------------------|
| 00_011  | CMPEQ                | `Y = (A == B)` → Y[0]       |
| 00_101  | CMPLT                | `Y = (A < B)` → Y[0]        |
| 00_111  | CMPLE                | `Y = (A ≤ B)` → Y[0]        |
| 01_xx_0 | ADD                  | `Y = A + B`                 |
| 01_xx_1 | SUBTRACT             | `Y = A − B`                 |
| 10_abcd | Bitwise Boolean      | `Y[i] = F_abcd(A[i], B[i])` |
| 11_00_0 | SHL (Logical Left)   | `Y = A << B[4:0]`           |
| 11_00_1 | SHR (Logical Right)  | `Y = A >> B[4:0]`           |
| 11_11_1 | SRA (Arith. Right)   | `Y = A >>> B[4:0]`          |

> **Boolean encoding**: When FN[5:4] = `10`, bits FN[3:0] = `abcd` form a 4-entry truth table for each output bit, where `A[i]` and `B[i]` are the inputs. This allows any of the 16 possible bitwise operations to be selected.

---

## Inputs & Outputs

| Port      | Width   | Direction | Description                            |
|-----------|---------|-----------|----------------------------------------|
| `A`       | 32 bits | Input     | First operand                          |
| `B`       | 32 bits | Input     | Second operand                         |
| `FN`      | 6 bits  | Input     | Function/operation select              |
| `Y`       | 32 bits | Output    | Result of the selected operation       |
| `Z`       | 1 bit   | Output    | Zero flag (1 if Y == 0)                |
| `V`       | 1 bit   | Output    | Overflow flag (signed arithmetic)      |
| `N`       | 1 bit   | Output    | Negative flag (Y[31])                  |
| `C`       | 1 bit   | Output    | Carry out flag (unsigned arithmetic)   |

---

## File Structure

```
32-bit-Alu-using-Verilog-Major-project/
│
├── src/
│   ├── alu_32bit.v          # Top-level ALU module
│   ├── arith_unit.v         # Arithmetic subsystem (add/sub)
│   ├── bool_unit.v          # Boolean/logic subsystem
│   ├── cmp_unit.v           # Comparison subsystem
│   └── shift_unit.v         # Shift subsystem
│
├── tb/
│   ├── tb_alu_32bit.v       # Top-level testbench
│   ├── tb_arith_unit.v      # Arithmetic unit testbench
│   ├── tb_bool_unit.v       # Boolean unit testbench
│   ├── tb_cmp_unit.v        # Comparison unit testbench
│   └── tb_shift_unit.v      # Shift unit testbench
│
└── README.md
```

---

## Simulation & Testing

Each subsystem has its own dedicated testbench to verify correctness before top-level integration:

- **Arithmetic unit** — tested with corner cases: overflow, carry, zero result, max positive/negative values
- **Boolean unit** — all 16 possible FN[3:0] configurations verified across bit patterns
- **Comparison unit** — verified for equal, less-than, greater-than across signed operands
- **Shift unit** — tested with shift amounts 0–31 for all three shift modes

The top-level testbench exercises the full operation table and checks all flag outputs.

---

## Tools Used

| Tool         | Purpose                        |
|--------------|--------------------------------|
| Verilog HDL  | Hardware description language  |
| ModelSim     | RTL simulation & waveform view |
| Xilinx Vivado| Synthesis & FPGA implementation|
| GTKWave      | Waveform analysis (optional)   |

---

## How to Run

### ModelSim (CLI)

```bash
# Compile all source files
vlog src/arith_unit.v src/bool_unit.v src/cmp_unit.v src/shift_unit.v src/alu_32bit.v

# Compile the testbench
vlog tb/tb_alu_32bit.v

# Simulate
vsim -c tb_alu_32bit -do "run -all; quit"
```

### Xilinx Vivado

1. Create a new RTL project in Vivado.
2. Add all `.v` files under `src/` as design sources.
3. Add the desired testbench from `tb/` as a simulation source.
4. Run **Behavioral Simulation** to view waveforms.
5. Optionally run **Synthesis** and **Implementation** for FPGA deployment.

---

## Author

**Naveen** — Major Project, Digital Design / VLSI  
GitHub: [@Naveen5356220](https://github.com/Naveen5356220)

---

> *This project was developed as a major academic project in digital design, demonstrating hierarchical HDL design methodology, modular testbench-driven verification, and synthesizable Verilog for a 32-bit processor component.*
