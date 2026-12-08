---
layout: default
title: "L18 · IoT Applications (RFID)"
parent: IoT Networking
nav_order: 3
---

# L18 · IoT Applications: RFID
{: .no_toc }

How RFID tags are powered and reply, how a reader inventories many tags, the 1/e slot-efficiency result, and two RFID sensing applications.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain RFID, its history and its frequency bands.
> - Compare passive, semi-passive and active tags.
> - Explain LF/HF magnetic coupling with load modulation, and UHF backscatter.
> - Run a query tree and an EPC Gen2 inventory round.
> - Derive the optimal slot count K = N and the slot efficiency limit 1/e.
> - Explain battery-free light sensing and Caraoke vehicle counting via CFO peaks.

---

## Radio frequency identification (RFID)

A **reader** uses radio to read a **tag's identifier**; the system looks up the item or checks access.

**How a passive tag works:** the reader's signal **powers** the tag → the tag **harvests** energy for its chip → the chip sends its ID by **changing the returned signal**. Passive tags can be cheap adhesive labels.

```mermaid
flowchart LR
  R["Reader"] -- "RF signal:<br/>power + query" --> T["Passive tag<br/>harvest energy"]
  T -- "changes the returned signal<br/>to send its ID" --> R
  R --> DB[("Look up item /<br/>check access")]
```


### History

- **WWII**: aircraft **IFF** (Identification Friend or Foe) transponders.
- **1945**: **"The Thing"** (Great Seal bug): a Soviet gift to the US ambassador hid a listening device activated by radio waves.
- **1980s**: electronic toll transponders.
- **Early 2000s**: MIT **Auto-ID** work on passive RFID for supply chains; 2001 white paper *Towards the 5¢ Tag*.

### Bands and read range

| Band | Coupling | Typical range |
|:--|:--|:--|
| **LF** (~125 kHz), **HF** (13.56 MHz) | **Magnetic** (near field) | Short (cm) |
| **UHF** (~860–960 MHz) | **Radiated** waves (far field) | Metres |
| 2.4 GHz, UWB (3–10 GHz) | Radiated | Some systems |

### Tag power sources

| Type | Power | Reply |
|:--|:--|:--|
| **Passive** (battery-free) | Harvests the reader's signal | Modulates that signal |
| **Semi-passive** (battery-assisted) | Battery powers the circuitry | Backscatter |
| **Active** | Battery powers **its own transmitter** | Sends its own signal (e.g. E-ZPass toll tags in Caraoke) |

## Passive RFID operation

### LF/HF: magnetic coupling and load modulation

**Power:** AC current $$ I_1 $$ in the reader coil creates a changing magnetic field, which **induces a voltage** in the tag coil (current $$ I_2 $$); the tag harvests it.
**Range limits:** coil misalignment can leave too little energy; the field **weakens quickly** with distance.

**Reply: load modulation.** The coils are linked by **mutual inductance**. The tag **switches between two electrical loads**, which changes the **reader coil current**; the reader detects the changes and recovers the bits (e.g. high current = 1, low = 0).

### UHF: backscatter

Analogy: a flashlight (reader) shines on a mirror (tag); tilting the mirror changes how much light returns.

- The reader keeps sending a **continuous wave (CW)** while the tag replies.
- One tag antenna does both **energy harvesting** and **backscatter**: a **power harvester** converts RF to DC, and a **switch controller** changes the antenna load.
- Two switch states → two **reflection strengths** → the reader distinguishes them to recover bits.

{% include fig.html src="l18-backscatter.svg" caption="The reader keeps transmitting; the tag's load switching shows up as two reflection levels." %}


## Reading multiple tags

All tags in range reply to the same query, so **replies collide**. Two approaches:

### Query tree

The reader queries an **ID prefix**; only tags whose IDs start with it reply. On a collision, **extend the prefix by one bit** and query both branches.

{: .example }
> Tags 0100 and 0111. Query `01` → both reply → collision. Query `010` → only 0100 replies ✓. Query `011` → only 0111 replies ✓.

```mermaid
flowchart TB
  Q["Query 01"] -->|"0100 + 0111 reply<br/>collision"| Q0["Query 010"]
  Q -->|"collision"| Q1["Query 011"]
  Q0 --> T0["0100 replies ✓"]
  Q1 --> T1["0111 replies ✓"]
```


Tags sharing long prefixes need many extra queries. A variant is **random binary splitting**, where tags pick a random bit to split.

### EPC Gen2 random access (framed slotted ALOHA)

1. Reader sends **Query** with parameter **Q** → the round has $$ K = 2^Q $$ slots.
2. Each tag picks a **random slot** and, in its slot, replies with a **random 16-bit number (RN16)**.
3. The reader **echoes the RN16 in an ACK**, selecting that tag.
4. Only the tag whose RN16 matches sends its **EPC** (Electronic Product Code) + PC/XPC + CRC.
5. Valid EPC → **QueryRep** to move to the next slot. Invalid → **NAK**.


