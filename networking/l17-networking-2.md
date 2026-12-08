---
layout: default
title: "L17 · Networking for IoT II"
parent: IoT Networking
nav_order: 2
---

# L17 · Networking for IoT II
{: .no_toc }

The BLE host stack byte by byte (ATT, SMP, L2CAP, HCI), wireless mesh networks, and route metrics from hop count to ETX and ETT.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Decode ATT Read, Write and Notification messages in hex, including little-endian handles.
> - Explain SMP pairing, the LTK, session keys and bonding.
> - Explain how L2CAP multiplexes ATT and SMP using CIDs, and decode an L2CAP frame.
> - Trace a sensor reading through ATT → L2CAP → HCI → radio.
> - Explain mesh networking: relays, hops, gateways, managed flooding with TTL.
> - Compare route metrics: hop count, bottleneck delivery, end-to-end delivery, ETX, ETT.

---

## BLE host and controller

| Protocol | Role |
|:--|:--|
| **ATT** (Attribute Protocol) | Reads, writes and updates attribute values (client ↔ server) |
| **SMP** (Security Manager Protocol) | Pairing; creates a shared secret for **encryption** |
| **L2CAP** (Logical Link Control and Adaptation Protocol) | Separates traffic into **logical channels** over one connection |
| **HCI** (Host Controller Interface) | Connects host and controller **inside one device**: commands, events, data |

### Heart Rate Service recap

- **Attribute handle**: identifies an attribute on this server, written in hex (`0x`). Two hex digits = one byte.
- **UUID**: identifies a service or characteristic **type**.
- **CCCD**: read to check the notification setting; **write to change** it.

Example handles used below: Heart Rate Measurement value `0x8002`, its CCCD `0x8003`, Body Sensor Location `0x8005`.

{: .key }
> **Little-endian**: the **low byte goes first**. Handle `0x8005` is sent as `05 80`; value `0x0001` as `01 00`.

### ATT Read: Body Sensor Location

| Message | Bytes | Meaning |
|:--|:--|:--|
| Read Request (phone → sensor) | `0A` `05 80` | opcode 0x0A, handle 0x8005 |
| Read Response (sensor → phone) | `0B` `02` | opcode 0x0B, value 0x02 = **wrist** |

The **opcode** (first byte) identifies the message type.

### ATT Write: enable notifications

| Message | Bytes | Meaning |
|:--|:--|:--|
| Write Request | `12` `03 80` `01 00` | opcode 0x12, CCCD handle 0x8003, value 0x0001 = notifications on |
| Write Response | `13` | write succeeded |

### ATT Notification: heart rate

| Bytes | Meaning |
|:--|:--|
| `1B` | opcode: Handle Value Notification |
| `02 80` | handle 0x8002 (Heart Rate Measurement) |
| `00` | flags: 8-bit heart rate, no optional fields |
| `48` | 0x48 = **72 bpm** |

No ATT confirmation is sent for a notification.

### Security Manager and pairing

- **Session key**: a shared secret for **one connection**; the sender encrypts and the receiver decrypts with it.
- **LE Secure Connections pairing** generates a **Long Term Key (LTK)**; the Link Layer derives the session key from the LTK.
- **Bonding**: both sides **save the LTK**. On reconnect they derive a **fresh session key** from the stored LTK without re-pairing.

```mermaid
sequenceDiagram
  participant P as Phone
  participant S as Sensor
  P->>S: ATT Write CCCD 0x8003 = 0x0001
  S-->>P: Error: Insufficient Authentication (0x05)
  P->>S: SMP Pairing Request
  S-->>P: SMP Pairing Response
  Note over P,S: LE Secure Connections → LTK → session key, link encrypted
  P->>S: ATT Write CCCD 0x8003 = 0x0001 (retry)
  S-->>P: Write Response (0x13)
  S-->>P: Notification: 72 bpm
```
<p class="figcap">The protected-subscription example: pair, encrypt, retry the write.</p>


{: .example }
> **Protected subscription.** The phone writes `0x0001` to CCCD 0x8003 but the sensor requires encryption. First connection, no keys yet → sensor returns error **Insufficient Authentication (0x05)** → devices **pair and encrypt** → phone **retries the same write** → Write Response `0x13` → notifications start.

### L2CAP

Carries several host protocols over **one** BLE connection:
- **Logical channel** = a separate message path on the same connection.
- **Multiplexing**: ATT and SMP use different channels, identified by the **channel identifier (CID)** in each packet.
  - **ATT → CID 0x0004**
  - **SMP → CID 0x0006**
- The receiver reads the CID, strips the header, and delivers the payload to ATT or SMP.

