---
layout: page
title: Digital Twin of a Smart Classroom
description: ESP32 sensor network with ESP-NOW, MQTT, InfluxDB and Grafana for a classroom at UTEC
img: assets/img/projects/twin_grafana.png
importance: 1
category: research
---

**Context:** Interdisciplinary Project PI3103 (UTEC, 2026-2), continued as research with Prof. J. Figueroa. Team of four.

<p>
  <a href="{{ '/assets/pdf/digital_twin_report.pdf' | relative_url }}" class="btn btn-sm z-depth-0" role="button" target="_blank">Report (PDF)</a>
</p>

**Goal.** Build the sensing layer of a digital twin for a classroom: measure what happens in the room in real time and make the data available to the university community.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/twin_grafana.png" title="Real-time Grafana dashboard: CO<sub>2</sub>, room state, sound level and node status." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Real-time Grafana dashboard: CO<sub>2</sub>, room state, sound level and node status.
</div>

**What I did**

- Wired and soldered the sensor nodes and built the CO<sub>2</sub> (MH-Z19) and sound (INMP441) nodes on ESP32 boards.
- Designed the communication and data architecture: sensor nodes → **ESP-NOW** → ESP32 gateway → **MQTT** → Mosquitto, Telegraf and **InfluxDB** → **Grafana** dashboards with CSV export, all deployed with **Docker**.
- Validated the full pipeline end to end. The professor adopted the architecture as the baseline for the other teams of the section.

<div class="row justify-content-sm-center">
  <div class="col-sm-12 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/twin_architecture.jpg" title="Architecture of the system: data acquisition (IoT sensors, gateway, MQTT, Telegraf, InfluxDB) and web application (backend, frontend and Grafana)." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Architecture of the system: data acquisition (IoT sensors, gateway, MQTT, Telegraf, InfluxDB) and web application (backend, frontend and Grafana).
</div>

<div class="row justify-content-sm-center">
  <div class="col-sm-9 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/projects/twin_docker.png" title="The server stack running in Docker: Mosquitto, InfluxDB, Telegraf and Grafana." class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  The server stack running in Docker: Mosquitto, InfluxDB, Telegraf and Grafana.
</div>

**Sensors in the room:** thermal camera (MLX90640) on the door frame to count entries and exits, door opening (KY-024), CO<sub>2</sub>, sound, light (BH1750) and environment (BME280).

**Next steps:** cloud deployment, more sustainable power for the nodes, and connecting the data to a systems model (SysON) to generate corrective actions in real time.
