---
layout: default
title: "L11 · Localisation I"
parent: Localisation
nav_order: 1
---

# L11 · Localisation I
{: .no_toc }

Identity and fingerprinting, entropy as a measure of location uncertainty, and lateration from RSSI, time of flight and TDoA.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - List localisation applications and sensing modalities.
> - Distinguish device-based from network-based localisation.
> - Explain identity-based localisation and fingerprinting, with pros and cons.
> - Compute the entropy of a location estimate and the information gained from a measurement.
> - Set up lateration as an estimation problem with noisy ranges.
> - Explain RSSI ranging and its two main problems.
> - Explain ToF ranging, why GPS needs 4 satellites, and Wi-Fi RTT.
> - Derive the TDoA hyperbola and pick the correct branch.

---

## What is localisation?

**Wireless positioning (localisation)**: obtaining a person's or object's location using wireless signals.

Applications: outdoor/indoor navigation, location-based services (tagging, reminders, ads), VR and motion capture, gestures and air-writing, behaviour analytics (health, activity), finding lost items, security (Wi-Fi only for customers inside a store), delivery drones.

**Sensing modalities:** radio (GPS, cellular, Bluetooth, Wi-Fi), ultrasound (as in Google Nest), inertial sensors (accelerometer, gyro), vision (cameras, LiDAR).

### Who does the localising?

- **Device-based**: the device uses signals from one or more **anchors** to find its **own** position (e.g. GPS).
- **Network-based**: the **anchors** (access points) use the device's signal to find **its** position.

## Method 1: Identity-based localisation

**Idea:** anchors have known positions; if you hear an anchor's identity, assume you are at (near) that anchor.

Examples: **wardriving** (driving around logging public Wi-Fi networks and their locations, used to improve GPS accuracy); BLE beacon localisation.

| Pros | Cons |
|:--|:--|
| High accuracy **if close** to an anchor | Needs **many anchors** for fine-grained localisation |
| Reliable (as reliable as the anchors) | Deploying anchors is costly |

## Method 2: Fingerprinting

**Idea:** record the environment's data at known locations (**fingerprints**) in a database, then **pattern-match** the live measurement against it.

1. **Process** (offline/calibration): collect sensory data (e.g. anchor IDs + signal strengths, or visual/acoustic patterns) at many locations.
2. **Database**: store them as fingerprints.
3. **Matching** (online): compare the current reading with the database to determine location.

```mermaid
flowchart LR
  subgraph OFF["Offline: calibration"]
    direction TB
    W["Walk to known spots"] --> M["Record RSSI from each AP"] --> DB[("Fingerprint<br/>database")]
  end
  subgraph ON["Online: localisation"]
    direction TB
    L["Live RSSI reading"] --> X["Match against database"] --> P["Best-matching location"]
  end
  DB --> X
```


| Pros | Cons |
|:--|:--|
| High accuracy **indoors** | Performance depends on the pattern chosen: is it distinctive, stable, enduring? |
| Needs fewer anchors | **Not scalable**: extensive data collection, which must be redone when the environment changes |

### Worked example: fingerprinting and entropy

Calibration recorded two APs:

| Room | AP1 RSSI (dBm) | AP2 RSSI (dBm) |
|:--|:--|:--|
| A | −45 | −50 |
| B | −45 | −70 |
| C | −65 | −50 |
| D | −65 | −70 |

Before measuring, all rooms are equally likely: $$ P = 0.25 $$ each.

{: .formula }
> **Entropy** of a location estimate with $$ M $$ equally likely candidates:
> $$ H(L) = \log_2 M \ \text{bits} $$
> **Information gain** = entropy before − entropy after.

{: .example }
> - **Start**: 4 candidates → $$ H = \log_2 4 = 2 $$ bits.
> - **Measure AP1 = −45 dBm**: matches A and B (0.5 each) → $$ H = \log_2 2 = 1 $$ bit. **Gain = 2 − 1 = 1 bit.**
> - **Add AP2 = −50 dBm**: fingerprint (−45, −50) matches only A → $$ H = \log_2 1 = 0 $$ bits. Total gain 2 bits.

{% include fig.html src="l11-entropy.svg" caption="Each measurement narrows the candidates: 2 bits → 1 bit → 0 bits of uncertainty." %}


## Lateration-based approaches

**Idea:** use the **distances** to anchors to compute position (in 2-D: 3 circles).

With anchors $$ (x_i, y_i) $$ and ranges $$ d_i $$:

$$ (x - x_i)^2 + (y - y_i)^2 = d_i^2, \quad i = 1, 2, 3 $$

**Expand and subtract** equation 2 from equation 1 (and 3 from 1): the $$ x^2, y^2 $$ terms cancel, leaving **two linear equations** in $$ x, y $$ to solve. With more than 3 anchors the system is over-determined, so solve it by **least squares**.

### Localisation as an estimation problem

- **Known**: anchor positions $$ \mathbf{a}_i $$ and measured signals.
- **Unknown**: device position $$ \mathbf{p} $$.
- Measurements are **noisy**, so the position is uncertain:

$$ z_i = \lVert \mathbf{p} - \mathbf{a}_i \rVert + n_i $$

(measured range = true distance + range error).

With noise, the circles **don't meet at one point**. Define the residual $$ e_i = \text{measured} - \text{predicted} $$ and choose the position minimising

$$ \text{Score} = e_1^2 + e_2^2 + e_3^2 $$

