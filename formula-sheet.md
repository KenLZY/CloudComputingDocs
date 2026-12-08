---
layout: default
title: Formula Sheet
nav_order: 9
permalink: /formula-sheet
---

# Formula Sheet
{: .no_toc }

Every formula and rule of thumb from the module on one page. Each section links to the lecture it comes from.
{: .fs-6 .fw-300 }

<details open markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

---

## Embedded systems ([L2](embedded/l02-embedded-devices-1), [L3](embedded/l03-embedded-devices-2))

| Quantity | Formula |
|:--|:--|
| Bus bandwidth | width (bits) × clock (Hz) ÷ 8 → bytes/s. ESP32 SRAM: 32 × 240 M / 8 = 960 MB/s; QSPI: 4 × 80 M / 8 = 40 MB/s |
| UART bit time | $$ 1/\text{baud} $$; frame = 1 start (0) + data (LSB first) + parity + stop (1) |
| Even parity bit | Makes the total number of 1s (data + parity) even |
| I²C transfer | Address frame 9 bits (7 addr + R/W̄ + ACK) + 9 bits per data byte; $$ t = \text{bits}/f_{\text{SCL}} $$ |
| SPI modes | Mode = 2·CPOL + CPHA. CPHA = 0 → sample on the first (leading) edge |
| CAN arbitration | Wired-AND, dominant 0; **lowest ID wins** |
| PWM | $$ V_{\text{out}} = V_{\text{in}} \times \text{duty} $$, $$ \text{duty} = t_{\text{on}}/T $$ |

## Sensors ([L4](embedded/l04-sensors))

| Quantity | Formula |
|:--|:--|
| Gyro integration | $$ \theta_t = \theta_{t-1} + \tilde{\omega}\,\Delta t $$; bias $$ b $$ → drift $$ b \cdot t $$ |
| Accelerometer tilt | $$ \theta = \operatorname{atan2}(a_x, a_y) $$ |
| Complementary filter | $$ \theta_t = \alpha(\theta_{t-1} + \tilde{\omega}\Delta t) + (1-\alpha)\theta_{\text{acc}} $$ |

## IoT protocols ([L6](iot-arch/l06-iot-protocols))

| Item | Rule |
|:--|:--|
| MQTT QoS 0 / 1 / 2 | PUBLISH / PUBLISH + PUBACK / PUBLISH + PUBREC + PUBREL + PUBCOMP |
| Wildcards | `+` = one level; `#` = all remaining levels (last) |
| Clear retained | Publish an empty payload with retain = 1 |
| CoAP code | `c.dd`: 3-bit class, 5-bit detail (0.01 GET, 2.05 Content, 4.04 Not Found) |
| CoAP matching | Message ID ↔ ACK; Token ↔ request/response |

## Containers ([L9](containers/l09-docker-container-1), [L10](containers/l10-docker-container-2))

| Item | Rule |
|:--|:--|
| RUN / CMD / ENTRYPOINT | Build time / default run command (overridden by args) / always runs |
| Cache | Invalidated from the first changed instruction downwards |
| Memory | `-m` = RAM; `--memory-swap` = RAM + swap total |
| CPU shares | Relative weight (default 1024); share = $$ c_i / \sum c $$ when all busy |
| cgroups vs namespaces | Limits vs isolation |

## Localisation ([L11](localisation/l11-localisation-1), [L12](localisation/l12-localisation-2))

| Quantity | Formula |
|:--|:--|
| Entropy | $$ H = \log_2 M $$ bits (M equally likely); gain = $$ H_{\text{before}} - H_{\text{after}} $$ |
| Range model | $$ z_i = \lVert \mathbf{p} - \mathbf{a}_i \rVert + n_i $$ |
| ToF range | $$ d = ct $$ (one way), $$ d = ct/2 $$ (round trip) |
| Free-space power | $$ P_r \propto 1/d^2 $$ |
| RSSI model (dBm) | $$ P_0 - 10\eta\log_{10}(d/d_0) $$ |
| GPS | 4 unknowns (x, y, z, clock offset) → ≥ 4 satellites |
| TDoA | $$ \Delta d = c\,\Delta t $$; hyperbola $$ \dfrac{x^2}{\alpha^2} - \dfrac{y^2}{\beta^2} = 1 $$, $$ \alpha = \Delta d/2 $$, $$ \beta^2 = c_f^2 - \alpha^2 $$ ($$ c_f $$ = half the beacon separation) |
| Phase from path difference | $$ \phi = \dfrac{2\pi}{\lambda} d\sin\alpha $$ |
| Steering vector | $$ [1, e^{-j\phi}, e^{-j2\phi}, \dots] $$ |
| Beamforming power | $$ P(\theta) = \lvert \mathbf{a}(\theta)^H \mathbf{y}\rvert^2 $$ |
| Least squares | $$ \min_{\mathbf{p}} \sum_i (z_i - h_i(\mathbf{p}))^2 $$ |
| Gaussian PDF | $$ \dfrac{1}{\sqrt{2\pi}\sigma}\exp\!\left(-\dfrac{n^2}{2\sigma^2}\right) $$ |
| Joint likelihood / NLL | $$ L = \prod_i L_i $$; NLL = $$ -\ln L $$ |
| Gaussian ML = WLS | $$ \min_{\mathbf{p}} \sum_i \left(\dfrac{z_i - h_i(\mathbf{p})}{\sigma_i}\right)^2 $$ |