```mermaid
sequenceDiagram
  participant R as Reader
  participant T as Tag (picked slot 1)
  R->>T: Query (Q = 2 → 4 slots)
  T-->>R: RN16 = 0x3A7F
  R->>T: ACK(0x3A7F)
  T-->>R: PC/XPC + EPC + CRC
  Note over R: EPC valid
  R->>T: QueryRep (next slot)
```
<p class="figcap">One successful EPC Gen2 slot.</p>

Slots with no valid reply:
- **Collision**: overlapping RN16s can't be decoded.
- **Empty**: no tag replied.
- A tag **withholds** its EPC if the ACK carries a different RN16.

Unread tags retry in a later round.

### How many slots? (slot efficiency)

$$ N $$ tags, $$ K $$ slots; each tag picks a slot independently and uniformly. **Slot efficiency E** = probability a given slot has **exactly one** reply.

{: .formula }
> **Step 1.** P(a given tag picks a given slot): $$ p = 1/K $$.
>
> **Step 2.** P(exactly one tag picks it):
> $$ E = N p (1-p)^{N-1} $$
>
> **Step 3.** Maximise:
> $$ \frac{dE}{dp} = N(1-p)^{N-2}(1 - Np) = 0 \;\Rightarrow\; p = \frac{1}{N},\quad \boxed{K = N} $$
>
> **Step 4.** At $$ K = N $$:
> $$ E = \left(1 - \frac{1}{N}\right)^{N-1} \;\xrightarrow{N\to\infty}\; \frac{1}{e} \approx 36.8\% $$

{: .example }
> **4 tags, 4 slots (Q = 2).** $$ E = 4 \times \tfrac14 \times (\tfrac34)^3 \approx 0.422 $$. The factor 4 counts **which** tag is the lone replier.
> The illustrated round (A+B collide, C alone, empty, D alone) got 2/4 = 50%; **on average** it is 42.2%.
>
> | N (K = N) | E |
> |:--|:--|
> | 2 | 1/2 = 50.0% |
> | 4 | (3/4)³ ≈ 42.2% |
> | ∞ | 1/e ≈ 36.8% |
>
> E decreases toward 1/e from above: once one tag picks a slot, **all** other tags must avoid it.


{% include fig.html src="l18-slot-efficiency.svg" caption="Left: the best efficiency falls toward 1/e as N grows. Right: for 16 tags, efficiency peaks at 16 slots." %}

**Too many slots → more empty slots; too few → more collisions.** Gen2 only allows powers of two, so the reader picks $$ 2^Q $$ near the estimated tag count.

## RFID sensing applications

### Battery-free light sensor (passive)

A **photoresistor** on the tag: brighter light → lower resistance → changes the tag's **backscatter**. The reader estimates light intensity from the returned signal. No battery needed.

### Smart city with toll tags: Caraoke (active)

Smart-city services usually need separate sensors: **traffic counts**, **red-light detection**, **smart parking** (one sensor per bay), cameras counting cars crossing a line.

**Caraoke** reuses the **E-ZPass toll transponders** already in cars:
- E-ZPass tags are **active**: an **oscillator** generates each tag's carrier, and the tag replies on its own carrier when queried.
- At toll booths a **narrow beam** covers one lane. A roadside reader with a wide beam hears **many tags at once**; each replies as soon as it hears the query → **collisions**.
- Tags send bits by **on-off keying** (carrier on = 1, off = 0); overlapping replies add and hide each bit pattern.

**Counting without decoding IDs:** small oscillator differences shift each tag's carrier. **Carrier frequency offset (CFO)** = tag frequency − reader reference frequency. Take an **FFT** of the combined reply: **each tag gives one peak**, so **count distinct peaks** to estimate the number of tags. (Five tags → five peaks; tags with nearly equal CFO may merge.)

{% include fig.html src="l18-cfo-peaks.svg" caption="Each toll tag's oscillator sits at a slightly different frequency, so the FFT shows one peak per tag." %}


**Field evaluation:** four streets at MIT; readers on 12.5-ft (~3.8 m) poles; standard E-ZPass tags; vehicles counted queuing on red and clearing on green (only cars with compatible tags).

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l18" %}

## Check yourself

<details markdown="block">
<summary>1. 8 tags, K = 8. Slot efficiency?</summary>

(7/8)⁷ ≈ 0.393 → 39.3%.
</details>

<details markdown="block">
<summary>2. Why does Gen2 use RN16 before the EPC?</summary>

The short RN16 makes collisions cheap to detect, and the echoed RN16 selects exactly one tag. The long EPC is then sent only when a single tag is confirmed, which saves airtime.
</details>

<details markdown="block">
<summary>3. Load modulation vs backscatter?</summary>

Load modulation (LF/HF near field) changes the reader coil current through mutual inductance. Backscatter (UHF far field) changes how strongly the tag antenna reflects the reader's radiated wave.
</details>

<details markdown="block">
<summary>4. Why can Caraoke count tags whose replies collide?</summary>

Each tag's oscillator has a slightly different carrier frequency (CFO), so the FFT of the combined signal shows one peak per tag.
</details>
