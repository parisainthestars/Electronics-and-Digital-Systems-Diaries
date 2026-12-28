# FPGA-Summer-School-Content

At FPGA Summer School, we compared FPGAs with CPUs and DSPs and learned how to describe digital circuits in **Verilog**. We covered combinational logic, sequential logic, and finite state machines.

## Working with Zynq

We learned how the **processing system (PS)** communicates with the **programmable logic (PL)** through AXI interfaces.

<p align="center">
  <img src="plots/zynq-pl-ps.webp" width="500" alt="AXI connections between the programmable logic and the Zynq processor, memory, and peripherals.">
  <br>
  <em>Figure 1. AXI connections between the PL and PS on a Zynq chip.</em>
</p>

## Working in Vivado

We simulated several small designs in **Vivado**. For each simulation, we created a project, added the Verilog files and a testbench, then ran a behavioral simulation and checked the output waveforms. We also learned how synthesis, implementation, and bitstream generation fit into the design process.

One example we worked on was a hardware adder. The processor sends two inputs through one AXI GPIO block and reads the sum through the other.

<p align="center">
  <img src="plots/vivado-adder.webp" width="820" alt="Vivado block design connecting a Zynq processor through an AXI interconnect to two GPIO blocks and an RTL adder.">
  <br>
  <em>Figure 2. Vivado block design showing how the Zynq processor connects to the adder.</em>
</p>

## Course slides

- [Introduction to FPGAs and Zynq](slides/introduction/)
- [HDL Coding in Verilog](slides/Lecture_02_HDL_3.pdf)
