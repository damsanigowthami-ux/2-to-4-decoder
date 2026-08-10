# 2-to-4 Decoder using Verilog

## Introduction
A 2-to-4 Decoder is a combinational logic circuit that converts a 2-bit binary input into one of four outputs. Only one output remains HIGH at a time based on the input combination.

## Truth Table

| A | B | Y0 | Y1 | Y2 | Y3 |
|---|---|----|----|----|----|
| 0 | 0 | 1  | 0  | 0  | 0  |
| 0 | 1 | 0  | 1  | 0  | 0  |
| 1 | 0 | 0  | 0  | 1  | 0  |
| 1 | 1 | 0  | 0  | 0  | 1  |

## Tools Used
- Verilog HDL
- ModelSim / Vivado / Xilinx ISE
- GitHub

## Files
- decoder_2to4.v → Design module
- decoder_2to4_tb.v → Testbench
- output_results.txt → Simulation results

## Applications
- Memory Address Decoding
- Data Routing
- Digital Systems
- Control Units

## Author
Your Name