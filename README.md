Synchronous FIFO Design using Verilog HDL

Project Description

Designed and implemented an 8-bit Synchronous FIFO (First-In First-Out) with a depth of 8 using Verilog HDL.

Features

- 8-bit data width
- FIFO depth of 8
- Synchronous read and write operations
- Full and Empty flag generation
- Common clock and reset

Tools Used

- Verilog HDL
- Xilinx Vivado

Project Files

- synchronous_fifo.v – Design module
- synchronous_fifo_tb.v – Testbench

Necessity of the Project

Synchronous FIFO is essential for temporary data storage and reliable data transfer between digital modules operating with a common clock. It maintains the order of data, prevents invalid read and write operations using Full and Empty flags, and improves data handling efficiency in digital systems.

Working Principle

Data is written into the FIFO memory using the write pointer and read from memory using the read pointer. The Full and Empty flags indicate the FIFO status.

Author

K. Sivatrisha
