# Pipelined Processor with Floating Point ALU

Design and simulation of a 5-stage Pipelined Processor integrated with a custom IEEE 754 Floating Point Unit (FPU). Optimized for high-throughput matrix operations and efficient instruction flow.

## Key Features
- **5-Stage Pipeline:** Implementation of Fetch, Decode, Execute, Memory, and Writeback stages.
- **Integrated FPU:** Native support for FP16 and FP32 operations (Addition, Subtraction, Multiplication, and Division) within the execution stage.
- **Advanced Hazard Unit:** Logic for data forwarding and stalls to resolve RAW (Read After Write) hazards and minimize pipeline bubbles.
- **Dual Register File:** Independent register management for integer and floating-point data.
- **Optimized Performance:** Achieved an effective CPI of ~1.16 through microcode optimization for fixed-size matrix operations (2x2).

## System Architecture
The processor is designed to handle complex mathematical workloads by integrating specialized modules:

1. **Datapath Control:** Extended control signals to manage dual register files and floating-point specific execution.
2. **Forwarding Unit:** Specialized hardware to feed results directly back into the ALU/FPU stages, reducing the need for stalls.
3. **Hazard Detection:** Monitors instruction dependencies and manages pipeline flushes or stalls during load-use scenarios.
4. **Microcode Optimization:** Linear execution flow designed to eliminate branch penalties in repetitive arithmetic tasks.

## Technical Specifications
- **Architecture:** Pipelined RISC-based design.
- **Data Formats:** IEEE 754 Half (16-bit) and Single (32-bit) precision.
- **Performance Metric:** ~1.16 CPI (Cycles Per Instruction) in matrix multiplication benchmarks.
- **Target Platform:** Designed for synthesis and simulation in Xilinx Vivado.

## Project Structure
- `rtl/`: Verilog source files for the CPU, FPU, and memory modules.
- `sim/`: Testbenches and simulation results.
- `docs/`: Technical documentation and architecture diagrams.

---
*Project developed by Group r2d2 - UTEC.*
