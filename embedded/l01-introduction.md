---
layout: default
title: "L1 · Course Introduction"
parent: Embedded Systems
nav_order: 1
---

# L1 · Course Introduction
{: .no_toc }

Module overview for 50.046 Cloud Computing and IoT.
{: .fs-6 .fw-300 }

{: .warning-title }
> Slides not uploaded yet
>
> The Lecture 1 slides were not in the course files used to build this site, so this page only gives the module map. Add the L1 slides and this page can be filled in like the others.

## How the module fits together

An IoT system runs from a sensor on a microcontroller all the way to a service in the cloud. The lectures follow that path:

1. **The device** (L2–L4): the processor, memory and serial buses on the board, and the sensors that turn the physical world into numbers.
2. **The system architecture** (L5–L6): how devices, gateways and cloud services are layered, and the protocols (MQTT, CoAP, HTTP) that carry data between them.
3. **The cloud runtime** (L7–L10): packaging and running services with containers.
4. **Where things are** (L11–L13): localisation from radio measurements, ending in UWB two-way ranging.
5. **Sensing with radio** (L14–L15): radar, and reusing communication signals for sensing (ISAC).
6. **The network** (L16–L18): spectrum, Bluetooth Low Energy, mesh routing, and RFID.
7. **Intelligence** (L19–L20): running ML on tiny devices and training across many devices.

## Course logistics mentioned in later slides

- Each group receives a **CCIoT kit** (ESP32-based MakePython board and sensors) used in the labs and project.
- Homework: HW1 (serial buses, IMU), HW2 (Docker images, Kubernetes), HW3 (Dockerfile, restart policy, TDoA, ML localisation). See the [Homework Guide](../homework).
- The group project is graded on **Innovation, Relevance, Presentation and Feasibility** (10 marks each), with optional **Business Viability**. The rubric appears in the L8 slides.

### Project rubric summary

| Criterion | What "Exceeds expectations" looks like |
|:----------|:---------------------------------------|
| Innovation | A clearly different approach, backed by literature or competitor analysis and technical evidence |
| Relevance | Cloud and IoT are integrated well, with reasoned choices about reliability, scalability, communication and efficiency |
| Presentation | Confident and concise; demos prepared; Q&A answers justify the trade-offs |
| Feasibility | Validated under realistic conditions with measured results, cost estimates, failure handling and a deployment path |
| Business viability (optional) | Demand and advantage backed by evidence, credible financials and a route to market |

Feedback from past cohorts asked for quantitative comparisons with existing solutions, clearer explanations of how the cloud part adds value, fewer text-heavy slides, and stronger evidence of feasibility (operating cost, sensor placement, robustness).
