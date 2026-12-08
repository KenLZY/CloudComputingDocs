---
layout: default
title: "L16 · Networking for IoT I"
parent: IoT Networking
nav_order: 1
---

# L16 · Networking for IoT I
{: .no_toc }

Choosing a network for an IoT device (spectrum, modulation, range, antennas), then Bluetooth Low Energy: PHY, advertising, frequency hopping, GAP/GATT and energy.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Match devices to WPAN / WLAN / WNAN / WWAN, and distinguish peak data rate from achievable rate.
> - Compare licensed, licence-exempt (ISM) and TV white-space spectrum.
> - Explain PSK, QPSK, FSK/GFSK and OFDM.
> - Relate frequency to range, penetration and antenna size; explain the λ/2 array-spacing rule.
> - Describe the BLE stack, PHY channels, advertising, frequency hopping and AFH.
> - Name BLE roles at each stage; explain GAP vs GATT, notifications vs indications.
> - Compute BLE energy and battery life from current, duty cycle and connection interval.

---

## Preliminaries

### Market

Enterprise IoT market ≈ **US$324 billion (2025)**, forecast ≈ US$369 billion (2026). About **21.1 billion** connected IoT devices at the end of 2025 (IoT Analytics, Feb 2026).

### Requirements vary by device

| Device | Traffic | Coverage | Power |
|:--|:--|:--|:--|
| Wearable sensor | Small sensor updates | Nearby phone | Small battery |
| Indoor camera | Continuous video | Building AP | Wall outlet |
| Remote water meter | Occasional readings | Distant gateway | Long-life battery |

### Network classes

| Coverage | Class | Common link |
|:--|:--|:--|
| Around a person | **WPAN** (personal) | Bluetooth accessory ↔ phone |
| Room / building | **WLAN** (local) | Wi-Fi device ↔ AP |
| Neighbourhood | **WNAN** (neighbourhood) | Utility meter ↔ collector |
| City / region | **WWAN** (wide) | Cellular device ↔ operator |

{: .warning }
> **Peak data rate** and **maximum range** are different operating points. Data rate falls with distance, so check the **achievable** data rate **at the distance your device needs**.

## Networking for IoT

### Spectrum

- **Licensed**: regulator permission needed (cellular).
- **Licence-exempt**: shared under local rules (Wi-Fi, BLE, LoRa, Sigfox). **ISM** (industrial, scientific, medical) bands: Europe ~433 and 868 MHz; Americas ~915 MHz; **Singapore ~433, 868, 920 MHz**; also 2.4, 5.8, 24 GHz. Varies by ITU region.
- **TV white space**: reuse idle TV channels where allowed.

Band choice affects **range, bandwidth and antenna size**. Separate bands make filtering easy; overlapping bands risk interference.

### Modulation

- **PSK** (phase-shift keying): shift the carrier's phase; same frequency and amplitude.
  - **BPSK**: 2 phases (0°, 180°) → 1 bit/symbol.
  - **QPSK**: 4 phases → **2 bits/symbol** (00, 01, 10, 11).

{% include fig.html src="l16-modulation.svg" caption="BPSK carries bits in the phase; FSK carries them in the frequency." %}

- **FSK** (frequency-shift keying): two frequencies represent 0 and 1; same amplitude. **BLE uses GFSK** (Gaussian FSK), which smooths frequency transitions to keep the spectrum narrow.
- **OFDM** (orthogonal frequency-division multiplexing): split one channel into many **subcarriers**, each carrying its own bit group simultaneously (e.g. each subcarrier QPSK). Wider bandwidth → more subcarriers → higher data rate.

### Range and frequency

| | Lower frequencies (VLF, LF, MF, HF) | Higher frequencies (UHF, SHF, EHF) |
|:--|:--|:--|
| Range | Can travel farther | Obstacles absorb/block more |
| Propagation | **Ground wave** (LF/MF), **sky wave** (HF) | **Line of sight** often important |
| Penetration | Better through walls | Dense materials weaken the signal a lot |

### Antenna size

Antenna size is proportional to **wavelength**: $$ \lambda = c/f $$, and an antenna is typically $$ \lambda/2 $$ or $$ \lambda/4 $$.

{: .example }
> 2.4 GHz → λ = 12.5 cm → λ/4 ≈ 3.1 cm. 28 GHz → λ ≈ 1.07 cm. At mmWave, tiny antennas let many fit in a small area → **massive MIMO**. NFC uses coil antennas.

### Array element spacing

For a uniform linear array with spacing $$ d $$, the phase step for a signal at angle $$ \theta $$ from broadside is

