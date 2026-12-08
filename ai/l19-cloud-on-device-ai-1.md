---
layout: default
title: "L19 · Cloud & On-Device AI I"
parent: Cloud & On-Device AI
nav_order: 1
---

# L19 · Cloud & On-Device AI I
{: .no_toc }

Where inference should run, TinyML constraints, model compression (quantisation, pruning, distillation), and deploying a double-tap detector on a wearable.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Contrast handwritten rules with a trained classifier for IoT sensing.
> - Compute raw sensor data rates and layer operation counts.
> - Decide between cloud, on-device and hybrid inference.
> - Estimate battery life from average power.
> - List TinyML constraints and model-selection criteria.
> - Quantise a weight to int8 and compute the error; explain QAT.
> - Apply magnitude pruning and structured pruning.
> - Explain knowledge distillation with soft targets and the combined loss.
> - Walk through the deployment pipeline: convert, flash, preprocess, invoke, postprocess.

---

## Running example: double-tap detection on a wearable


```mermaid
flowchart LR
  M["Measure<br/>3-axis acceleration"] --> P["Prepare input<br/>50 × 3 window"]
  P --> I["Run inference<br/>double / single / other"]
  I --> A["Act<br/>vibrate on double tap"]
```


Hardware: **PineTime** watch with a **Bosch BMA425** accelerometer. The question for always-on sensing: **how long can it run between charges?**

## Cloud and on-device inference

### Conventional programming vs ML

| Handwritten rule | Trained classifier |
|:--|:--|
| Count acceleration peaks; check height and spacing | Apply a model trained on **labelled motion windows** |
| Rules written by the programmer | Patterns learned from examples |

Same input (accelerometer window), same output (class). **Why ML?** Double taps vary in strength and spacing across users and wearing positions; training on labelled examples covers this variation.

### Raw data rates

| Sensor | Calculation | Rate |
|:--|:--|:--|
| 3-axis accelerometer | 100 samples/s × 3 axes × 2 B | **600 B/s** |
| Mono audio | 16 000 samples/s × 2 B | **32 kB/s** |
| Greyscale video | 320 × 240 × 10 fps × 1 B | **768 kB/s** |

1000 accelerometers × 600 B/s = **600 kB/s** of raw data to the cloud.

### Training vs inference


```mermaid
flowchart LR
  subgraph TR["Training (once, on a computer)"]
    direction LR
    LD["Labelled windows"] --> FIT["Fit model"] --> W[("Weights")]
  end
  subgraph INF["Inference (always, on the device)"]
    direction LR
    NW["New sensor window"] --> RUN["Apply model"] --> SC["Class scores"]
  end
  W --> RUN
```

- **Training**: labelled data → fit model → learn and save the **weights**.
- **Inference**: new sensor window → apply the trained model → class scores.

{: .example }
> A dense layer with weights 64 × 150 applied to a 150 × 1 input gives a 64 × 1 output: **64 × 150 = 9600** multiply–accumulate operations.

### Where should inference run?

| Placement | When it fits | What the device does |
|:--|:--|:--|
| **Cloud** | Model too large for the device (e.g. video analysis) | Send sensor data, wait for result |
| **On-device** | Must respond **offline** / low latency (e.g. voice control) | Respond on the device |
| **Local + event upload** | Watch responds locally, keeps a cloud log | Infer locally, send **selected detections** |

### Hardware scale

| Platform | Example | Working memory | Storage |
|:--|:--|:--|:--|
| Cloud | NVIDIA Rubin GPU | 288 GB HBM4 per GPU | 4 × 8 TB SSD per tray |
| Mobile | Google Pixel 11 Pro | 12 GB RAM | 256 GB |
| TinyML | Raspberry Pi Pico 2 W | **520 kB SRAM** | **4 MB flash** |

### Power at the edge

The primary constraint for battery IoT is **average device power** (sensing + inference + radio + idle).

{: .formula }
> $$ \text{Operating time (h)} \approx \frac{\text{usable battery energy (Wh)}}{\text{average power (W)}}, \qquad E_{\text{batt}} = V \times Q $$

{: .example }
> PineTime battery: 3.8 V × 170–180 mAh ≈ **0.65–0.68 Wh**. Firmware improvements (InfiniTime 1.13) took battery life from **3–5 days to over 10 days**, which means average power fell to about 0.66 Wh / 240 h ≈ **2.7 mW**.

{% include fig.html src="l19-battery.svg" caption="Battery life falls as 1 / average power; the firmware improvement moved the PineTime from ~4 to ~10 days." %}


