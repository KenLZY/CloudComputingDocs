---
layout: default
title: "L13 · Localisation Applications (UWB)"
parent: Localisation
nav_order: 3
---

# L13 · Localisation Applications: UWB
{: .no_toc }

Ultra-wideband ranging: cross-correlation timing, why bandwidth sets resolution, the SP1 packet, and single- and double-sided two-way ranging.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain what makes UWB suited to ToF localisation.
> - Compute a discrete cross-correlation and pick the first arrival above a threshold.
> - Relate bandwidth to pulse width and timing resolution (UWB vs Wi-Fi).
> - Describe the SP1 packet: SYNC, SFD, STS, PHR, PSDU, and the RMARKER.
> - Show how clock offset corrupts one-way ranging.
> - Compute ToF with single-sided TWR, and correct clock-rate error with double-sided TWR.

---

## UWB in practice

**Ultra-wideband (UWB)**:
- **Wide radio bandwidth**: about **500 MHz** per ranging channel.
- **Device** (often called a **tag**) to be located; **anchors** at known positions.
- **ToF-based** localisation: distance from signal travel time.

Example: a UWB radio inside a **football**, with receivers around the pitch tracking the ball. Successive positions give shot speed (SELECT Sport).

## Principle of UWB localisation

### Packet structure (simplified)

One radio message from device to anchor = **known preamble** + rest of packet.
- **Known preamble**: a pulse sequence the receiver expects, used to **detect** the packet and **estimate its arrival time**.
- **Rest**: timing/control information and message data.

### One-way ToF ranging

- One packet from device to anchor.
- One-way ToF = receive time − transmit time, **on a common time base**.
- Range = $$ c \times \text{ToF} $$; position = intersection of three range circles.

### Direct-path (first) arrival

A transmitted pulse arrives as a **direct copy** followed by delayed **reflections**. The range must use the **first** arrival: 10 ns of travel → **3.0 m**.

## Cross-correlation

Slide a **local reference** $$ p $$ of the known preamble along the received signal $$ r $$ and compute a **match score** at each trial shift $$ k $$:

$$ C[k] = \sum_n p[n]\, r[n + k] $$

{: .example }
> Reference $$ p = (+1, +1, -1) $$.
>
> | Trial delay | Received samples | Products | Score |
> |:--|:--|:--|:--|
> | 9 ns | 0, +1, +1 | 0, +1, −1 | 0 |
> | 10 ns | +1, +1, −1 | +1, +1, +1 | **3** |
> | 13 ns | +0.6, +0.6, −0.6 | +0.6, +0.6, +0.6 | 1.8 |
>
> Peaks at 10 ns (direct, score 3.0) and 13 ns (reflection, 1.8).

### First arrival from the correlation curve

{% include fig.html src="l13-correlation.svg" caption="The direct path is the earliest peak above threshold, even when a reflection is also strong." %}


- Set a **detection threshold** (e.g. 1.2) = minimum score for accepting a peak.
- The **earliest peak above the threshold** is the arrival estimate, **not** the largest peak (a reflection can be stronger when the direct path is partly blocked).
- 10 ns receive − 0 ns transmit = 10 ns ToF → ≈ 3 m.

## Bandwidth and timing resolution

**Timing resolution** = the ability to distinguish two arrivals that are close in time. Arrivals 3 ns apart give two separate correlation peaks; 0.6 ns apart they merge.

- **Pulse width**: how long a pulse is concentrated in time. **Shorter pulses → narrower correlation peaks**.
- **Frequency band**: centre frequency = midpoint of the edges; **bandwidth** = upper − lower edge.
- Time and frequency are two views of one pulse (Fourier transform). With an ideal flat band, the component waves add at the pulse centre and partly cancel elsewhere.
- **Wider bandwidth supports shorter pulses.** The time from the pulse centre to its first zero ≈ $$ 1/B $$.

{: .formula }
> $$ \Delta t \approx \frac{1}{B} $$
> 500 MHz → 2 ns; 100 MHz → 10 ns; 20 MHz → 50 ns.

With arrivals at 10 ns (direct) and 13 ns (reflection): a **500 MHz** receiver shows **two distinct peaks**; a **100 MHz** receiver shows **one merged peak** that hides the direct path.

{% include fig.html src="l13-bandwidth.svg" caption="Same two arrivals seen by a 100 MHz and a 500 MHz receiver." %}


| Channel | Nominal bandwidth | Ideal peak-to-first-zero |
|:--|:--|:--|
| Wi-Fi 20 MHz | 20 MHz | 50 ns |
| UWB channel 5 or 9 | 499.2 MHz | 2.00 ns |

UWB has about **25× the bandwidth** of 20 MHz Wi-Fi. IEEE 802.15.4 channel 5 is centred at **6489.6 MHz**, channel 9 at **7987.2 MHz**.

## UWB packet protocol

**Packet** = a formatted radio message. **Field** = a named part with a defined purpose. **Timestamp** = a saved reading of the local radio clock at an event (e.g. the device records 1000 ns when it transmits).

