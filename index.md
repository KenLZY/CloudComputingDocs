---
layout: home
title: Home
nav_order: 1
permalink: /
---

# 50.046 Cloud Computing & IoT
{: .fs-8 }

Revision notes for lectures 2–20 of the module: from the transistors-and-buses view of an ESP32, through containers and IoT protocols, to localisation, radar, BLE, RFID and machine learning on tiny devices.
{: .fs-5 .fw-300 }

[Start reading](embedded/l02-embedded-devices-1){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Formula sheet](formula-sheet){: .btn .fs-5 .mb-4 .mb-md-0 }

---

## About these notes

These pages condense the 50.046 lecture slides (2026 Term 7) into readable notes. Each lecture page has:

- **Learning objectives** at the top, so you know what the lecture expects you to be able to do.
- **Notes** organised by the lecture's own sections, with diagrams, definitions and the formulas you need.
- **Worked examples** reproduced from the slides, with every step shown.
- **Flashcards** for quick recall, on every lecture page and as a combined deck on each section page.
- **Check yourself** questions at the bottom, with collapsible answers, in the style of the homework.

The module is taught in two halves:

| Half | Lecturer | Lectures |
|:-----|:---------|:---------|
| Embedded systems, IoT architecture, containers | Assoc. Prof. Jihong Park | L2 – L10 |
| Localisation, wireless sensing, IoT networking, on-device AI | Asst. Prof. Seungnyun Kim | L11 – L20 |

## By the end of this course, you should be able to

- Explain what sits inside an embedded system (processor, memory, I/O) and compare MCUs with MPUs, von Neumann with Harvard, and RISC with CISC.
- Draw timing diagrams for UART, I²C and SPI, and work out frame contents and transfer times.
- Describe how IMU sensors fail (bias, drift, noise) and how a complementary filter fuses them.
- Map an IoT system onto the seven layers of the AWS IoT well-architected framework, and explain what an API gateway does.
- Compare HTTP, MQTT and CoAP, including MQTT QoS levels, topics, retained messages and Last Will.
- Explain containers versus VMs, Docker image layers, Dockerfile caching, container lifecycle, resource limits, cgroups and namespaces.
- Localise a device using identity, fingerprinting, RSSI, ToF, TDoA and AoA, and estimate position with least squares and maximum likelihood.
- Compute UWB ranges with single- and double-sided two-way ranging.
- Explain radar range, Doppler, FMCW and resolution, and how ISAC reuses communication signals for sensing.
- Walk a BLE packet through ATT, L2CAP and HCI, and pick mesh routes with ETX and ETT.
- Explain passive RFID, EPC Gen2 slot efficiency, TinyML deployment, model compression, and federated/split learning.

## Lecture map

| # | Topic | Section |
|:--|:------|:--------|
| L2 | [Embedded Devices I: processors, architecture, memory](embedded/l02-embedded-devices-1) | Embedded Systems |
| L3 | [Embedded Devices II: UART, I²C, SPI, CAN, PWM](embedded/l03-embedded-devices-2) | Embedded Systems |
| L4 | [Sensors and IMU sensor fusion](embedded/l04-sensors) | Embedded Systems |
| L5 | [IoT framework and API gateways](iot-arch/l05-iot-framework) | IoT Architecture & Protocols |
| L6 | [IoT protocols: HTTP, MQTT, CoAP](iot-arch/l06-iot-protocols) | IoT Architecture & Protocols |
| L7 | [Container fundamentals](containers/l07-container-fundamentals) | Containers |
| L8 | [Docker images](containers/l08-docker-image) | Containers |
| L9 | [Docker containers I: building images, run/attach/exec](containers/l09-docker-container-1) | Containers |
| L10 | [Docker containers II: resource limits, cgroups, namespaces](containers/l10-docker-container-2) | Containers |
| L11 | [Localisation I: identity, fingerprinting, lateration](localisation/l11-localisation-1) | Localisation |
| L12 | [Localisation II: angulation, dead reckoning, ML estimation](localisation/l12-localisation-2) | Localisation |
| L13 | [Localisation applications: UWB and two-way ranging](localisation/l13-localisation-applications) | Localisation |
| L14 | [Wireless applications I: radar](wireless/l14-wireless-applications-1) | Wireless Sensing |
| L15 | [Wireless applications II: ISAC](wireless/l15-wireless-applications-2) | Wireless Sensing |
| L16 | [Networking for IoT I: spectrum and BLE](networking/l16-networking-1) | IoT Networking |
| L17 | [Networking for IoT II: BLE host stack and mesh routing](networking/l17-networking-2) | IoT Networking |
| L18 | [IoT applications: RFID](networking/l18-iot-applications) | IoT Networking |
| L19 | [Cloud & on-device AI I: TinyML](ai/l19-cloud-on-device-ai-1) | Cloud & On-Device AI |
| L20 | [Cloud & on-device AI II: federated and split learning](ai/l20-cloud-on-device-ai-2) | Cloud & On-Device AI |