{: .example }
> **ATT notification inside L2CAP**
>
> `05 00` `04 00` `1B 02 80 00 48`
>
> - Length = `05 00` → 0x0005 = 5-byte payload
> - CID = `04 00` → 0x0004 = ATT
> - Payload = the 5-byte notification above
>
> The 4-byte header has two 2-byte little-endian fields.

### HCI

The standard interface between host and controller inside a device:
- Host → controller: **commands** (e.g. start advertising).
- Controller → host: **events** (status, results).
- **Data** in both directions.

### One reading across the stack

```mermaid
flowchart LR
  subgraph SEN["Sensor builds the message"]
    direction TB
    A1["ATT notification<br/>1B 02 80 00 48"] --> L1["L2CAP adds length + CID 0x0004<br/>05 00 04 00 1B 02 80 00 48"] --> H1["HCI data → controller"]
  end
  subgraph PH["Phone recovers the reading"]
    direction TB
    H2["controller → HCI data"] --> L2["L2CAP reads CID 0x0004<br/>strips header"] --> A2["ATT payload → app shows 72 bpm"]
  end
  SEN == "radio packet" ==> PH
```


**Sensor:** 72 bpm → ATT notification → L2CAP (add CID) → HCI data → controller → **radio packet** →
**Phone:** controller → HCI data → L2CAP (read CID) → ATT notification → app shows **72 bpm**.

## Wireless mesh networks

**Mesh**: some devices **forward** messages for others. A **relay** forwards another device's message; several short links reach beyond a single radio link. Examples: office lighting, community Internet.

- **Neighbours** communicate over direct links.
- A **hop** is one transfer between neighbours.
- A **gateway** links the mesh to another network.
- **Alternate paths** bypass failed links.
- **Airtime** = time spent transmitting.

| Layout | Description |
|:--|:--|
| **Access network** | Devices join an AP or base station (infrastructure Wi-Fi, cellular) |
| **Direct link** | Two devices, no relay (BLE sensor ↔ phone) |
| **Ad hoc mesh** | Direct links without a fixed AP; relays make **multi-hop** paths |

Examples: **Mesh Wi-Fi** (APs relay to the Internet gateway), **Bluetooth Mesh** (hallway switch → group of lights via relays), **mesh sensor networks** (readings carried across a site).

### Why mesh?

- **Extended range** with short hops.
- **Redundancy and self-healing**: if a relay fails, an alternate path carries traffic.
- **Flexible deployment**: routing picks links; **scheduling** decides when to transmit (better spectrum use).

### Bluetooth Mesh lighting (Silvair office retrofit)

Occupancy and daylight sensors guide light levels. A switch sends a **dim** command to a **group address** shared by several lights.


```mermaid
flowchart LR
  SW["Switch<br/>TTL = 3"] --> RA["Relay A<br/>TTL → 2"]
  SW --> RB["Relay B<br/>TTL → 2"]
  RA --> L1["Light 1<br/>acts"]
  RA --> L2["Light 2<br/>acts on first copy"]
  RB --> L2
  RB -. "duplicate ignored" .-> L2
```
<p class="figcap">One dim command to a group address reaches every light; duplicates are dropped.</p>

**Managed flooding:**
- Selected relays **rebroadcast**.
- **TTL** (time to live) = hop limit in the message; each relay **decrements TTL by 1** before forwarding (3 → 2 …).
- Nodes **ignore copies already seen**: act on the first, discard duplicates.

### NYC Mesh

Home router → rooftop radio → line-of-sight link to a **hub** → hubs interconnect by radio or fibre → **supernodes** with Internet connections (e.g. Supernode 10 at 111 8th Ave, Manhattan).

## Routing in a mesh

- **Routing** chooses a path (A–B–D vs A–C–D).
- **Forwarding** moves a packet **one hop** to the **next hop**.

### What makes wireless routing hard?

- **Power**: forwarding drains batteries; a relay may sleep.
- **Changing neighbours**: movement or weak signals.
- **Shared, variable links**: interference, packet loss, **asymmetric** delivery (A→B ≠ B→A).
- **QoS** targets: reliability, minimum throughput, maximum delay.

### Routing as a graph

Nodes = devices, edges = usable links, **weight** = cost of using a link. Route metric = **sum of link weights**. **Dijkstra** finds the lowest-total path.

{: .example }
> S–A–D costs 3 + 2 = 5; S–B–C–D costs 1 + 2 + 1 = 4 → Dijkstra picks **S–B–C–D**. The question is what the weights should measure.

### Shared spectrum

{% include fig.html src="l17-airtime.svg" caption="When hops take turns on one channel, each extra hop cuts throughput." %}


