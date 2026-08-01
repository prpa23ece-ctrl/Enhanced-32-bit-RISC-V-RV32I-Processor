# Enhanced 32-bit RISC-V Processor (RV32I)

An industry-grade RTL design and verification project implementing an enhanced 32-bit RISC-V processor from scratch in Verilog HDL.

## Project Overview
This project focuses on the clean-slate design, verification, and synthesis of a parameterized 32-bit RISC-V (RV32I) CPU. Beginning with a single-cycle implementation, the architecture will systematically evolve into a high-performance 5-stage pipelined processor featuring advanced hazard handling (forwarding/stalling), branch prediction, memory-mapped I/O, UART/timer peripherals, and rigorous verification methodologies (self-checking testbenches and SystemVerilog assertions).

---

## Features
- **ISA Compliance**: RV32I Base Integer Instruction Set.
- **Architectural Stages**: 
  - Single-cycle implementation (Phase 1).
  - 5-stage pipeline (IF, ID, EX, MEM, WB) (Phase 2).
- **Hazard Management**: Forwarding unit, hazard detection, and stall/flush logic (Phase 3).
- **Advanced Core Peripherals**: Branch Predictor, Performance Counters, and Debug Mode (Phase 4).
- **System Peripherals**: Memory-mapped I/O (MMIO), standard UART, and Timer (Phase 4).
- **Robust Verification**: Self-checking testbench, SystemVerilog assertions (SVA), and functional coverage metrics (Phase 5).
- **Physical Implementation**: AMD Xilinx Vivado Synthesis, timing constraints tuning, and resource optimization reports (Phase 6).

---

## Development Philosophy
To build a high-quality, production-grade processor, the project adheres to the following principles:
- **Clean-Slate Design**: Built entirely from scratch. No code is copied or derived from existing open-source CPU architectures.
- **ASIC/RTL Industry Coding Standards**: Written using modular, parameterized, and well-documented Verilog HDL.
- **Unit Verification**: Every module (e.g., Program Counter, ALU, Register File, Control Unit) is verified independently before system integration.
- **Traceable Development**: Git-based version control with clear, semantic commits detailing structural changes.

---

## Folder Structure
```
Enhanced_RISCV_CPU/
├── rtl/                   # Register-Transfer Level (RTL) Source Files
│   ├── core/              # CPU core components (ALU, Register File, PC, Pipeline Registers)
│   ├── memory/            # Data & Instruction Memory, Cache, and MMIO interfaces
│   ├── control/           # Control Unit, Decoder, Hazard Unit, and Forwarding logic
│   └── peripherals/       # Peripheral controllers (UART, Timer, GPIO)
├── tb/                    # Testbenches and Verification files (Verilog/SystemVerilog)
├── sim/                   # Simulation scripts, project files, and waveform logs
├── programs/              # Software/firmware source files (Assembly, C, Hex dumps)
├── docs/                  # Architecture specs, memory maps, and technical documentations
├── scripts/               # Automation scripts (compilation, simulation, and synthesis)
├── synthesis/             # Vivado project files, constraints (.xdc), and synthesis reports
├── waveforms/             # Waveform files (.vcd, .wdb)
├── images/                # Block diagrams and visual documentation assets
├── README.md              # Project overview and roadmap documentation
├── LICENSE                # License agreement (MIT License)
└── .gitignore             # Git ignore settings
```

---

## Coding Standards & Naming Conventions

### Language & Tools
- **RTL Design**: Parameterized Verilog HDL (SystemVerilog for verification).
- **Simulator & Synthesis Tool**: AMD Vivado Design Suite (Vivado Simulator).
- **Version Control**: Git & GitHub.

### Coding Rules
- Modules must be parameterized (e.g., `DATA_WIDTH`, `ADDR_WIDTH`, `MEM_DEPTH`) to allow configuration flexibility.
- Use explicit port connections (`.port_name(signal_name)`) for all module instantiations.
- Synchronous elements should be driven by non-blocking assignments (`<=`), and combinational logic by blocking assignments (`=`).

### Naming Conventions
- **Module Names**: Snake case matching the filename (e.g., `program_counter.v`, `register_file.v`, `alu.v`).
- **Signal Names**: Lowercase snake case:
  - Global signals: `clk`, `rst`
  - Internal nets/ports: `pc`, `pc_next`, `alu_result`, `rs1_data`, `rs2_data`
- **Parameters**: Upper case snake case (e.g., `DATA_WIDTH`, `ADDR_WIDTH`, `MEM_DEPTH`).

---

## Development Roadmap

```mermaid
graph TD
    P1[Phase 1: Single-Cycle CPU] --> P2[Phase 2: Pipeline Implementation]
    P2 --> P3[Phase 3: Hazard Handling]
    P3 --> P4[Phase 4: Advanced Features]
    P4 --> P5[Phase 5: Verification & Coverage]
    P5 --> P6[Phase 6: Synthesis & Timing]
```

### Phase 1 – Single-Cycle CPU (In Progress 🚀)
- [x] Project Setup & Structure Planning
- [x] RV32I ISA Study
- [ ] Program Counter (PC) Module
- [ ] Instruction Memory Module
- [ ] Register File Module
- [ ] Arithmetic Logic Unit (ALU)
- [ ] Immediate Generator
- [ ] Control Unit & Instruction Decoder
- [ ] Data Memory Module
- [ ] Branch Unit
- [ ] Datapath Integration
- [ ] Single-Cycle CPU Verification (Testbench)

### Phase 2 – Pipeline Registers & Stages
- [ ] Instruction Fetch (IF) Stage
- [ ] Instruction Decode (ID) Stage
- [ ] Execute (EX) Stage
- [ ] Memory Access (MEM) Stage
- [ ] Write-Back (WB) Stage
- [ ] Pipeline Registers (IF/ID, ID/EX, EX/MEM, MEM/WB)

### Phase 3 – Hazard Handling
- [ ] Hazard Detection Unit (Stall logic)
- [ ] Forwarding Unit (EX-to-EX, MEM-to-EX)
- [ ] Flush Control Logic for branches/jumps

### Phase 4 – Advanced Features
- [ ] Dynamic Branch Predictor
- [ ] Hardware Performance Counters
- [ ] Memory-Mapped I/O (MMIO) Subsystem
- [ ] UART Interface Peripheral
- [ ] Hardware Timer Peripheral
- [ ] Hardware Debug Module

### Phase 5 – Verification
- [ ] SystemVerilog Self-Checking Testbench
- [ ] SystemVerilog Assertions (SVA) for Protocol/Interface Checking
- [ ] Functional Coverage & Code Coverage Analysis

### Phase 6 – Synthesis & Documentation
- [ ] Vivado Synthesis & Implementation Run
- [ ] Timing Constraint Tuning & Timing Closure Analysis
- [ ] Resource Utilization & Power Estimation Report
- [ ] Final Project Technical Report

---

## Current Status & Milestones

- **Current Status**: 🟢 Phase 1 Started (Infrastructure and Planning completed).
- **Completed**:
  - Detailed architecture planning and requirements definition.
  - Project directory structure established.
  - Development coding standards & naming conventions defined.
- **Next Milestone**: Study the RV32I Instruction Set Architecture and begin implementing the `program_counter` module.

---

## Tools Used
- **Synthesizer/Simulator**: AMD Vivado Simulator (Vivado 202x.x)
- **Version Control**: Git
- **Linting & Simulation**: Verilator / Icarus Verilog (optional helper tools)

---

## License
This project is licensed under the [MIT License](LICENSE).

---

## Author
Developed by the **Enhanced RISC-V CPU Contributors**.
