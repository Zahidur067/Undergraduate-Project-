# Implementation & Physical Design of a 32-bit CRC Processor

## 📌 Overview
This repository contains the undergraduate thesis **“Implementation & Physical Design of a 32-bit CRC Processor”**, which focuses on the RTL design, verification, and full physical implementation of a high-speed CRC32 processor using standard VLSI design flow.

The project addresses the growing need for **high-speed data transmission** by implementing an optimized CRC generation architecture and validating it through synthesis, placement & routing, static timing analysis, and physical verification.

---

## 🧑‍🎓 Authors
  

- **Rahat Redwan**  
  Dept. of Electrical and Electronic Engineering  
  Ahsanullah University of Science & Technology  
  📧 180205063@aust.edu  

- **Zahidur Rahman**  
  Dept. of Electrical and Electronic Engineering  
  Ahsanullah University of Science & Technology  
  📧 180205067@aust.edu  

  
---

## 🧠 Abstract
Cyclic Redundancy Check (CRC) is a widely used error detection technique in high-speed data communication systems. As data rates increase, CRC generation must also operate at higher speeds to avoid becoming a performance bottleneck.

This work presents the **design and physical implementation of a 32-bit CRC (CRC32) processor**, starting from a serial CRC architecture and deriving a parallel design using a recursive formulation. The design is described in **Verilog HDL**, functionally verified through testbenches, and physically implemented using **Cadence digital implementation tools**. Static timing analysis and physical verification confirm the correctness and robustness of the final layout.

---

## 🔑 Key Features
- CRC32 implementation using standard polynomial **0x04C11DB7**
- Parallel CRC generation derived from serial architecture
- Fully synthesizable Verilog HDL design
- FSM-based control architecture
- Complete physical design flow
- Verified through RTL simulation and post-layout analysis

---

## 🛠 Tools & Technologies
- **Verilog HDL**
- **Cadence Genus** – Logic Synthesis
- **Cadence Encounter / Innovus** – Placement & Routing
- **Static Timing Analysis (STA)**
- **Physical Verification (DRC, LVS, Antenna Checks)**
- **SPICE-based Post-layout Simulation (ADE L)**

---

## 🧩 Design Components
Major on-chip structures include:
- 2 × 32-bit registers
- 1 × 8-bit register
- 32 × 2:1 multiplexers
- 8-bit XOR array
- 32-bit XOR array
- FSM-based control logic
- Global clock and routing network

---

## ⏱ Timing & Physical Results
- **Final Placement Density:** 92.93%
- **Total Placed Cells:** 318
- **DRC Violations:** 0
- **Geometry Violations:** 0
- **PG Short / Antenna / Connectivity Issues:** None
- **STA:** Passed (Pre-CTS & Post-Route)

---

## 🧪 Verification & Testing
- Module-level testbenches for:
  - Flip-flops
  - Shift registers
  - CRC32 core
- RTL verification against a golden C reference model
- Post-layout transient simulations using extracted parasitics
- Functional validation of shift-register and CRC output behavior

---

## 📁 Repository Structure