- **IEEE 802.15.4** defines several PHYs, including **HRP** (high-rate pulse repetition frequency) UWB, which sends sequences of short pulses.
- **SP1** (STS packet configuration 1): an HRP format with a **scrambled timestamp sequence (STS)** before the header and data.

### SP1 layout


{% include fig.html src="l13-sp1-packet.svg" caption="SP1 packet layout. Transmit and receive timestamps refer to the RMARKER." %}


| Field | Role |
|:--|:--|
| **SYNC** | Repeated known pulse pattern (+1, −1 or no pulse per chip) for **detecting** a weak packet in noise |
| **SFD** (start-of-frame delimiter) | Distinct pattern after SYNC; its end marks the **ranging marker** |
| **STS** (scrambled timestamp sequence) | Pulse pattern from a **shared key + counter**, unpredictable to outsiders → **secure** arrival time refinement |
| **PHR** (PHY header) | How to decode: PSDU length, data rate, **ranging flag** (1 = ranging frame) |
| **PSDU** (PHY service data unit) | The data; for ranging, e.g. exchange ID, requested/reported reply delay, timestamps |

### SYNC averaging

The same code is repeated (in the example, every 20 ns). For each candidate first-copy time, average the scores at the corresponding times in each repeat:

| First-copy trial | Repeat 1 | Repeat 2 (+20 ns) | Repeat 3 (+40 ns) | Average |
|:--|:--|:--|:--|:--|
| 9 ns | 0.20 | 0.40 | 0.00 | 0.20 |
| **10 ns** | 0.90 | 0.70 | 0.80 | **0.80** |
| 11 ns | 0.30 | 0.10 | 0.20 | 0.20 |

Averaging across repeats suppresses noise → 10 ns.

### SFD and RMARKER

An 8-symbol SFD (one SP1 option) is `−1 −1 −1 +1 −1 −1 +1 −1`: +1 keeps the SYNC symbol's pulse signs, −1 flips them. The **RMARKER** (ranging marker) is the packet point used for transmit and receive timestamps; in SP1 it is the **end of the SFD / start of the STS**.

### STS timing

The anchor generates the same STS from the shared key, cross-correlates, takes the **earliest accepted peak**, and accounts for the known gap from RMARKER to the STS pulses. In the example the receive timestamp is **1510 ns on the anchor's clock**.

### PSDU example for ranging

- Poll (device → anchor): exchange ID 17, requested delay 100 ns.
- Reply (anchor → device): exchange ID 17, reported delay 100 ns.

The exchange ID ties the reply to the poll; the anchor times the wait on **its own clock**; the device uses the reported delay to compute ToF.

## Two-way ranging (TWR)

### Why not one-way? Clock offset


```mermaid
sequenceDiagram
  participant D as Device clock
  participant A as Anchor clock (+500 ns)
  D->>A: packet sent at 1000 ns, flight 10 ns
  Note right of A: received at 1510 ns
  Note over D,A: 1510 − 1000 = 510 ns = 10 ns flight + 500 ns offset
```

Each radio timestamps on its **own clock**. In the example the anchor's clock reads 500 ns ahead:

- Device sends at 1000 ns (device clock). Anchor receives 10 ns later at **1510 ns** (anchor clock).
- Apparent ToF = 510 ns = **10 ns flight + 500 ns offset**. One packet only gives their **sum**.

### Single-sided TWR (SS-TWR)

The device measures the **round trip**; the anchor measures its **reply delay**. Each interval is the difference of two timestamps **on the same clock**, so the fixed offset **cancels**.


```mermaid
sequenceDiagram
  participant D as Device
  participant A as Anchor
  D->>A: Poll (sent 1000 ns, device clock)
  Note right of A: received 1510 ns
  Note right of A: reply delay = 100 ns
  A->>D: Reply (sent 1610 ns, anchor clock)
  Note left of D: received 1120 ns
  Note over D,A: ToF = (120 − 100) / 2 = 10 ns → 3 m
```
<p class="figcap">Single-sided TWR: each interval is measured on one clock, so the fixed offset cancels.</p>

| Event | Device clock | Anchor clock |
|:--|:--|:--|
| Device sends poll | 1000 ns | |
| Anchor receives poll | | 1510 ns |
| Anchor sends reply | | 1610 ns |
| Device receives reply | 1120 ns | |

{: .formula }
> $$ T_{\text{round}} = 1120 - 1000 = 120\ \text{ns}, \qquad T_{\text{reply}} = 1610 - 1510 = 100\ \text{ns} $$
> $$ \text{ToF} = \frac{T_{\text{round}} - T_{\text{reply}}}{2} = \frac{120 - 100}{2} = 10\ \text{ns} \;\Rightarrow\; d = c \cdot \text{ToF} \approx 3.0\ \text{m} $$

This assumes **equal clock rates**.

### Clock-rate error

