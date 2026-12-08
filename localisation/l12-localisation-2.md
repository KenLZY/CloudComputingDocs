---
layout: default
title: "L12 · Localisation II"
parent: Localisation
nav_order: 2
---

# L12 · Localisation II
{: .no_toc }

Angle of arrival and triangulation, dead reckoning with particle filters, and statistical localisation: least squares, likelihood and maximum likelihood.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain how an antenna array turns a path difference into a phase difference.
> - Build an array steering vector and estimate AoA by beamforming power.
> - Distinguish triangulation by intersection vs resection.
> - Explain dead reckoning and how a particle filter fuses it with wireless measurements.
> - Write measurement models for range, ToF, RSSI, AoA and TDoA.
> - Solve a localisation problem by least squares.
> - Calibrate a noise model, compute a Gaussian likelihood, and show that Gaussian ML = weighted least squares.

---

## Angulation

**Idea:** localise from **angles** (bearings) only; no distances. Known anchors provide reference points and scale. Two non-parallel bearing rays meet at one point.

### How do we get angles?

- **Directional antennas / sectors**: which coverage sector contains the device?
- **Antenna arrays**: compare the **phases** at several antennas, like two ears judging the direction of a sound.

### Angle of arrival (AoA)

- **Far field**: the source is far, so wavefronts arriving at the array are **parallel**.
- **Broadside**: the direction perpendicular to the array.
- For a wave from angle $$ \alpha $$ (from broadside) hitting a uniform linear array with spacing $$ d $$, each next antenna has an **extra path** of $$ d \sin\alpha $$.


{% include fig.html src="l12-aoa-geometry.svg" caption="A far-field wave reaches each antenna d·sin α later than its neighbour." %}

An extra path produces a **phase shift**:

$$ \phi = \frac{2\pi}{\lambda}\, d \sin\alpha $$

### Array steering vector

The steering vector models the ideal relative channel responses for a candidate angle $$ \alpha $$, with antenna 0 as the reference:

$$ \mathbf{a}(\alpha) = \begin{bmatrix} 1 & e^{-j\phi} & e^{-j2\phi} & \cdots & e^{-j(M-1)\phi} \end{bmatrix}^T $$

where $$ M $$ = number of antennas, $$ \phi $$ = phase change between adjacent antennas, $$ j $$ = imaginary unit. Every entry has **magnitude 1**; only the phase changes.

{: .example }
> **Four antennas, extra path λ/4 per antenna** ($$ \phi = 90^\circ $$):
>
> | Antenna m | Extra path | Phase | Entry |
> |:--|:--|:--|:--|
> | 0 | 0 | 0° | 1 |
> | 1 | λ/4 | −90° | −j |
> | 2 | λ/2 | −180° | −1 |
> | 3 | 3λ/4 | −270° | j |

### Beamforming to estimate AoA

Weight each antenna's signal by a coefficient $$ z_m $$ and add. For received signal $$ \mathbf{y} = \mathbf{a}(\alpha_{\text{true}})\,u + \mathbf{n} $$ (u = input, n = noise):

$$ P(\theta) = \left\lvert \mathbf{z}(\theta)^H \mathbf{y} \right\rvert^2 $$

1. Make an **angle grid** (0°, 15°, 30°, …).
2. For each test angle, choose $$ \mathbf{z} = \mathbf{a}(\theta) $$ (e.g. the 30° trial uses $$ z = [1, -j, -1, j] $$).
3. **Evaluate output power**; the angle with the **largest power** is the AoA estimate. The weights undo the phase steps so the copies add coherently.

{% include fig.html src="l12-beamforming.svg" caption="Scanning the test angle: the weights line up with the true direction and the power peaks there." %}


### Triangulation