## TinyML

**ML on small, low-power devices such as microcontrollers.**
- Design target for always-on sensing: **~1 mW average**; short active bursts may draw tens of mW.
- Coin cells or energy harvesting for long life; BLE for short, low-rate updates.
- Applications: **wake-word** detection (voice), **person detection** (camera), **gesture recognition** (accelerometer), predictive maintenance, healthcare, local calibration of solar-powered sensors.

### Choosing a model for an IoT device

| Requirement | What to check |
|:--|:--|
| Power budget | Average device power low enough for target battery life |
| Detection quality | Missed taps and false triggers on representative data |
| Timing | Response deadline and an inference budget (e.g. 50 ms) |
| Memory | Firmware + model fit in **flash**; working data fit in **RAM** |
| Runtime support | Supported operators and numeric format |

### Challenges

Power < 1 mW; RAM of **tens of kB**; compute < 100 MIPS; limited OS/library support; heterogeneous devices.
PineTime: **Nordic nRF52832**, **512 kB flash, 64 kB RAM**.

## Model compression

| Method | What changes | What to check |
|:--|:--|:--|
| **Quantisation** | Fewer bits per weight / value | Size, accuracy, latency |
| **Pruning** | Remove selected weights or groups | Runtime support for smaller or sparse model |
| **Knowledge distillation** | Smaller **student** trained on a **teacher's** outputs | Student accuracy and resources |

### Quantisation

Map 32-bit floats to 8-bit integer codes (symmetric example):
- $$ a $$ = largest absolute weight; range $$ [-a, +a] $$ maps to $$ [-127, 127] $$.
- **Scale** = gap between adjacent represented values = $$ a / 127 $$.
- **Zero point** = integer code for real 0 (0 here).

{: .formula }
> $$ q = \operatorname{round}\!\left(\frac{w}{\text{scale}}\right) + z, \qquad \hat{w} = (q - z)\times\text{scale} $$

{: .example }
> Scale 0.01, zero point 0, weight 0.063:
> 0.063 / 0.01 = 6.3 → round → **6** → 6 × 0.01 = **0.060**. Absolute error = **0.003**.
>
> 100 000 weights: **400 kB** in FP32 → **100 kB** in int8 (4×), before scale/metadata overhead.


{% include fig.html src="l19-quantisation.svg" caption="Left: quantisation rounds weights to a grid. Right: model size and accuracy in the 2026 wearable study." %}

**Quantisation-aware training (QAT):** if post-training int8 conversion hurts accuracy, train with **simulated int8 rounding and clipping** in the forward pass while keeping **full-precision weight updates**; then export the real int8 model for MCU kernels.

{: .example }
> **2026 wearable activity study** (Arduino Nano 33 BLE Sense Rev2):
>
> | Method | Size | Accuracy | Energy / inference |
> |:--|:--|:--|:--|
> | FP32 | 154.0 kB | 93.23% | 1.07 mJ |
> | INT8 QAT | 38.4 kB | 92.43% | ≈0.58 mJ |
> | Uniform INT4 | 19.6 kB | 87.97% | ≈0.45 mJ |
> | **Adaptive precision** (INT4 / mixed INT4–6 / INT8 by window complexity) | 28.1 kB | **92.77%** | **0.47 mJ** |
>
> Adaptive precision keeps accuracy close to FP32 while cutting energy.

### Pruning

- **Weight pruning**: set selected weights to zero.
- **Structured pruning**: remove a whole **neuron or channel** and its connections.

{: .example }
> **Magnitude threshold**: zero weights with $$ \lvert w \rvert < 0.05 $$.
>
> Before: 0.41, 0.02, −0.18, 0.01, −0.03, 0.29, 0.04, −0.36
> After: 0.41, **0**, −0.18, **0**, **0**, 0.29, **0**, −0.36
>
> 4 of 8 weights become zero, **but a dense array still has 8 positions**. Sparse storage omits zeros but must record the positions of the rest, and the runtime must support it.

**Structured pruning for MCUs:** removing one output neuron of a 3 × 4 dense layer → 2 × 4 = **8 weights** (from 12), and the next layer shrinks too. A smaller **dense** layer runs fewer operations on standard kernels. Keep it only if accuracy and **measured energy** meet targets.

### Knowledge distillation

Train a compact **student** to match a larger **teacher's class probabilities** (soft targets).

