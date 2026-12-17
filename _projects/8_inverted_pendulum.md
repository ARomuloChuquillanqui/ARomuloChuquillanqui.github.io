---
layout: page
title: Balance Control of an Inverted Pendulum on a Cart
description: Modeling, stability analysis, PID and LQR control in MATLAB and Simulink
img: assets/img/projects/pendulum_cover.jpg
importance: 6
category: coursework
---

**Context:** Graded practice PC3, Modeling and Simulation course, UTEC, 2026-2. Team of four.

<p>
  <a href="{{ '/assets/pdf/inverted_pendulum_slides.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Slides (PDF)</a>
  <a href="https://github.com/ARomuloChuquillanqui/modelado-pendulo-invertido" class="btn btn-sm z-depth-0" role="button" target="_blank">Code (GitHub)</a>
</p>

**Problem.** Keep a bar balanced upright on a cart that can only push left or right, the classic "broom balancing" problem.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/pendulum_model.jpg" title="Dynamic model: equations of motion of the bar and the cart, linearization and transfer function." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Dynamic model: equations of motion of the bar and the cart, linearization and transfer function.
</div>

**What we did**

- Derived and linearized the equations of motion and obtained the transfer function and the **state-space** model.
- Built the model in **Simulink** and analyzed it in time and frequency. The open-loop pole at $s = +2.81$ makes the system unstable.
- Showed that a proportional gain alone cannot stabilize it: as $K_a$ grows from 1 to 10 000, the unstable pole moves from 2.81 to 27.2.
- Designed a **PID** with an adapted Ziegler–Nichols method. It is stable, but with about 89 % overshoot and about 9.3 s settling time.
- Proposed an **LQR** regulator with an AI assistant and verified it in MATLAB. It balances the bar in about 2.4 s and also brings the cart back to its starting point.

<div class="row justify-content-sm-center">
  <div class="col-sm-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/pendulum_lqr.jpg" title="LQR regulator compared with the PID controller." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  LQR regulator compared with the PID controller.
</div>
