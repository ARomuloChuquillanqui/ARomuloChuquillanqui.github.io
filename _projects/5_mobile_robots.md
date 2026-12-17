---
layout: page
title: Mobile Robot Modeling and Prototyping
description: Differential-drive robot modeled in Simscape and with Lagrange in Simulink, compared with a physical prototype
img: assets/img/projects/robot_trajectory.png
importance: 5
category: coursework
---

**Context:** Rigid-Body Dynamics course (MT2001), UTEC, 2026-2. Labs 4.2 and 4.3. Earlier labs covered the kinematics and kinetics of a three-wheel omnidirectional robot in Simulink.

<p>
  <a href="{{ '/assets/pdf/mobile_robot_report.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Report (PDF)</a>
  <a href="https://github.com/ARomuloChuquillanqui/mobile-robot-dynamics" class="btn btn-sm z-depth-0" role="button" target="_blank">Code (GitHub)</a>
</p>

**Goal.** Predict how a two-wheel differential-drive robot moves and check the prediction against a real prototype.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/robot_trajectory.png" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/robot_strobe.png" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Trajectory 2 simulated in Simscape: path compared with the ideal route (left) and 3D animation of the robot body (right).
</div>

**What we built**

- A **Simscape Multibody** model of the robot with its motors and wheel contact.
- A **Lagrange** dynamic model in Simulink, driven by the same motor commands.
- A **physical prototype** with an Arduino Nano, a TB6612FNG motor driver and LiPo power. Its trajectories were recorded on video and measured with Tracker.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/robot_simscape.png" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/robot_lagrange.png" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Simscape model (left) and Lagrange model in Simulink (right).
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-8 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/mobile_robot_team.jpg" title="Team working session with the prototype." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Team working session with the prototype.
</div>

<!-- TODO: agrega una figura de la comparación simulación vs. experimento y el video del carrito -->