| | **Intersection** | **Resection** |
|:--|:--|:--|
| Goal | Locate a **landmark** | Find **your own** position |
| Known | Observers A, B | Landmarks A, B |
| Unknown | Landmark P | Observer P |
| Measure | Bearings **from A and B** to P | Bearings **from P** toward A and B |
| Solve | Where the two bearing lines from A and B meet | The two bearing equations for (x, y) |

For a bearing $$ \theta $$ from point $$ (x_A, y_A) $$, the line is $$ y - y_A = \tan\theta\,(x - x_A) $$. Two such lines → solve for $$ (x, y) $$.

{: .example }
> **Two-landmark problem.** Substitute the known landmark coordinates and the two measured bearings into the two line equations and equate. If the geometry is symmetric (landmarks mirror each other and the bearings are equal and opposite), $$ x $$ must be the midpoint, which is a quick check.

**Bluetooth 5.1 direction finding:** **AoA** (the receiver has the antenna array) and **AoD** (angle of departure: the transmitter has the array).

## Dead reckoning

Start from a **known position** and use **motion** to fill gaps until the next fix. Examples: navigating without GPS; estimating walking distance with a step counter.

Motion is measured by an **IMU** (see [L4](../embedded/l04-sensors)): accelerometer (m/s²), gyroscope (°/s), magnetometer (µT). Errors accumulate, so dead reckoning **drifts**.

### Sensor fusion: particle filter (Monte Carlo localisation)

```mermaid
flowchart LR
  I["Scatter particles<br/>over possible positions"] --> MV["Move every particle<br/>by measured motion + noise"]
  MV --> W["Weight by sensor match<br/>drop impossible ones"]
  W --> RS["Resample:<br/>keep likely particles"]
  RS --> C{"Converged?"}
  C -- "no" --> MV
  C -- "yes" --> E["Position estimate"]
```


Combine wireless localisation with dead reckoning:

