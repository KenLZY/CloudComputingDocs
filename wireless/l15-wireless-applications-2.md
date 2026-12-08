---
layout: default
title: "L15 · Wireless Applications II (ISAC)"
parent: Wireless Sensing
nav_order: 2
---

# L15 · Wireless Applications II: ISAC
{: .no_toc }

Integrated sensing and communication: reusing networks for sensing, sharing radio resources, waveform design, and using sensing to help communication.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain why dense cities need sensing and why reusing communication infrastructure helps.
> - Define ISAC and compare it with dedicated radar.
> - Describe time, frequency, spatial and power allocation and the communication–sensing trade-off.
> - Compare separate vs shared transmissions and communication / sensing / joint waveforms.
> - Explain channels, multipath, pilot-based channel estimation and its overhead.
> - Explain sensing-assisted beam search, beam tracking and blockage prediction.

---

## ISAC principles and applications

### Why

- Growing demand for **local sensing** in cities: vehicle flow, pedestrians, low-altitude drones.
- Buildings limit visibility, so many **observation points** are needed near streets, intersections and blind corners.
- **Dedicated radar is expensive**: separate antennas, radios and processing at many sites. (Selfridge, US: US$17 million for one airport radar and tower, 2012.)

**Idea:** reuse **existing communication infrastructure** (base stations already installed everywhere) and use the **echoes** of their signals for sensing.

### What is ISAC?

**Integrated sensing and communication (ISAC)** works both ways:
- **Communication resources enable sensing**: shared network resources give position and motion.
- **Sensing information improves communication**: position and motion inform radio decisions.

One transmission does two jobs: deliver data to a **connected device**, and use **reflections** to detect and measure an **unconnected target**.

```mermaid
flowchart LR
  BS["Base station"] -- "user data" --> UE["Connected device"]
  BS -. "same transmission<br/>illuminates" .-> T(("Unconnected<br/>target"))
  T -. "echo" .-> BS
  BS --> S["Sensing result:<br/>position, motion"]
  S -- "helps choose beams,<br/>predict blockage" --> BS
```
<p class="figcap">ISAC: one transmission serves data delivery and sensing, and sensing feeds back into communication.</p>


ITU's **IMT-2030** framework (6G) lists ISAC as one of **six usage scenarios**.

### Radar vs ISAC

| Aspect | Radar | ISAC |
|:--|:--|:--|
| Design focus | Sensing mission | Data delivery **and** sensing |
| Potential advantage | Signal and schedule chosen for sensing | Reuse of signals, equipment and sites |
| Main limitation | Cost of separate equipment and operation | Shared service constraints; sensing upgrades needed |

### Applications

- **Collision warnings**: estimate vehicle and pedestrian paths; warn if they may cross.
- **Work-zone monitoring**: detect a person entering a robot work zone; alert the operator.
- **Drone intrusion alerts**: track drones near restricted areas (airports, ports).

### Field trials

| Where | Who / when | What |
|:--|:--|:--|
| Dallas, US | Samsung & Verizon, Jul 2026 | **Crowd density** from how a 5G signal changes as people move; colour map |
| Anyang, China | China Unicom & ZTE, Sep 2024 | **20 drones** at once; range, altitude, speed from 5G base stations; all 20 detected |
| Vuosaari Harbour, Finland | Ericsson & Erillisverkot, Sep 2026 | Several 5G sites see drone reflections; real-time tracking |
| Tokyo, Japan | NTT & Sophia University, May 2025 | **Pedestrian counts** from changes in **4G** signals at two antennas over 3.5 h; checked against cameras |

## Radio resources and performance

Two tasks share **limited radio resources**: user data deadlines and target sensing updates. Allocation ranges from data-only through data + sensing to sensing-only.

| Resource | Meaning |
|:--|:--|
| **Time** | When and how long to transmit |
| **Bandwidth** | Frequency span used |
| **Transmit power** | Energy per unit time |
| **Direction** | Where antennas focus energy |

### Allocation schemes

{% include fig.html src="l15-division.svg" caption="Time division and frequency division of the same radio resources." %}


| Scheme | How | Cost |
|:--|:--|:--|
| **Time division** | Same band, different times for data and sensing | More sensing periods → less data time |
| **Frequency division** | Same time, different bands | Less bandwidth for each task |
| **Spatial division** | Same time and frequency, **different beams** (user beams + target beam from one array) | Needs suitable multi-beam hardware |
| **Power allocation** | Fixed total power split across simultaneous user and target beams | More to one beam = less for others |

### Performance metrics

- **Communication**: data rate, reliability.
- **Sensing**: detection probability, position error.

**Trade-off:** both share a limited budget, so the achievable region has a frontier: more sensing ↔ more data. Choose an **operating point** that meets **both** service requirements.

{% include fig.html src="l15-tradeoff.svg" caption="Any point on the frontier gives more of one function only by giving up some of the other." %}


## Transmissions and waveforms

### Separate vs shared transmissions

| | Separate | Shared |
|:--|:--|:--|
| How | Data signal to the user **plus** a dedicated sensing signal | **One data signal** for both; echo received at the BS or another radio |
| Advantages | Sensing pattern and timing chosen independently | No extra sensing transmissions |
| Limitations | Extra resources; interference control if they overlap | Joint requirements; usable echoes depend on **coverage and listening time** |

### Waveforms

A **waveform** describes the transmitted signal over time (amplitude, frequency, phase).

