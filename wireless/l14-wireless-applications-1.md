---
layout: default
title: "L14 · Wireless Applications I (Radar)"
parent: Wireless Sensing
nav_order: 1
---

# L14 · Wireless Applications I: Radar
{: .no_toc }

Sensing targets that carry no radio: radar configurations, range from time of flight, Doppler from phase slope, FMCW, range–velocity maps and resolution.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Distinguish device localisation from wireless sensing.
> - Compare monostatic and bistatic radar.
> - Map echo observations to target parameters (delay → range, Doppler → velocity, phase across antennas → angle).
> - Compare pulse, phase-coded and chirp waveforms.
> - Compute range from round-trip ToF, and velocity from Doppler shift.
> - Estimate Doppler as the slope of relative phase, including phase unwrapping and line fitting.
> - Explain micro-Doppler, FMCW beat frequency, range–velocity maps and target detection.
> - Compute range and velocity resolution.

---

## Localisation vs sensing

| Device localisation | Wireless sensing |
|:--|:--|
| A **connected**, known device | An **unknown / unconnected** target |
| Estimate its position | Detect **presence**, estimate position |

**Why now?** Drone detection (war in Ukraine, wide-area observation), airport safety (Gatwick 2018, ~1000 disrupted flights), infrastructure protection (2025 drone impact on the Chornobyl shelter).

Wireless sensing works through **radio reflections**: an anchor transmits, the target reflects, and the **echo** (a returned copy of the transmitted signal) is analysed.

## Radar

**Ra**dio **D**etection **A**nd **R**anging: wireless sensing through radio echoes. Military (aircraft surveillance) and civilian (automotive collision avoidance) uses. Stealth aircraft like the F-117A reduce their radar return.

### Radar system

A **shared radio source** feeds the transmit chain and is also the reference the receiver compares the echo against.

```mermaid
flowchart TB
  SRC["Radio source"] --> TXC["Transmit chain:<br/>form waveform, amplify"]
  TXC --> TXA["Tx antenna"]
  TXA -. "radio wave" .-> TGT(("Target"))
  TGT -. "echo" .-> RXA["Rx antenna"]
  RXA --> RXC["Receive chain:<br/>amplify, compare with source"]
  SRC -- "reference copy" --> RXC
  RXC --> DSP["Digital processing:<br/>range, velocity, angle"]
```


### Configurations

{% include fig.html src="l14-mono-bistatic.svg" caption="Monostatic shares one site; bistatic separates transmitter and receiver." %}


| | Monostatic | Bistatic |
|:--|:--|:--|
| Placement | Tx and Rx at **one site** | Tx and Rx at **separate sites** |
| Advantage | Shared timing and signal reference | Flexible placement and viewing directions |
| Challenge | **Leakage** from transmitter into receiver | **Synchronisation** errors between sites |

### What the echo tells you

| Echo observation | Target parameter |
|:--|:--|
| Time delay | **Range** |
| Frequency shift (Doppler) | **Relative velocity** |
| Relative phase across antennas | **Arrival angle** |

## Range from time of flight

Measure the round-trip ToF $$ \tau $$. For monostatic radar the signal travels **to the target and back**:

{: .formula }
> $$ 2R = c\,\tau \quad\Rightarrow\quad R = \frac{c\,\tau}{2} $$

### Waveforms

| Waveform | Description | Advantage | Limitation |
|:--|:--|:--|:--|
| **Short pulse** | Short burst of radio waves | Simple arrival timing | Less energy at the same peak power |
| **Phase-coded pulse** | Long pulse with parts flipped in a known pattern | More energy; fine timing after code matching | Lower correlation peak for **fast** targets |
| **Chirp** | Frequency rises with time | Fine range separation from a wide sweep | Motion can affect apparent delay |

**Delay estimation**: cross-correlate the received signal with the known transmit pattern; the **first peak above threshold** is the echo (as in [UWB](../localisation/l13-localisation-applications)).

## Doppler shift

Relative motion changes the echo frequency: $$ f_D = f_{\text{echo}} - f_{\text{tx}} $$.

