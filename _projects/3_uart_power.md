---
layout: page
title: RTL Architecture for Mean Signal Power via UART
description: Serial data acquisition, Block RAM and a power-computation datapath on an Artix-7 FPGA (Basys 3)
img: assets/img/projects/uart_rtl_schematic.png
importance: 3
category: coursework
---

**Context:** Digital Circuits course project, UTEC. Team of four.

<p>
  <a href="{{ '/assets/pdf/uart_power_report.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Report (PDF)</a>
  <a href="https://www.youtube.com/watch?v=YNsGW9yrCXs" class="btn btn-sm z-depth-0" role="button" target="_blank">Video (YouTube)</a>
</p>

**What it does.** The FPGA receives a stream of ASCII characters from a PC over UART, keeps only the valid ones (digits and lowercase letters, mapped to values 0–35), stores 256 samples in Block RAM and computes the **mean-square power** of the signal:

$$
P = \frac{1}{256}\sum_{n=0}^{255} x[n]^2
$$

The division by 256 is a right shift by 8 bits. The result appears on the 7-segment display.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/uart_rtl_schematic.png" title="RTL schematic generated in Vivado: UART receiver, 256-sample RAM, power calculator, report generator, UART transmitter and display controller." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  RTL schematic generated in Vivado: UART receiver, 256-sample RAM, power calculator, report generator, UART transmitter and display controller.
</div>

**Modules:** UART receiver and transmitter (FSMs with two-flip-flop synchronizers), power calculator (FSM driving the RAM addresses and a 20-bit accumulator), display controller, and a report generator that sends the character-frequency count back to the PC on demand, sharing the UART line through a multiplexer and a `tx_busy` handshake.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/uart_hardware.jpg" title="Hardware-in-the-loop test: the PC sends characters over the serial terminal to the Basys 3." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Hardware-in-the-loop test: the PC sends characters over the serial terminal to the Basys 3.
</div>

**Validation:** four testbench stress cases in Vivado (full buffer, mixed input, overflow, noise filtering) and hardware-in-the-loop with PuTTY. The design uses only about **3 % of the LUTs** of the FPGA.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/YNsGW9yrCXs" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Project video.
</div>

<!-- TODO: agrega el enlace al repositorio del código -->