## UWB ranging ([L13](localisation/l13-localisation-applications))

| Quantity | Formula |
|:--|:--|
| Cross-correlation | $$ C[k] = \sum_n p[n]\, r[n+k] $$; take the **earliest** peak above threshold |
| Timing resolution | $$ \Delta t \approx 1/B $$ (500 MHz → 2 ns) |
| SS-TWR | $$ \text{ToF} = (T_{\text{round}} - T_{\text{reply}})/2 $$ |
| Clock-rate ratio | $$ k = (R_B + D_B)/(R_A + D_A) $$; divide anchor intervals by $$ k $$ |
| DS-TWR | $$ \text{ToF} = \dfrac{R_A R_B - D_A D_B}{R_A + R_B + D_A + D_B} $$ |

## Radar and ISAC ([L14](wireless/l14-wireless-applications-1), [L15](wireless/l15-wireless-applications-2))

| Quantity | Formula |
|:--|:--|
| Radar range | $$ R = c\tau/2 $$ |
| Doppler (monostatic) | $$ f_D = 2v/\lambda $$, $$ v = \lambda f_D / 2 $$ |
| Doppler (bistatic) | $$ f_D = (v_{\text{Tx}} + v_{\text{Rx}})/\lambda $$ |
| Phase slope | $$ \Delta\phi(t) = \phi_0 + 2\pi f_D t $$ → slope = $$ 2\pi f_D $$ |
| FMCW beat | $$ f_b = S\tau = 2SR/c $$ → $$ R = c f_b / (2S) $$ (stationary) |
| Range resolution | $$ \Delta R = c/(2B) $$ |
| Velocity resolution | $$ \Delta v = \lambda / (2 T_{\text{obs}}) $$ |
| Channel | $$ y = hx + n $$; $$ \hat{x} = y/h $$; $$ \hat{h} = y_{\text{pilot}}/x_{\text{pilot}} $$ |
| Power control | $$ P_{\text{tx}} = P_{\text{target}} / \lvert h\rvert^2 $$ |

## Networking ([L16](networking/l16-networking-1), [L17](networking/l17-networking-2))

| Quantity | Formula |
|:--|:--|
| Wavelength / antenna | $$ \lambda = c/f $$; antenna ≈ λ/2 or λ/4 |
| Array spacing | $$ d \le \lambda/2 $$ for unambiguous ±90° steering |
| BLE channels | 40 × 2 MHz; advertising 37/38/39 = 2402/2426/2480 MHz |
| Hopping (CSA#1) | $$ f_{n+1} = (f_n + \text{hop}) \bmod 37 $$ |
| Average current | $$ I_{\text{avg}} = \dfrac{I_a t_a + I_s (T - t_a)}{T} $$; life = mAh / $$ I_{\text{avg}} $$ |
| Little-endian | Low byte first: 0x8005 → `05 80` |
| ATT opcodes | Read Req 0x0A / Rsp 0x0B; Write Req 0x12 / Rsp 0x13; Notification 0x1B |
| L2CAP CIDs | ATT 0x0004; SMP 0x0006 |
| ETX | $$ \text{ETX}_{\text{link}} = 1/(d_f d_r) $$; route ETX = sum; throughput ≈ 1/ETX |
| ETT | $$ \text{ETT}_{\text{link}} = \text{ETX} \times S/B $$; route ETT = sum |

## RFID ([L18](networking/l18-iot-applications))

| Quantity | Formula |
|:--|:--|
| Gen2 slots | $$ K = 2^Q $$ |
| Slot efficiency | $$ E = Np(1-p)^{N-1} $$, $$ p = 1/K $$ |
| Optimum | $$ K = N $$ → $$ E = (1 - 1/N)^{N-1} \to 1/e \approx 36.8\% $$ |
| CFO | tag frequency − reader reference; count FFT peaks |

## On-device AI ([L19](ai/l19-cloud-on-device-ai-1), [L20](ai/l20-cloud-on-device-ai-2))

| Quantity | Formula |
|:--|:--|
| Battery life | hours ≈ Wh / W; Wh = V × Ah |
| Dense layer ops | rows × cols of the weight matrix |
| Quantisation | scale = $$ a/127 $$; $$ q = \operatorname{round}(w/\text{scale}) + z $$; $$ \hat w = (q - z)\cdot\text{scale} $$ |
| Size | FP32 = 4 B/weight; int8 = 1 B/weight |
| Distillation | $$ w \leftarrow w - \eta\nabla(\mathcal{L}_{\text{label}} + \lambda\mathcal{L}_{\text{distill}}) $$ |
| FedAvg | $$ w = \sum_k (n_k/n)\, w_k $$ |
| SL traffic | ∝ activation size × batch size × steps |