$$ \psi = \frac{2\pi d}{\lambda}\sin\theta $$

Phase steps that differ by $$ 2\pi $$ give the **same** steering vector (ambiguity / grating lobes). Keeping $$ d \le \lambda/2 $$ limits $$ \psi $$ to $$ [-\pi, \pi] $$, so every angle in −90° … +90° is unique. At exactly λ/2 only the two end directions ±90° coincide.

### Why so many IoT networks?

New technologies fill gaps in the design space (range × rate × power); radio tech evolves fast; and **building radios into popular devices** drives adoption and lowers cost: Wi-Fi in laptops, Bluetooth Classic in phones (headsets), **BLE in smartphones (wearables)**.

## Bluetooth

Named after King Harald "Bluetooth" Gormsson, who united Danish tribes; the logo combines his runic initials.

- Short-range specs from the **Bluetooth SIG**: radios, protocols and profiles.
- **Bluetooth Classic (BR/EDR)**: ~10–100 m; 2.4 GHz ISM, **1 MHz** channel spacing, frequency hopping. **BR** 1 Mb/s GFSK; **EDR** 2 or 3 Mb/s PSK. Class 1 output up to 100 mW. Stack example (headset): profile = hands-free calling; protocols = connection and audio; radio = 2.4 GHz.

### Bluetooth Low Energy (BLE)

- Started as **"Wibree"** at Nokia (2006); part of the **Bluetooth 4.0** core spec.
- Spread via **smartphones as gateways** for wearables, fitness trackers, bikes, cars.
- Up to **2 Mb/s** (optional PHY), **months to years** of battery at ~100 kB/day, room-scale range (~10 m).
- New vs Classic: a largely new PHY; a new **advertising** mechanism for discovery and connection; **asynchronous connectionless MAC** for low-latency fast transactions; **GATT** to simplify devices and software; an **asynchronous client/server** data model. Designed for **small, discrete data**.

### BLE stack

```mermaid
flowchart TB
  APP["Application<br/>e.g. heart-rate app"]
  subgraph HOST["Host"]
    GAP["GAP<br/>discover, connect"]
    GATT["GATT<br/>services, characteristics"]
    ATT["ATT"]
    SMP["SMP<br/>pairing, keys"]
    L2["L2CAP<br/>channels"]
  end
  HCI["HCI: host ↔ controller boundary"]
  subgraph CTRL["Controller"]
    LL["Link Layer<br/>advertising, connections"]
    PHY["PHY<br/>2.4 GHz GFSK"]
  end
  APP --> GAP
  APP --> GATT
  GATT --> ATT
  ATT --> L2
  SMP --> L2
  GAP --> L2
  L2 --> HCI --> LL --> PHY
```


| Part | Layers | Role |
|:--|:--|:--|
| **Application** | Heart-rate app, etc. | Features |
| **Host** | GAP, GATT, ATT, SMP, L2CAP | Discovery, security, data access |
| — | **HCI** (host controller interface) | Boundary between host and controller |
| **Controller** | Link Layer, PHY | Radio |

### PHY

- 2.4 GHz ISM; **40 channels, 2 MHz spacing**, GFSK.
- **3 primary advertising channels: 37 (2402 MHz), 38 (2426 MHz), 39 (2480 MHz)**, placed to avoid the busiest Wi-Fi channels.
- **37 data channels** with **adaptive frequency hopping**.
- Classic does everything on hopping data channels; BLE uses **advertising (broadcast) + data (hopping)**.

{% include fig.html src="l16-ble-channels.svg" caption="BLE's 40 channels against Wi-Fi channels 1, 6 and 11." %}


### Advertising

An advertiser sends short packets on 37/38/39. Two uses:
1. **Connectable**: let others find the device and request a connection.
2. **Broadcast only**: share data (e.g. 31.5 °C) without connecting.

### Frequency hopping and AFH

- A connection changes data channel **every connection event**.
- Why: **coexistence** with Wi-Fi. A 20 MHz Wi-Fi channel covers about ten 2 MHz BLE channels; hopping avoids repeated hits on the same channel.
- **Adaptive frequency hopping (AFH)**: **exclude** channels with persistent interference and hop among the remaining ones.

