---
layout: page
title: Differential Inverse Kinematics of the Franka Emika Panda
description: Jacobian inversion and numerical integration for a 7-DoF manipulator in a pick-and-place task
img: assets/img/projects/franka_poster.jpg
importance: 4
category: research
---

**Context:** Research article and poster, Numerical Methods course (CC2104), UTEC, 2026-2. Team of four.

<p>
  <a href="{{ '/assets/pdf/franka_article.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Article (PDF)</a>
  <a href="{{ '/assets/pdf/franka_poster.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Poster (PDF)</a>
  <a href="https://github.com/ARomuloChuquillanqui/franka-differential-ik" class="btn btn-sm z-depth-0" role="button" target="_blank">Code (GitHub)</a>
</p>

**Question.** For a redundant 7-DoF robot doing a pick-and-place task, what matters more for accuracy: how the Jacobian is inverted, or how the joint velocities are integrated?

**Method.** We modeled the differential kinematics of the Franka Emika Panda with elementary transformations and compared two inversions, the **Moore–Penrose pseudoinverse** and **damped least squares (DLS)**, combined with three integrators: **Euler, RK4 and Adams–Bashforth–Moulton (ABM)**. We varied the damping, the time step, the joint configuration and the gain of a secondary null-space task.

<div class="row">
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/franka_drift_step.png" class="img-fluid rounded z-depth-1" %}
  </div>
  <div class="col-sm mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/franka_drift_time.png" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Maximum drift versus time step (left) and versus computation time (right) for Euler, RK4 and ABM.
</div>

**Results.**

- The model reproduced the reference kinematics with differences of about $10^{-12}$ m.
- The measured convergence orders were 1, 4 and about 3, and with the base parameters all three integrators met the grasp (10 mm) and target (5 mm) tolerances.
- With RK4 and ABM, the Cartesian error depended on the **damping and the null-space leakage**, not on the time step. With damping $\lambda = 0.05$ the grasp failed in every configuration.
- A per-sample Newton correction reduced the tool error to about $10^{-8}$ m.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/franka_singularity.png" title="Behavior near a singularity: joint-velocity norm, minimum singular value of the Jacobian, Cartesian error and joint angles for the pseudoinverse and DLS with two damping values." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Behavior near a singularity: joint-velocity norm, minimum singular value of the Jacobian, Cartesian error and joint angles for the pseudoinverse and DLS with two damping values.
</div>

**Conclusion.** With fourth-order integrators, accuracy depends more on the design of the inversion than on the integration method.

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/franka_poster.jpg" title="Our team presenting the poster at UTEC." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Our team presenting the poster at UTEC.
</div>
