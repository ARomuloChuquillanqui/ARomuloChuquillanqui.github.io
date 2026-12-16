---
layout: page
title: Digital Twin of a Smart Classroom
description: ESP32 sensor network, ESP-NOW, MQTT, InfluxDB and Grafana for classroom L418 at UTEC
img:
importance: 1
category: research
---

**Context:** Interdisciplinary Project PI3103 (UTEC, 2026-2), continued as research with Prof. J. Figueroa.

**Goal.** Build the sensing layer of a digital twin for classroom L418: measure what happens in the room in real time and make the data available to the whole university community.

**What I did**

- Wired and soldered the sensor nodes and built the CO<sub>2</sub> (MH-Z19) and sound (INMP441) nodes on ESP32 boards.
- Designed the communication and data architecture: sensor nodes → **ESP-NOW** → ESP32 gateway → **MQTT** → Mosquitto, Telegraf and **InfluxDB** → **Grafana** dashboards with CSV export, all deployed with **Docker**.
- Validated the full pipeline end to end; the professor adopted the architecture as the baseline for the other teams of the section.

**Sensors in the room:** thermal camera (MLX90640) on the door frame to count entries and exits, door opening (KY-024), CO<sub>2</sub>, sound, light (BH1750) and environment (BME280).

**Next steps:** cloud deployment, more sustainable power for the nodes, and connecting the data to a systems model (SysON) to generate corrective actions in real time.

<!-- TODO: agrega fotos del montaje y una captura del dashboard en assets/img/ y muéstralas aquí -->