{: .formula }
> **Monostatic**: $$ f_D = \dfrac{2 v}{\lambda} $$, where $$ v $$ = relative velocity toward the radar.
>
> **Bistatic**: $$ f_D = \dfrac{v_{\text{Tx}} + v_{\text{Rx}}}{\lambda} $$, the sum of the velocity components toward the transmitter and toward the receiver.
>
> Doppler is proportional to the **total** radial velocity. Approaching → positive.

### Relative phase

The echo is a delayed, scaled copy of the transmit wave:

$$ s_{\text{tx}}(t) = A\cos(2\pi f t), \qquad s_{\text{rx}}(t) = B\cos\!\big(2\pi (f + f_D) t + \phi_0\big) $$

$$ \phi_0 $$ = initial relative phase from travel time and fixed shifts from reflection and processing. The **relative phase** at time $$ t $$ after the first observation is

$$ \Delta\phi(t) = \phi_0 + 2\pi f_D\, t $$

so **the slope of relative phase vs time is $$ 2\pi f_D $$** (rad/s).

### Doppler measurement pipeline

Transmit pulses → find each echo by **cross-correlation** → measure **relative phase** of each echo → **fit the phase slope** → Doppler shift → relative velocity.


{% include fig.html src="l14-doppler-phase.svg" caption="Doppler is the slope of the unwrapped relative phase: 1.57 rad/ms ≈ 250 Hz." %}

### Phase unwrapping

Phase is only measured **within one cycle** (0 to 2π), so the readings wrap around. **Count the completed turns** across successive observations before fitting; successive observations reveal the progression.

### Fitting the phase slope

With $$ N $$ observations $$ (t_n, \phi_n) $$, fit the line $$ \phi = \phi_0 + 2\pi f_D\, t $$ that **minimises the total squared phase error** (least squares). Using several observations reduces noise.

$$ \hat{f}_D = \frac{1}{2\pi}\cdot\frac{\sum_n (t_n - \bar{t})(\phi_n - \bar{\phi})}{\sum_n (t_n - \bar{t})^2} $$

### Velocity from Doppler

$$ v = \frac{\lambda\, f_D}{2} \quad (\text{monostatic}) $$

{: .example }
> 250 Hz Doppler at 24 GHz (λ = 1.25 cm): $$ v = 0.0125 \times 250 / 2 \approx 1.56 $$ m/s toward the radar. The phase rises by $$ 2\pi \times 250 \approx 1571 $$ rad/s, i.e. 1.57 rad per ms.

### Micro-Doppler