{: .formula }
> Simple hopping model (Channel Selection Algorithm #1):
> $$ f_{n+1} = (f_n + \text{hop}) \bmod 37 $$
> Example: from channel 35, hop 5 → (35 + 5) mod 37 = **3**. With AFH, an index that lands on a bad channel is remapped to a good one.

### Link Layer

Responsibilities: advertising and scanning; creating and maintaining connections. Two cases:

- **Connected**: **central** (phone) starts the connection; **peripheral** (sensor) accepts. Packets flow both ways.
- **Broadcast only**: **broadcaster** advertises; **observers** listen without connecting; many observers can receive the same advert.

**Connection setup:** scanner listens → advertiser sends **ADV_IND** (connectable) → initiator sends **CONNECT_REQ** **on the same channel**. Discovery succeeds only when the scanner's **time and channel** both match the advertiser's.

```mermaid
sequenceDiagram
  participant S as Sensor (advertiser → peripheral)
  participant P as Phone (scanner → central)
  loop every advertising interval, on ch 37, 38, 39
    S->>P: ADV_IND (connectable)
  end
  Note right of P: phone scanning on the same channel
  P->>S: CONNECT_REQ (same channel)
  Note over S,P: connected: hop data channels each connection event
  P->>S: ATT read / write (GATT client)
  S-->>P: notifications (GATT server)
```


### Roles by stage

| Stage | Sending / offering | Listening / requesting |
|:--|:--|:--|
| Discovery | Advertiser | Scanner |
| Connection (legacy labels) | Slave | Master |
| GAP connection roles | **Peripheral** | **Central** |
| GATT data exchange | **Server** | **Client** |
| Broadcasting | Broadcaster | Observer |

Flow: advertise → connect → exchange GATT data.

### Host: GAP and GATT

- **GAP (Generic Access Profile)**: the BLE **control plane**: discover and connect, broadcast, establish secure connections.
- **GATT (Generic Attribute Profile)**: how data is **organised and exchanged** over a connection (e.g. Heart Rate Profile, Proximity Profile). Uses **ATT** as transport.
  - Client **reads/writes**; server sends **notifications** (no reply) or **indications** (client confirms) asynchronously.
  - Hierarchy: **Profile → Service → Characteristic → Descriptor**, each typed by a **UUID**.
  - **CCCD** (Client Characteristic Configuration Descriptor): the client writes it to **enable notifications/indications**.

An advertising packet capture shows: type **ADV_IND**, advertiser address, and advertising data (appearance, flags, Tx power, service UUID).

## BLE energy

Strategies: **low peak current**; **low energy** via small packets and **minimising duty cycle** while meeting latency needs.

The current profile is short active spikes (radio TX/RX) separated by long sleeps, repeating every **connection interval**.

{% include fig.html src="l16-ble-current.svg" caption="BLE energy comes from brief RX/TX bursts once per connection interval." %}


{: .formula }
> $$ I_{\text{avg}} = \frac{I_{\text{active}}\, t_{\text{active}} + I_{\text{sleep}}\,(T_{\text{CI}} - t_{\text{active}})}{T_{\text{CI}}} $$
> $$ \text{Energy per event} = V \cdot \int I\,dt, \qquad \text{Battery life} \approx \frac{\text{capacity (mAh)}}{I_{\text{avg}}\ (\text{mA})} $$

**TI CC2541** (app note AN092): legacy connection interval **7.5 ms – 4 s** in **1.25 ms** steps. Power modes: PM1 270 µA (4 µs wake-up), **PM2 1 µA** (sleep timer), PM3 0.5 µA (external wake). Supply 2.0–3.6 V. In one connection event, stage 4 is RX and stage 6 is TX.

{: .example }
> Active 15 mA for 2 ms every 1 s, sleep 1 µA:
> $$ I_{\text{avg}} = (15 \times 0.002 + 0.001 \times 0.998)/1 \approx 0.031 $$ mA.
> A 230 mAh coin cell lasts ≈ 230 / 0.031 ≈ 7400 h ≈ **10 months**. Lengthening the interval to 4 s cuts the average current about 4×.

ESP32: TX and RX draw far more current than sleep modes, so keep the radio off as much as possible.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l16" %}

## Check yourself

<details markdown="block">
<summary>1. Why are BLE advertising channels at 2402, 2426 and 2480 MHz?</summary>

They sit in the gaps around the common Wi-Fi channels 1, 6 and 11, so at least one advertising channel usually avoids Wi-Fi interference.
</details>

<details markdown="block">
<summary>2. Hop increment 7, current channel 33. Next channel (CSA#1)?</summary>

(33 + 7) mod 37 = 3.
</details>

<details markdown="block">
<summary>3. Notification vs indication?</summary>

Both are server-initiated updates. A notification gets no ATT response; an indication must be confirmed by the client, so it is reliable but slower.
</details>

<details markdown="block">
<summary>4. Why must array spacing be ≤ λ/2 for wide-angle steering?</summary>

Larger spacing lets phase steps exceed ±π, so two different angles give the same steering vector (grating lobes / ambiguity).
</details>
