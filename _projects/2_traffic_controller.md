---
layout: page
title: Concurrent Traffic Light Controller in VHDL
description: Vehicular and pedestrian traffic controller on an Artix-7 FPGA (Basys 3)
img: assets/img/projects/traffic_fsm.jpg
importance: 2
category: coursework
---

**Context:** Digital Circuits course project, UTEC. Team of four.

<p>
  <a href="{{ '/assets/pdf/traffic_controller_report.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Report (PDF)</a>
  <a href="https://www.youtube.com/watch?v=kd_1FfWK7Qc" class="btn btn-sm z-depth-0" role="button" target="_blank">Video (YouTube)</a>
  <a href="https://github.com/ARomuloChuquillanqui/traffic-controller-vhdl" class="btn btn-sm z-depth-0" role="button" target="_blank">Code (GitHub)</a>
</p>

**Problem.** Traffic controllers built on sequential microcontrollers struggle with concurrent tasks (countdowns, button reading, display refresh). An FPGA runs all of them in parallel.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/traffic_fsm.jpg" title="Moore state machine of the controller: vehicle green (S0), vehicle yellow (S1), pedestrian green (S2) and pedestrian blinking (S3), driven by the 1 Hz second counter." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Moore state machine of the controller: vehicle green (S0), vehicle yellow (S1), pedestrian green (S2) and pedestrian blinking (S3), driven by the 1 Hz second counter.
</div>

**Architecture** (six VHDL modules instantiated in a top-level entity):

- **Debouncer:** two-stage synchronizer against metastability, 20 ms stability filter and rising-edge detector.
- **1 Hz timer:** frequency divider from the 100 MHz clock.
- **Moore FSM:** four states. A pedestrian request shortens the vehicle green phase, and an **anti-abuse grace cycle** ignores new requests for one cycle after repeated presses.
- **Countdown and display:** remaining time on a multiplexed 7-segment display refreshed at about 763 Hz, with leading-zero suppression.

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/traffic_hardware.jpg" title="Implementation on the Basys 3 with external LEDs connected through the Pmod ports." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Implementation on the Basys 3 with external LEDs connected through the Pmod ports.
</div>

**Validation:** functional simulation in Vivado and implementation on hardware.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include video.liquid path="https://www.youtube.com/embed/kd_1FfWK7Qc" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Project video.
</div>
