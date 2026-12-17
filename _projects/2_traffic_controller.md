---
layout: page
title: Concurrent Traffic Light Controller in VHDL
description: Vehicular and pedestrian traffic controller on an Artix-7 FPGA (Basys 3)
img: assets/img/projects/traffic_fsm.jpg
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

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/traffic_fsm.jpg" title="Moore state machine of the controller: vehicle green (S0), vehicle yellow (S1), pedestrian green (S2) and pedestrian blinking (S3), driven by the 1 Hz second counter." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Moore state machine of the controller: vehicle green (S0), vehicle yellow (S1), pedestrian green (S2) and pedestrian blinking (S3), driven by the 1 Hz second counter.
</div>

**Validation:** functional simulation in Vivado and implementation on the Basys 3 with external LEDs through the Pmod ports.

<!-- TODO: agrega una captura de la simulación y el video del laboratorio -->