1. **Scatter particles** over possible positions.
2. **Move** every particle by the measured motion (plus noise).
3. **Weight / remove** particles that disagree with sensor data (e.g. walk through walls, or don't match measured ranges).
4. **Resample** and repeat until the particles **converge**.

(MathWorks Gazebo + MATLAB example: spread out initially, clustered after ~8 updates, converged after ~60.)

## Statistical localisation

### Measurement models

A **measurement model** $$ h_i(\mathbf{p}) $$ predicts what sensor $$ i $$ should read if the device were at $$ \mathbf{p} $$. Compare it with the actual measurement to judge candidate positions.

**Why noise?** The receiver may detect a reflected path (e.g. 5 m via a wall instead of a 4 m direct path → +1 m error), and repeated measurements vary even when nothing moves.

| Sensor | Model $$ h_i(\mathbf{p}) $$ | Notes |
|:--|:--|:--|
| **Range** | $$ d_i(\mathbf{p}) = \lVert \mathbf{p} - \mathbf{s}_i \rVert $$ | Anchor $$ \mathbf{s}_i $$, same map frame |
| **ToF** one-way | $$ d_i(\mathbf{p}) / c $$ | Needs synchronised clocks; $$ c \approx 3\times10^8 $$ m/s |
| **ToF** round trip (corrected) | $$ 2 d_i(\mathbf{p}) / c $$ | Subtract the known reply delay |
| **RSSI** (dBm) | $$ P_0 - 10\,\eta \log_{10}\!\big(d_i(\mathbf{p})/d_0\big) $$ | $$ P_0 $$ = RSSI at reference distance $$ d_0 $$; $$ \eta $$ = path-loss exponent |
| **AoA** | $$ \operatorname{atan2}(y - y_i,\ x - x_i) $$ | Bearing from anchor to device |
| **TDoA** | $$ \big(d_i(\mathbf{p}) - d_j(\mathbf{p})\big) / c $$ | Positive = later at i; receivers synchronised; 3 m ≈ 10 ns |

### Residuals

$$ r_i(\mathbf{p}) = z_i - h_i(\mathbf{p}) $$

{: .example }
> Measured A–P range 4.2 m. A candidate 4 m from A has residual **+0.2 m**; a candidate 6 m from A has residual **−1.8 m**. The first fits better.

### Least squares fitting

When the noise distribution is **unknown**, minimise the sum of squared residuals over the feasible area $$ \Omega $$:

$$ \hat{\mathbf{p}}_{\text{LS}} = \arg\min_{\mathbf{p} \in \Omega}\ E(\mathbf{p}), \qquad E(\mathbf{p}) = \sum_i \big(z_i - d_i(\mathbf{p})\big)^2 $$

{: .example }
> Anchors A, B, C; measured ranges **5.2, 4.9, 5.1 m**.
>
> | Test point | Predicted A, B, C | $$ E(\mathbf{p}) $$ (m²) |
> |:--|:--|:--|
> | (3, 4) | 5.0, 5.0, 5.0 | 0.04 + 0.01 + 0.01 = **0.06** |
> | (3, 0) | 3.0, 3.0, 9.0 | 4.84 + 3.61 + 15.21 = **23.66** |
>
> (3, 4) fits much better.

**Solvers:**
- **Grid search**: evaluate $$ E $$ at many map points, pick the smallest.
- **Gradient descent**: small steps in the direction that reduces $$ E $$ fastest.
- **Gauss–Newton / Levenberg–Marquardt**: linearise the ranges locally, compute a correction, repeat. On the example: (2, 3) → (3.003, 4.033) → (3.251, 3.991), with E: 3.52 → 0.063 → 0.013.

| LS strengths | LS limits |
|:--|:--|
| Fits without specifying a noise distribution | Weights every residual **equally**, even if sensor precision differs |
| Standard numerical solvers | Ignores a known distribution's shape. **Weighted LS** can use variance information |

### Using a known noise distribution

Same +0.4 m residual from two sensors: sensor A (90% of errors within ±0.1 m) and sensor B (±0.6 m). The residual is **implausible** for A but **normal** for B, so the precise sensor should have more influence.

### Noise calibration

Hold the device at a **known reference position**, repeat the measurement $$ K $$ times, and record errors.

{: .example }
> K = 20 errors in bins of width Δ = 0.2 m:
>
> | Bin centre (m) | −0.3 | −0.1 | 0.1 | 0.3 | 0.5 |
> |:--|:--|:--|:--|:--|:--|
> | Count | 1 | 4 | 10 | 4 | 1 |
> | Density = count / (KΔ) (1/m) | 0.25 | 1.00 | 2.50 | 1.00 | 0.25 |
>
> Mean error (**bias**) = +0.10 m; standard deviation = 0.19 m. **Subtract the bias** before using a zero-mean model. If the histogram is roughly bell-shaped, fit a Gaussian; otherwise keep the histogram density. Validate on fresh data under the same conditions.

### Gaussian noise model

A zero-mean Gaussian is a common model for small random errors (many small independent disturbances add up to roughly Gaussian, by the central limit theorem). A persistent reflection **bias** shifts the mean and must be modelled separately.

$$ f_i(n) = \frac{1}{\sqrt{2\pi}\,\sigma_i} \exp\!\left(-\frac{n^2}{2\sigma_i^2}\right) $$

Units: m⁻¹ (density); its **area** over an interval is a probability. For $$ \sigma = 0.5 $$ m the peak is $$ 1/(\sqrt{2\pi}\cdot 0.5) \approx 0.80 $$ m⁻¹.

### Likelihood

The **likelihood** of a candidate position = the noise PDF evaluated at its residual:

$$ L_i(\mathbf{p}) = f_i\big(z_i - h_i(\mathbf{p})\big) $$

{: .example }
> Measured 4.2 m, σ = 0.5 m. Candidate 4.0 m away: residual 0.2, $$ L = 0.798\,e^{-0.08} \approx 0.74 $$ m⁻¹. Candidate 6.0 m away: residual −1.8, $$ L = 0.798\,e^{-6.48} \approx 0.0012 $$ m⁻¹.

**Joint likelihood** (independent errors) = product:


{% include fig.html src="l12-likelihood.svg" caption="The same 4.2 m measurement makes a candidate 4.0 m away far more likely than one 6.0 m away." %}

$$ L(\mathbf{p}) = \prod_i L_i(\mathbf{p}) $$

| Candidate | Sensor 1 | Sensor 2 | Joint | NLL = −ln L |
|:--|:--|:--|:--|:--|
| p₁ | 0.8 | 0.6 | 0.48 | 0.734 |
| p₂ | 0.5 | 0.7 | 0.35 | 1.050 |

**Negative log-likelihood (NLL)** turns products into sums and avoids numerical underflow. Larger likelihood ↔ smaller NLL.

### Maximum likelihood (ML)

$$ \hat{\mathbf{p}}_{\text{ML}} = \arg\max_{\mathbf{p}} L(\mathbf{p}) = \arg\min_{\mathbf{p}} \big(-\ln L(\mathbf{p})\big) $$

### Gaussian ML = weighted least squares

With independent zero-mean Gaussian errors and known fixed $$ \sigma_i $$:

$$ -\ln L(\mathbf{p}) = \sum_i \ln\!\big(\sqrt{2\pi}\,\sigma_i\big) + \frac{1}{2}\sum_i \left(\frac{z_i - h_i(\mathbf{p})}{\sigma_i}\right)^2 $$

The first term is constant and the factor ½ doesn't change the minimiser, so

{: .formula }
> $$ \hat{\mathbf{p}}_{\text{ML}} = \arg\min_{\mathbf{p}} J(\mathbf{p}), \qquad J(\mathbf{p}) = \sum_i \left(\frac{z_i - h_i(\mathbf{p})}{\sigma_i}\right)^2 $$
> This is **weighted least squares** with weights $$ 1/\sigma_i^2 $$. Equal variances → ordinary least squares.

{% include fig.html src="l12-wls-map.svg" caption="Weighted cost J over the room for the three-anchor example (anchors A, B, C)." %}


{: .example }
> **HW3 Q4 style.** Same ranges as before, now with σ: A–P 5.2 (σ 0.2), B–P 4.9 (σ 0.5), C–P 5.1 (σ 0.3). Test point with model ranges 5.0, 5.0, 5.0:
>
> | | A–P | B–P | C–P |
> |:--|:--|:--|:--|
> | Residual (m) | 0.2 | −0.1 | 0.1 |
> | Residual / σ | 1 | −0.2 | 1/3 |
> | Squared | 1 | 0.04 | 0.111 |
>
> $$ J = 1.151 $$. The precise A–P link dominates. If $$ \sigma_A $$ were **increased**, its weight would drop and the estimate would shift toward satisfying B and C. A grid search over 0–6 × 0–9 m in 0.05 m steps (21,901 points) finds the minimum. (If the anchors are at A = (0, 0), B = (6, 0), C = (3, 9), which matches the slide's predicted ranges, the weighted minimum is about (3.35, 3.95) with J ≈ 0.11, versus (3.25, 4.00) for unweighted LS.)

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l12" %}

## Check yourself

<details markdown="block">
<summary>1. Adjacent antenna phase step is 180°. What steering vector entries (4 antennas)?</summary>

1, −1, 1, −1.
</details>

<details markdown="block">
<summary>2. Why prefer NLL over the likelihood product numerically?</summary>

A product of many small densities underflows to zero in floating point. A sum of logs stays well scaled, and the minimiser is the same.
</details>

<details markdown="block">
<summary>3. When does ordinary LS give the same answer as ML?</summary>

When errors are independent zero-mean Gaussian with equal variance.
</details>

<details markdown="block">
<summary>4. In a particle filter, what removes particles?</summary>

Particles that conflict with the map (e.g. inside walls) or have low likelihood under the latest measurements get low weight and are dropped at resampling.
</details>