(More in [L12](l12-localisation-2#least-squares-fitting).)

{% include fig.html src="l11-trilateration.svg" caption="With noisy ranges, least squares picks the point that disagrees least with all three circles." %}


How do we get distances? From **signal strength**, **signal travel time**, or **relative distance** to two anchors.

## Method 3: RSSI (received signal strength indicator)

**Idea:** model how received power falls with distance: higher power → closer.

With a model you can predict the RSSI map from a **floor plan plus very few measurements**, unlike fingerprinting, which needs a dense survey.

Wireless signals are waves: amplitude falls as $$ 1/d $$ and phase rotates by one period every wavelength. In free space **power** falls as

$$ P_r \propto \frac{1}{d^2} $$

### Problems with RSSI

1. **Small power changes → large distance errors at long range.** The curve flattens at large $$ d $$, so a 1 dB error maps to many metres.
2. **Multipath**: reflections add **constructively or destructively**, so RSSI fluctuates strongly over small movements.

Workaround: **fingerprinting**, i.e. record measured RSSI at each location in a database instead of trusting a model.

## Method 4: Time of flight (ToF)

**Idea:** distance from signal travel time.

$$ d = c \cdot t \ \ (\text{one way}), \qquad d = \frac{c \cdot t}{2} \ \ (\text{round trip}) $$

### GPS

- Satellite positions are **public**, and satellite clocks are **synchronised with each other**, but **not with the user's receiver**.
- Unknowns: $$ x, y, z $$ **plus the receiver clock offset** → **4 unknowns → at least 4 satellites**.

### Wi-Fi RTT

**Wi-Fi Round-Trip Time** (IEEE 802.11-2016, "fine timing measurement"): measures distance to an AP from round-trip time, so no clock synchronisation is needed.

**ToF advantages:** accurate distance; fast (real-time); can identify the **line-of-sight (LoS) path** in a multipath channel (the earliest arrival).

## Method 5: TDoA (time difference of arrival)

**Idea:** sometimes absolute distances are unknown (e.g. the device's clock offset is unknown), but the **difference** in arrival time at two synchronised anchors can be measured:

$$ \Delta d = c \cdot \Delta t $$

- **Case $$ \Delta d = 0 $$**: the device is equidistant from A and B, so it lies on the **perpendicular bisector**.
- **Case $$ \Delta d = a \ne 0 $$**: the device lies on a **hyperbola** with the beacons as foci.

### Hyperbola derivation

A hyperbola is the set of points whose **absolute difference of distances to two foci is constant**.

Place beacons at $$ A = (-L, 0) $$, $$ B = (L, 0) $$, target $$ P = (x, y) $$:

$$ d_1 = \sqrt{(x+L)^2 + y^2}, \qquad d_2 = \sqrt{(x-L)^2 + y^2}, \qquad d_1 - d_2 = a,\ \ 0 < a < 2L $$

1. $$ d_1^2 - d_2^2 = (x+L)^2 - (x-L)^2 = 4Lx $$
2. Since $$ d_1^2 - d_2^2 = (d_1 - d_2)(d_1 + d_2) = a(d_1 + d_2) $$: $$ d_1 + d_2 = \dfrac{4Lx}{a} $$
3. Solve: $$ d_2 = \dfrac{2Lx}{a} - \dfrac{a}{2} $$
4. Square and substitute $$ d_2^2 = (x-L)^2 + y^2 $$, simplify:

$$ \boxed{\ \frac{x^2}{a^2/4} - \frac{y^2}{L^2 - a^2/4} = 1\ } $$

This is the standard form $$ x^2/\alpha^2 - y^2/\beta^2 = 1 $$ with $$ \alpha = a/2 $$, focal distance $$ c = L $$, and $$ \beta^2 = c^2 - \alpha^2 $$.

{% include fig.html src="l11-tdoa-hyperbola.svg" caption="HW3 Q3 numbers: beacons 26 apart, distance difference 10, hyperbola x²/25 − y²/144 = 1." %}


**Branch:** $$ \Delta d = d_1 - d_2 > 0 $$ means the target is **farther from A**, i.e. **closer to B**, so keep the branch $$ x \ge a/2 $$.

{: .example }
> **HW3 Q3 style.** Distance difference $$ 2\alpha = 10 $$ (so $$ \alpha = 5 $$) and half the beacon separation $$ c = 13 $$:
> $$ \beta^2 = c^2 - \alpha^2 = 169 - 25 = 144 \;\Rightarrow\; \frac{x^2}{25} - \frac{y^2}{144} = 1 $$
> If $$ AC - BC > 0 $$ (C farther from A), C lies on the branch nearer B.

### Uses of TDoA

When absolute values are unavailable or inaccurate (unknown time offset, unknown transmit power or gain), **differencing cancels the common offset**. The same trick extends to **RSSI** (differences in RSSI cancel unknown transmit power).

## Localisation design choices

- **Estimation**: which position best fits the measurements?
- **Information theory**: which next measurement reduces uncertainty the most?
- **IoT design**: is that improvement worth the energy and communication cost?

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l11" %}

## Check yourself

<details markdown="block">
<summary>1. 8 equally likely rooms; a measurement leaves 2. Information gain?</summary>

log₂8 − log₂2 = 3 − 1 = 2 bits.
</details>

<details markdown="block">
<summary>2. Why does GPS need a 4th satellite in 3-D?</summary>

The receiver clock isn't synchronised with the satellites, so its offset is a 4th unknown alongside x, y, z.
</details>

<details markdown="block">
<summary>3. Why is RSSI worse at long range?</summary>

Received power flattens with distance (∝ 1/d²), so a small dB error corresponds to a large range error far from the anchor. Multipath adds large fluctuations on top.
</details>

<details markdown="block">
<summary>4. In TDoA, why must the anchors be synchronised but not the device?</summary>

Subtracting the two arrival times cancels the unknown transmit time (and the device's clock offset), but the two receive timestamps must be on the same clock to be subtracted.
</details>
