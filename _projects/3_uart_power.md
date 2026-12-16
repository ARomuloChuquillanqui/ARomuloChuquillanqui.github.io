---
layout: page
title: RTL Architecture for Mean Signal Power via UART
description: Serial data acquisition, Block RAM and DSP datapath on an Artix-7 FPGA (Basys 3)
img:
importance: 3
category: coursework
---

**Context:** Digital Circuits course project, UTEC. Team of four.

**What it does.** The FPGA receives a stream of ASCII characters from a PC over UART, keeps only the valid ones (digits and lowercase letters, mapped to values 0–35), stores 256 samples in Block RAM and computes the **mean-square power** of the signal:

$$
P = \frac{1}{256}\sum_{n=0}^{255} x[n]^2
$$

The division by 256 is a right shift by 8 bits. The result appears on the 7-segment display.

**Modules:** UART receiver and transmitter (FSMs with two-flip-flop synchronizers), power calculator (FSM driving the RAM addresses and a 20-bit accumulator), display controller, and a report generator that sends the character-frequency count back to the PC on demand, sharing the UART line through a multiplexer and a `tx_busy` handshake.

**Validation:** four testbench stress cases in Vivado (full buffer, mixed input, overflow, noise filtering) and hardware-in-the-loop with PuTTY. The design uses only about **3 % of the LUTs** of the FPGA.