| Waveform | Goal | Example |
|:--|:--|:--|
| **Communication** | Represent and deliver data; distinct data patterns | **QPSK**: one of 4 phases per symbol carries 2 bits (00, 01, 11, 10); same amplitude |
| **Sensing** | Measure range and motion; clear echo comparison | **Chirp**: frequency sweep; wide bandwidth separates close echoes |
| **Joint** | Support data recovery **and** sensing | Designed under shared bandwidth, time and power limits |

**Joint design choices:**

| Choice | For communication | For sensing |
|:--|:--|:--|
| Signal patterns | Separate the data values | Clear match at the correct delay |
| Frequency span and timing | Enough throughput | Separate echoes, update target motion |
| Power and direction | Usable signal at the user | Usable echoes from the target area |

### Shared illumination

**Illumination** = radio energy reaching the target. Data delivery can succeed while the **target echo is weak** if the beam points only at the user. Consider user and sensing directions **together**.

## Sensing-assisted communications

Use sensing (position and motion of the device and nearby objects) to anticipate changes in the radio link. Movement of people or devices can open or block paths.

### The wireless channel

A **channel** describes how one path changes a signal's **amplitude and phase**. At one frequency it is a complex number $$ h $$:

$$ y = h\,x + n $$

**Multipath**: reflections create extra paths; copies add at the receiver, each with its own amplitude and phase:

{% include fig.html src="l15-multipath.svg" caption="The receiver sees the sum of all path copies, each with its own amplitude and phase." %}


$$ h = h_{\text{direct}} + h_{\text{reflected}} + \cdots $$

### Using channel information

- **At the receiver: recover the signal** by undoing the channel: $$ \hat{x} = y / h $$. (A channel that halves the amplitude is undone by doubling.)
- **At the transmitter: choose power** to hit a target received power:

$$ P_{\text{rx}} = \lvert h\rvert^2 P_{\text{tx}} \quad\Rightarrow\quad P_{\text{tx}} = \frac{P_{\text{target}}}{\lvert h\rvert^2} $$

A weaker channel needs more transmit power.

### Measuring the channel: pilots

A **pilot** is a test signal **known** at the receiver:

$$ \hat{h} = \frac{y_{\text{pilot}}}{x_{\text{pilot}}} $$


```mermaid
sequenceDiagram
  participant BS as Base station
  participant UE as Device
  BS->>UE: Pilot (known signal)
  Note right of UE: estimate h = y / x
  UE->>BS: Feedback (channel info)
  Note left of BS: set power, beam, rate
  BS->>UE: User data with updated settings
```
<p class="figcap">Pilots and feedback cost airtime and processing time, so channel information is slightly stale when it is used.</p>


**Overhead:** pilots and feedback use time or bandwidth that could carry data, and estimation takes processing time, so the information is somewhat stale when used.

### Sensing echoes vs pilots

- **Sensing echoes** (at the BS) describe the **surroundings**: object position and motion.
- **Received pilots** (at the device) describe the **communication link**; with enough bandwidth, arrivals at different delays separate.

**From positions to paths:** with the BS, device and a sensed object's positions known, draw the possible reflected path BS → object → device; predicted delay = path length / c.

### Beam search

- **Beam**: radio energy concentrated in one direction, labelled by a **beam index**.
- Exhaustive search: transmit the **same pilot at the same power** on beam 1, 2, 3, …; the device measures received strength for each, **reports the best index**, and the BS sends data on it. Repeat when reception or position changes.

```mermaid
sequenceDiagram
  participant BS as Base station
  participant UE as Device
  BS->>UE: Pilot on beam 1
  BS->>UE: Pilot on beam 2
  BS->>UE: Pilot on beam 3
  Note right of UE: beam 2 strongest
  UE->>BS: Report index 2
  BS->>UE: Data on beam 2
```


### Sensing-guided beam selection

Use a **sensed position** to try the **most likely beam first**, verify with a pilot, and fall back to other beams only if it is too weak.

| Study | Result |
|:--|:--|
| **Position-aided** (vehicle GPS + received power) | **81–95% fewer beam tests** than a 64-beam search, with 90% confidence the candidates contain the best beam (9 recorded scenarios) |
| **Radar-aided** (roadside BS receiving from vehicle) | Shortlist **5 of 64 beams**; contains the best beam in **93.5%** of tests |

### Beam tracking

As the device moves, the old beam misses it. Use **position and motion** to **predict** the next direction, then check nearby beams.

### Blockage prediction

**Blockage**: an obstacle weakening a radio path, even a well-aligned one.
- **Baseline**: react **after** reception weakens.
- **With sensing**: see the obstacle coming and **prepare another path before** the crossing.

Radar watching pedestrians, bicycles and vehicles approaching a **60 GHz mmWave** link predicted blockage within ~**1 s** windows with **> 90% accuracy**.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l15" %}

## Check yourself

<details markdown="block">
<summary>1. Name one advantage and one limitation of a shared ISAC transmission.</summary>

Advantage: no extra sensing transmissions, since the data signal is reused. Limitation: sensing quality depends on where the data beam points and how long the receiver listens. A target outside the user beam gives weak echoes.
</details>

<details markdown="block">
<summary>2. Pilot sent as 1∠0°, received as 0.5∠−30°. Channel estimate? Transmit power to get received power 1?</summary>

ĥ = 0.5∠−30°. |h|² = 0.25 → P_tx = 1 / 0.25 = 4.
</details>

<details markdown="block">
<summary>3. Why does sensing reduce beam-search overhead?</summary>

A position estimate tells the BS roughly which direction to try first, so it tests a few candidate beams instead of sweeping all of them with pilots.
</details>