Nearby wireless hops **share a channel** and defer to each other. If only one hop can transmit per slot:

| Route | Wired throughput | Wireless throughput |
|:--|:--|:--|
| 1 hop | 1 | 1 |
| 2 hops | 1 | ½ |
| 3 hops | 1 | ⅓ |

### Approach 1: Hop count

Every link weight = 1. Ignores link quality: short routes may use long, lossy links.

### Data and ACKs

Data goes forward, **ACK** goes back. With asymmetric links, both directions matter.

### Comparing routes: example network

Links: **A→B 100%**, **B→C 50%**, **A→D 51%**, **D→C 51%** (delivery ratio = received / sent).

| Metric | A–B–C | A–D–C | Picks |
|:--|:--|:--|:--|
| **Bottleneck** (min link ratio) | min(1.00, 0.50) = 50% | min(0.51, 0.51) = 51% | A–D–C |
| **End-to-end delivery** (one try per hop, multiply) | 1.00 × 0.50 = 50% | 0.51 × 0.51 = 26% | A–B–C |
| **Expected attempts** (with retries, sum 1/d) | 1 + 2 = **3.00** | 1.96 + 1.96 = **3.92** | **A–B–C** |
| Throughput ≈ 1 / attempts | 0.333 pkt/slot | 0.255 pkt/slot | A–B–C |

### Approach 4: ETX (Expected Transmission Count)

Choose the route with the **fewest expected transmissions per delivered packet**, including the first attempt and retries.

{: .formula }
> $$ \text{ETX}_{\text{link}} = \frac{1}{d_f \times d_r} $$
> $$ d_f $$ = forward (data) delivery ratio, $$ d_r $$ = reverse (ACK) delivery ratio.
> $$ \text{ETX}_{\text{route}} = \sum_{\text{links}} \text{ETX}_{\text{link}}, \qquad \text{throughput} \approx \frac{1}{\text{ETX}_{\text{route}}}\ \text{packets/slot} $$

| Data delivery (ACKs perfect) | Link ETX | Throughput |
|:--|:--|:--|
| 100% | 1 | 1.000 |
| 50% | 2 | 0.500 |
| 33% | 3 | 0.333 |

**What ETX explains:** loss and asymmetry raise attempts; it estimates throughput on short paths whose hops share airtime.
**What it leaves out:** delivery varies with interference, time and load; **bit rate and packet size** affect airtime; **spatial reuse** (distant links transmitting together) can raise throughput.

### ETT (Expected Transmission Time)

Adds link **data rate**: airtime per delivered packet including retries.

{: .formula }
> $$ \text{ETT}_{\text{link}} = \text{ETX}_{\text{link}} \times \frac{S}{B} $$
> $$ S $$ = packet size (bits), $$ B $$ = link bit rate (bits/s). Route ETT = sum of link ETTs. Latency also includes waiting.

{: .example }
> Same network with rates **A→B 2 Mb/s, B→C 5 Mb/s, A→D 4 Mb/s, D→C 20 Mb/s**; 20-byte packet = 160 bits.
>
> Airtime per attempt: A→B 80 µs, B→C 32 µs, A→D 40 µs, D→C 8 µs.
>
> | Route | ETX | ETT |
> |:--|:--|:--|
> | A–B–C | 1/1.00 + 1/0.50 = 3.00 | 80/1.00 + 32/0.50 = **144 µs** |
> | A–D–C | 1/0.51 + 1/0.51 ≈ 3.92 | 40/0.51 + 8/0.51 ≈ **94.1 µs** |
>
> **A–B–C needs fewer attempts, but A–D–C uses less airtime**, so ETT picks A–D–C.

{% include fig.html src="l17-etx-ett.svg" caption="The ETX/ETT example network: ETX prefers A–B–C, ETT prefers A–D–C." %}


---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l17" %}

## Check yourself

<details markdown="block">
<summary>1. Decode `12 03 80 02 00`.</summary>

ATT Write Request to handle 0x8003 (CCCD) with value 0x0002, which enables indications.
</details>

<details markdown="block">
<summary>2. An L2CAP frame begins `07 00 06 00`. Payload length and destination?</summary>

7 bytes, CID 0x0006 → SMP.
</details>

<details markdown="block">
<summary>3. Link with d_f = 0.8, d_r = 0.5. ETX?</summary>

1 / (0.8 × 0.5) = 2.5.
</details>

<details markdown="block">
<summary>4. Why can hop count choose a bad route?</summary>

It treats every link as equal. Fewer hops often means longer, lossier links that need many retries, while a longer path of strong links can deliver more.
</details>