Clock rate = ticks per second. If the anchor runs **faster**, it counts more ticks during the same physical wait, so its intervals read **too long**.

{: .example }
> Anchor clock 5% fast (exaggerated). A 100 ns wait on the anchor clock lasts only $$ 100/1.05 = 95.24 $$ ns of real time.
>
> - Device round trip = 10 + 95.24 + 10 = **115.24 ns**.
> - SS-TWR: $$ (115.24 - 100)/2 = 7.62 $$ ns → **2.29 m** (should be 3 m).
>
> Timestamps: device sends at 1000, anchor receives at 1510.5 (offset 500 plus 5% of 10 ns), anchor replies at 1610.5, device receives at 1115.24.

### Double-sided TWR (DS-TWR)

Add a **final** packet: poll → reply → final, so **both** radios measure a round trip and a reply delay.

```mermaid
sequenceDiagram
  participant D as Device (A)
  participant N as Anchor (B), 5% fast
  D->>N: Poll
  Note left of D: R_A starts
  Note right of N: D_B starts
  N->>D: Reply
  Note left of D: R_A = 115.24 ns, D_A starts
  Note right of N: D_B = 100 ns, R_B starts
  D->>N: Final
  Note left of D: D_A = 60 ns
  Note right of N: R_B = 84 ns
  N->>D: Timing report (D_B = 100, R_B = 84)
  Note over D,N: rate ratio 184 / 175.24 = 1.05 → ToF = 10 ns
```
<p class="figcap">Double-sided TWR: both radios measure a round trip and a reply delay.</p>


| Interval | Timestamps (ns) | Measured | Actual |
|:--|:--|:--|:--|
| Device round trip $$ R_A $$ | 1000 → 1115.24 | 115.24 | 115.24 |
| Device reply delay $$ D_A $$ | 1115.24 → 1175.24 | 60 | 60 |
| Anchor reply delay $$ D_B $$ | 1510.5 → 1610.5 | 100 | 95.24 |
| Anchor round trip $$ R_B $$ | 1610.5 → 1694.5 | 84 | 80 |

The 500 ns offset cancels in each anchor interval, but anchor intervals are still 5% long.

**Estimate the clock-rate ratio.** Poll-sent → final-sent on the device and poll-received → final-received on the anchor span the same physical time (each endpoint shifted by one flight time):

$$ \frac{R_B + D_B}{R_A + D_A} = \frac{84 + 100}{115.24 + 60} = \frac{184}{175.24} = 1.05 $$

The anchor sends a **timing report** (100 ns, 84 ns) after receiving the final. The device **divides** the anchor's intervals by 1.05: $$ R_B \to 80 $$ ns, $$ D_B \to 95.24 $$ ns. Then

$$ \text{ToF} = \frac{R_A - D_B'}{2} = \frac{115.24 - 95.24}{2} = 10\ \text{ns} \;\Rightarrow\; 3.00\ \text{m} $$

{: .formula }
> The standard asymmetric DS-TWR formula (no explicit ratio needed):
> $$ \text{ToF} = \frac{R_A R_B - D_A D_B}{R_A + R_B + D_A + D_B} $$
> With local readings: $$ (115.24 \cdot 84 - 60 \cdot 100)/(115.24 + 84 + 60 + 100) = 10.24 $$ ns → 3.07 m.

| Method | Estimated ToF | Range (true 3 m) |
|:--|:--|:--|
| Uncorrected single-sided | 7.62 ns | 2.29 m |
| Double-sided with local readings | 10.24 ns | 3.07 m |
| Double-sided with rate compensation | 10.00 ns | 3.00 m |

Repeat with each anchor and use **multilateration** for position.

### Choosing a ranging method

| Method | Timing used | When it helps |
|:--|:--|:--|
| One-way | One send + one receive time | Clocks synchronised or offset known |
| Single-sided TWR | Poll + reply: one round trip, one reply delay | Clock rates close, or rate difference can be corrected |
| Double-sided TWR | Poll + reply + final: both round trips and both reply delays | Clock-rate difference would otherwise bias a long-wait exchange |

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l13" %}

## Check yourself

<details markdown="block">
<summary>1. Why take the earliest peak above threshold rather than the strongest?</summary>

The direct path is the shortest and so the earliest. A reflection can be stronger if the direct path is attenuated, and using it would overestimate the range.
</details>

<details markdown="block">
<summary>2. Round trip 250 ns, reply delay 230 ns, equal clocks. Distance?</summary>

ToF = (250 − 230)/2 = 10 ns → 3 m.
</details>

<details markdown="block">
<summary>3. Why does a long reply delay make SS-TWR sensitive to clock-rate error?</summary>

The rate error scales with the interval. A small fractional error on a long reply delay is a large absolute error compared with the tiny ToF.
</details>

<details markdown="block">
<summary>4. What makes the STS secure?</summary>

It is generated from a shared secret key and a counter, so an attacker can't predict the pulses to forge an earlier arrival.
</details>
