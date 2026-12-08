---
layout: default
title: Homework Guide
nav_order: 10
permalink: /homework
---

# Homework Guide
{: .no_toc }

What each homework question tests and where the matching notes are. The homework shows the lecturer's question style: timing diagrams, short step-by-step calculations, and "explain why" questions about Docker behaviour. Expect exam questions in the same shape.
{: .fs-5 .fw-300 }

{: .exam }
> Redo each question **closed-book and timed** before checking your submitted answer.

| Question | Skill tested | Notes |
|:--|:--|:--|
| HW1 Q1 | UART frame for `'a'`: 7 data bits LSB first, even parity, start/stop bits, timing diagram | [L3 · UART](embedded/l03-embedded-devices-2#uart-universal-asynchronous-receivertransmitter) |
| HW1 Q2 | I²C time for 10 bytes at 100 kHz (address + R/W̄ once; ACK bits count) | [L3 · I²C](embedded/l03-embedded-devices-2#ic-inter-integrated-circuit) |
| HW1 Q3 | SPI daisy-chain wiring; SDI1/SDO1 timing; store-and-forward vs 1-bit pass-through | [L3 · SPI](embedded/l03-embedded-devices-2#multiple-slaves) |
| HW1 Q4 | Gyro rate 36 °/s with +10 °/s bias integrated → drift; sketch angle vs time with slopes | [L4 · Gyro integration](embedded/l04-sensors#sources-of-error-integrating-a-gyro) |
| HW2 Q1 | hello-world rootfs via `docker create` + `docker export`/`cp`; single static binary, no /bin or /lib | [L8 · Base images](containers/l08-docker-image#base-images) |
| HW2 Q2 | Kubernetes basics (pods, deployments, services) | [L7 · Orchestration](containers/l07-container-fundamentals#platform-technologies-run-containers-as-clusters) |
| HW3 Q1 | FROM / RUN / ENTRYPOINT / CMD; build time vs run time; CMD overridden by run args; attaching to an exited container | [L9 · Dockerfile](containers/l09-docker-container-1#dockerfile-instructions) |
| HW3 Q2 | Restart policy `always`: exit 0, exit 1, `docker stop`, daemon restart; vs `docker restart` | [L10 · Restart policies](containers/l10-docker-container-2#restart-policies-hw3-q2) |
| HW3 Q3 | TDoA hyperbola: 2α = 10, c = 13, β² = c² − α² = 144; branch from the sign of AC − BC | [L11 · TDoA](localisation/l11-localisation-1#hyperbola-derivation) |
| HW3 Q4 | ML with Gaussian errors: $$ J(\mathbf{p}) = \sum (r_i/\sigma_i)^2 $$; how the estimate shifts when σ₁ changes | [L12 · Gaussian ML](localisation/l12-localisation-2#gaussian-ml--weighted-least-squares) |

## Kubernetes quick reference (HW2 Q2)

These were not covered in the lecture slides, so here is a short summary:

- **Pod**: the smallest deployable unit; one or more containers sharing network and storage.
- **Deployment**: declares the desired number of pod **replicas** and handles rolling updates and self-healing.
- **Service**: a stable network endpoint (virtual IP / DNS name) that load-balances across a set of pods chosen by **labels**.
- **Node / cluster**: worker machines running pods, managed by the control plane.