```mermaid
flowchart LR
  X["Input window"] --> TCH["Teacher<br/>large, frozen"] --> SOFT["Soft targets<br/>80 / 15 / 5 %"] --> DL["Distillation loss"]
  X --> STU["Student<br/>small, trained"] --> P["Student<br/>probabilities"]
  P --> DL
  P --> LL["Label loss"]
  Y["True label"] --> LL
  DL --> SUM["label loss + λ · distillation loss<br/>→ update student weights only"]
  LL --> SUM
```


| | Double tap | Single tap | Other |
|:--|:--|:--|:--|
| Hard label | 100% | 0% | 0% |
| Teacher soft target | 80% | 15% | 5% |

The soft target carries extra information: the teacher rates a single tap as **more plausible** than unrelated motion.

{: .formula }
> $$ w \leftarrow w - \eta\, \nabla\!\left(\mathcal{L}_{\text{label}} + \lambda\, \mathcal{L}_{\text{distill}}\right) $$
> - **Label loss**: student prediction vs true label.
> - **Distillation loss**: student vs teacher probabilities for the same input.
> - $$ \eta $$ = learning rate, $$ \lambda $$ = distillation weight. **Only student weights update.**

## Deploying a TinyML application


```mermaid
flowchart TB
  subgraph PC["Once, on a computer"]
    direction LR
    T["Train<br/>3 classes"] --> C["Compress + convert<br/>.tflite"] --> F["Build + flash<br/>firmware + model"]
  end
  subgraph MCU["Repeatedly, on the wearable"]
    direction LR
    R["Read sensor"] --> PP["Preprocess<br/>50 × 3"] --> INV["Invoke<br/>LiteRT Micro"] --> POST["Score ≥ 0.90?"] --> ACT["Vibrate"]
  end
  F --> R
```
<p class="figcap">Flash holds the firmware and model; RAM holds the current window and intermediate results.</p>

**Once, on a computer:** train (3 motion classes) → **compress and export** for the MCU → **flash** model + firmware.

**Repeatedly, in firmware:** read sensor → preprocess → run inference → postprocess → respond.

**Flash** stores the model and firmware; **RAM** holds the current input and intermediate results.

### Putting the model on the MCU

1. **Convert**: the **TensorFlow Lite converter** exports weights and operations to a **`.tflite`** file.
2. **Build and flash**: embed the model bytes (e.g. as a C array) in the firmware and write it to flash.
3. **Execute**: **LiteRT for Microcontrollers** (TensorFlow Lite Micro) reads the model and runs the operations.

Check **operator support**, **model size in flash**, and **working RAM**.

### Preparing input

Resample to **100 Hz**; a **0.5 s** window → 0.5 × 100 = **50 samples × 3 axes = 50 × 3** input. Repeat the **same preprocessing as training** and match the model's input **data type** (e.g. int8).

### Running inference (LiteRT Micro)

**Once at start-up:**
1. Create the **interpreter** with the model in flash.
2. **Allocate tensor memory** (the "tensor arena") in RAM for inputs, outputs and intermediates.

**For each 50 × 3 window:**

3. Fill the **input tensor**.
4. **Invoke** the model → three class scores.
5. Read the **output tensor** → double-tap score to firmware.

### Postprocess: scores to action

| Output (double / single / other) | Check | Action |
|:--|:--|:--|
| 0.93 / 0.05 / 0.02 | 0.93 ≥ 0.90 | **Vibrate** |
| 0.62 / 0.30 / 0.08 | 0.62 < 0.90 | Keep monitoring |

Tune the **threshold** on validation data to balance **missed taps vs false alerts**.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l19" %}

## Check yourself

<details markdown="block">
<summary>1. Quantise w = −0.237 with scale 0.02, zero point 0. Code and error?</summary>

−0.237 / 0.02 = −11.85 → −12 → −0.240. Error 0.003.
</details>

<details markdown="block">
<summary>2. Why might unstructured pruning not speed up an MCU model?</summary>

Zeros stay in a dense array, so standard dense kernels still multiply them. Gains need sparse storage and kernels that the runtime supports. Structured pruning makes the layer genuinely smaller.
</details>

<details markdown="block">
<summary>3. A 0.5 Wh battery and a 2 mW average draw. Operating time?</summary>

0.5 / 0.002 = 250 h ≈ 10.4 days.
</details>

<details markdown="block">
<summary>4. What goes in flash and what in RAM?</summary>

Flash: firmware and model weights/graph. RAM: the tensor arena (input window, intermediate activations, outputs).
</details>