Different parts of one target move at different speeds (a walking person's torso vs legs vs arms). A **spectrogram** (Doppler power over time) shows the mean body motion plus oscillating **micro-Doppler** traces from the limbs, which are useful for classifying activities.

## Radar operation modes

| Mode | Transmission |
|:--|:--|
| **Pulsed** | Bursts |
| **Single-frequency CW** (continuous wave) | Continuous tone: velocity only, no range |
| **FMCW** (frequency-modulated CW) | Repeated **frequency sweeps (chirps)** |

### Why FMCW?

| Pulse ToF | FMCW |
|:--|:--|
| Shift the wideband echo down, **sample fast** (wide bandwidth), match the waveform digitally | **Mix the echo with the transmit chirp** in analog **before** sampling → narrow-bandwidth beat signal → **slower sampling** |

FMCW gets the same range resolution with a much **lower ADC rate**, by sweeping over a longer time.

### Beat frequency

The transmit frequency rises linearly: $$ f(t) = f_0 + S t $$, with slope $$ S $$ (Hz/s). An echo from a **stationary** target is the same chirp delayed by $$ \tau $$, so at any instant the frequency gap is

$$ f_b = S\,\tau = S\cdot\frac{2R}{c} \quad\Rightarrow\quad R = \frac{c\, f_b}{2S} $$

A **moving** target also adds Doppler, so the measured beat contains **both** delay and Doppler. For an upward sweep and an approaching target (positive Doppler), the echo is raised and the gap shrinks:

{% include fig.html src="l14-fmcw.svg" caption="Left: echo delay shows up as a beat frequency. Right: Doppler shifts the echo too." %}


$$ f_b = S\tau - f_D $$

**Separate them with repeated chirps**: estimate Doppler from the **phase change across chirps**, then correct the beat frequency to get the delay and range.

## Range–velocity map

Process many chirps into a 2-D map with **range** on one axis and **relative velocity** on the other; colour = echo power in **dB**.
- Near zero velocity: **stationary** returns (walls, furniture, a parked car).
- Non-zero: **moving** targets.
- Targets at the **same range** but **different velocities** are separated (B and C in the slide example).

{% include fig.html src="l14-range-velocity.svg" caption="Illustrative range–velocity map with one stationary and two moving targets." %}


Example map: A at ~2 m, ~0 m/s (stationary); B at ~4.2 m, +0.6 m/s (moving). Position also needs the **angle**.

### Angle of arrival

- **Beam scanning**: steer beams in several directions; the strongest echo response gives the direction.
- **Beamforming AoA** (as in [L12](../localisation/l12-localisation-2#beamforming-to-estimate-aoa)): weight and sum antenna echoes for each test angle; pick the angle with the largest power.

### Target detection pipeline


```mermaid
flowchart LR
  E["Repeated echo<br/>samples"] --> RV["Range–velocity<br/>map"]
  RV --> PK["Local peaks<br/>above threshold"]
  PK --> AOA["AoA for each<br/>candidate"]
  AOA --> POS["Position from<br/>range + angle"]
```


- **Local maximum**: stronger than neighbouring cells. **Threshold**: minimum accepted power.
- **False detection**: accepted noise or clutter. **Missed detection**: rejected target echo.

## Radar resolution

**Resolution** = ability to separate two nearby targets. **Accuracy** = closeness of one estimate to its true value.

**Observation time** $$ T_{\text{obs}} $$ = time from the first to the last echo observation (pulses spaced by the pulse interval).

{: .formula }
> | Quantity | Resolution |
> |:--|:--|
> | Delay | $$ \Delta\tau = 1/B $$ |
> | Doppler | $$ \Delta f_D = 1/T_{\text{obs}} $$ |
> | **Range** | $$ \Delta R = \dfrac{c}{2B} $$ |
> | **Velocity** | $$ \Delta v = \dfrac{\lambda}{2\,T_{\text{obs}}} $$ |
>
> **Bandwidth** sets range resolution; **observation time** sets velocity resolution.

{: .example }
> B = 4 GHz (77 GHz automotive radar) → ΔR = 3×10⁸ / 8×10⁹ ≈ 3.75 cm.
> B = 150 MHz → ΔR = 1 m.
> λ = 3.9 mm, T_obs = 10 ms → Δv ≈ 0.195 m/s.

Different tasks need different scales: military ground surveillance (metres over km) vs nearby obstacle sensing (cm); road traffic monitoring vs indoor people tracking.

### Limitations

- **Weak echoes and blockage**: distance, reflectivity, obstacles.
- **Clutter and detection errors**: unwanted returns from terrain and buildings.
- **Partial motion**: one Doppler gives only **one (radial) velocity component**.
- **Coverage and deployment**: many sites, hardware and maintenance.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l14" %}

## Check yourself

<details markdown="block">
<summary>1. Echo delay 200 ns. Range?</summary>

R = cτ/2 = 3×10⁸ × 200×10⁻⁹ / 2 = 30 m.
</details>

<details markdown="block">
<summary>2. A target moves perpendicular to the radar line of sight. Doppler?</summary>

About zero. Doppler measures only the radial component.
</details>

<details markdown="block">
<summary>3. Why unwrap phase before fitting?</summary>

Measured phase resets every 2π. Without counting full turns the phase-vs-time line has jumps and the fitted slope (Doppler) would be wrong.
</details>

<details markdown="block">
<summary>4. To halve velocity resolution, what do you change?</summary>

Double the observation time (more chirps or pulses).
</details>
