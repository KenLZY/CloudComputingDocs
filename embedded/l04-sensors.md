---
layout: default
title: "L4 · Sensors"
parent: Embedded Systems
nav_order: 3
---

# L4 · Sensors
{: .no_toc }

What a sensor is, how real sensors deviate from ideal ones, and how an IMU's accelerometer and gyroscope are fused.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Define a sensor as a transducer and list the properties of an ideal sensor.
> - Recognise non-linearity, saturation, drift, hysteresis, cross-sensitivity and noise.
> - Distinguish precision from accuracy; define full-scale range and sensitivity.
> - Explain how MEMS accelerometers, gyroscopes and magnetometers work.
> - Predict how gyroscope bias and noise affect an integrated angle.
> - Explain why a complementary filter fuses gyro and accelerometer data.

---

## What is a sensor?

A sensor turns a **physical parameter** into a **signal**:


```mermaid
flowchart LR
  P["Physical world<br/>pressure, motion, light"] --> T["Transducer<br/>one domain → another"]
  T --> E["Interface electronics<br/>amplify, filter, ADC"]
  E --> O["Output signal<br/>to the MCU"]
```


A **transducer** is a device in which a change in one physical domain produces a corresponding change in another (e.g. pressure → voltage). Human skin is a natural example: it discriminates pressure and temperature.

**An ideal sensor:**
1. has a **linear** transfer function to the measured quantity,
2. is **insensitive to any other property**, and
3. does **not influence** the property it measures.

## Real sensors

| Effect | What happens |
|:--|:--|
| **Non-linearity** | Output is not a straight-line function of input |
| **Saturation** | Output stops increasing beyond the full-scale range |
| **Drift** | The transfer curve shifts over time (Day 1 vs 1 year later) |
| **Hysteresis** | Output depends on whether the input is rising or falling |
| **Cross-sensitivity** | Output affected by other factors, e.g. a pressure sensor reading differently at 20 °C and 30 °C |
| **Noise** | Unknown, unwanted deviation of the signal |

{% include fig.html src="l04-nonideal.svg" caption="Three ways a real sensor departs from the ideal straight line." %}


Types of noise:
- **Additive**, e.g. **white noise** (equal intensity at all frequencies) and **AWGN** (additive white Gaussian noise).
- **Multiplicative**, e.g. speckle noise in radar images.
- **Quantisation noise** from converting a continuous value to discrete levels.

### Key metrics

- **Full-scale range**: the input range before saturation.
- **Sensitivity**: slope of output vs input.
- **Precision**: how close repeated outputs are to **each other** (related to resolution).
- **Accuracy**: how close the **average** output is to the **true** value.

{: .key }
> Precise but inaccurate = tight cluster away from the bullseye (a bias). Accurate but imprecise = scattered around the bullseye (noise).

{% include fig.html src="l04-precision-accuracy.svg" caption="Precision is the spread of the readings; accuracy is how close their average is to the bullseye." %}


### Calibration

Compare the sensor's output against a standard of known accuracy, then use the result to adjust. Done in metrology labs, at the factory, or on site (e.g. personalisation).

## IMU (inertial measurement unit)

| Sensor | Measures | Unit |
|:--|:--|:--|
| Accelerometer | Linear acceleration $$ a $$ | m/s² |
| Gyroscope | Angular velocity $$ \omega $$ | °/s |
| Magnetometer | Magnetic field strength $$ m $$ | µT |

Acc + gyro (3 axes each) = 6-DoF IMU; adding a 3-axis magnetometer gives **9-DoF**. Uses: phones, VR headsets, drones, the PowerUp paper plane.

### Orientation vocabulary (VR example)

6 DoF = position $$ (x, y, z) $$ + rotation as Euler angles:
- **Yaw**: shaking the head "no".
- **Pitch**: nodding "yes".
- **Roll**: head bobble (tilting ear to shoulder).

### Accelerometer

- At rest it reads the **gravity vector pointing up**, magnitude 9.81 m/s² = 1 g (noisy). In motion it reads gravity plus external forces.
- Model: a **proof mass on a spring**. Acceleration displaces the mass; displacement is what is measured.
- **MEMS** (micro-electro-mechanical systems) accelerometers measure displacement as a **change in capacitance** between comb fingers ($$ C \propto \epsilon A / d $$).

### Gyroscope

