---
layout: page
title: Concurrent Traffic Light Controller in VHDL
description: Vehicular and pedestrian traffic controller on an Artix-7 FPGA (Basys 3)
img:
importance: 2
category: coursework
---

**Context:** Digital Circuits course project, UTEC. Team of four.

**Problem.** Traffic controllers built on sequential microcontrollers struggle with concurrent tasks (countdowns, button reading, display refresh). An FPGA runs all of them in parallel.

**Architecture** (six VHDL modules instantiated in a top-level entity):

- **Debouncer:** two-stage synchronizer against metastability, 20 ms stability filter and rising-edge detector.
- **1 Hz timer:** frequency divider from the 100 MHz clock.
- **Moore FSM:** four states (vehicle green, vehicle yellow, pedestrian green, pedestrian blinking). A pedestrian request shortens the green phase, and an **anti-abuse grace cycle** blocks the button after three consecutive requests.
- **Countdown and display:** remaining time on a multiplexed 7-segment display refreshed at about 763 Hz, with leading-zero suppression.

**Validation:** functional simulation in Vivado and implementation on the Basys 3 with external LEDs through the Pmod ports.

<!-- TODO: agrega el diagrama de estados, una captura de la simulación y el video del laboratorio -->