- Based on the **Coriolis effect**: a mass moving with velocity $$ v_x $$ in a frame rotating at $$ \omega $$ feels a fictitious force $$ F(\omega, v_x) $$ perpendicular to both (right-hand rule).
- A MEMS gyro vibrates a mass and measures the Coriolis force the same way an accelerometer measures displacement, then estimates $$ \omega $$.

### Magnetometer

- Measures the Earth's magnetic field along 3 orthogonal axes (via the **Hall effect** in MEMS parts) → a heading reference.
- The field direction depends on latitude and longitude, and is **distorted by metal and electronics** nearby.

## Sources of error: integrating a gyro

To get an angle from angular velocity, integrate from a known initial angle:

$$ \theta(t) = \theta_0 + \int_0^t \omega(\tau)\, d\tau \approx \theta_{t-1} + \tilde{\omega}\,\Delta t $$

| Case | Effect on integrated angle |
|:--|:--|
| No noise, no bias | Matches ground truth |
| Noise, no bias | Small random wander (a random walk) around the truth |
| **Bias**, no noise | **Linear drift**: error grows as bias × time |

{: .example }
> **HW1 Q4 style.** The device actually rotates at 36 °/s; the gyro has a bias of +10 °/s.
>
> Measured rate = 46 °/s. After 5 s, true angle = 180°, integrated angle = 230° → **50° drift**. The angle-vs-time plot is a line of slope 46 °/s above the true line of slope 36 °/s; the gap grows by 10° every second. When the device stops (true rate 0), the estimate keeps rising at 10 °/s.

{% include fig.html src="l04-gyro-drift.svg" caption="HW1 Q4 numbers: a constant +10 °/s bias integrates into a steadily growing angle error." %}


## Error mitigation

1. **Average repeated measurements**: law of large numbers; works well for Gaussian noise. Technically a **low-pass filter** that smooths the signal. Does not remove bias.
2. **Sensor fusion**: combine sensors whose errors are complementary.

## Sensor fusion: orientation tracking in "Flatland"

Track a single angle $$ \theta $$ in 2-D with 1 gyro and a 2-axis accelerometer.

**Gyro only** — integrate:

$$ \theta^{(t)}_{\text{gyro}} = \theta^{(t-1)} + \tilde{\omega}\,\Delta t $$

($$ \Delta t $$ from the microcontroller's clock). Smooth, but **drifts**.

**Accelerometer only** — assume only gravity acts, so the angle comes from the direction of the measured gravity vector:

$$ \theta_{\text{acc}} = \operatorname{atan2}(\tilde{a}_x, \tilde{a}_y) $$

**No drift** (gravity always points the same way) but **noisy**, and wrong while the device accelerates.

**Complementary filter** — the errors are complementary, so high-pass the gyro (remove its slow drift) and low-pass the accelerometer (remove its fast noise). In practice this is a linear interpolation:

$$ \theta^{(t)} = \alpha\left(\theta^{(t-1)} + \tilde{\omega}\,\Delta t\right) + (1-\alpha)\,\theta_{\text{acc}}, \qquad 0 < \alpha < 1 $$

With $$ \alpha $$ close to 1 (e.g. 0.98), the gyro dominates short-term changes and the accelerometer slowly pulls the estimate back, so the result has **no drift and little noise**.

{% include fig.html src="l04-complementary.svg" caption="Gyro alone drifts, accelerometer alone is noisy; the complementary filter tracks the truth." %}


---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l04" %}

## Check yourself

<details markdown="block">
<summary>1. A sensor gives 10.21, 10.20, 10.22 for a true value of 9.00. Is it precise? Accurate?</summary>

Precise (readings agree closely) but not accurate (mean is 1.21 off). It needs calibration to remove the bias.
</details>

<details markdown="block">
<summary>2. Why does averaging not fix gyro drift?</summary>

Drift comes from bias, a constant offset. Averaging reduces zero-mean noise but a constant offset survives averaging, and integration turns it into a linearly growing error.
</details>

<details markdown="block">
<summary>3. In a complementary filter, which sensor is high-passed and why?</summary>

The gyroscope: its error is low-frequency (drift), so a high-pass removes it while keeping fast, accurate changes. The accelerometer is low-passed because its error is high-frequency noise.
</details>

<details markdown="block">
<summary>4. Why might a magnetometer heading be wrong indoors?</summary>

Metal structures and electronics distort the local magnetic field.
</details>
