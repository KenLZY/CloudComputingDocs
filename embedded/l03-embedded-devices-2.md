---
layout: default
title: "L3 · Embedded Devices II"
parent: Embedded Systems
nav_order: 2
---

# L3 · Embedded Devices II
{: .no_toc }

Serial I/O peripherals (UART, I²C, SPI), the CAN bus, and PWM.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Distinguish simplex, half-duplex and full-duplex links, and parallel vs serial interfaces.
> - Build a UART frame bit by bit and draw its timing diagram.
> - Explain how I²C addresses a slave and compute I²C transfer time including ACK bits.
> - Draw SPI timing in any of the four CPOL/CPHA modes, and wire a daisy chain.
> - Explain CAN differential signalling and run bitwise bus arbitration.
> - Compute average output voltage from a PWM duty cycle.

---

## Preliminaries

### Three transmission modes

| Mode | Direction | Example |
|:--|:--|:--|
| **Simplex** | One way, Tx → Rx only | Radio and TV broadcast |
| **Half-duplex** | Both ways, **not at the same time** | Walkie-talkies |
| **Full-duplex** | Both ways **simultaneously** | Telephone call |

```mermaid
flowchart LR
  subgraph F["Full-duplex"]
    direction LR
    A3["Tx/Rx"] <== "both at once" ==> B3["Tx/Rx"]
  end
  subgraph H["Half-duplex"]
    direction LR
    A2["Tx/Rx"] <-. "one way at a time" .-> B2["Tx/Rx"]
  end
  subgraph S["Simplex"]
    direction LR
    A1["Tx"] --> B1["Rx"]
  end
```


### Parallel vs serial

A **parallel** interface sends many bits at once over many wires; a **serial** interface sends one bit at a time over one data line. Serial is far more common today: fewer pins, no skew between wires, and it can be clocked much faster.

## UART (Universal Asynchronous Receiver/Transmitter)

**Goal:** simple point-to-point link between MCUs, sensors and modules.

- **Full duplex**: separate Tx and Rx lines; Tx of A connects to Rx of B and vice versa.
- **Asynchronous**: **no clock line**. Both sides must agree beforehand on the **baud rate** (bits/s; common values 4800, 9600, 19200, 57600, 115200), data length, parity and stop bits.
- Components: transmitter, receiver, **baud-rate generator**.

### Frame format

The idle line is **high**. Each frame is:

| Field | Bits | Value |
|:--|:--|:--|
| Start bit | 1 | **0** (falling edge marks the frame start) |
| Data bits | 5–9 | **LSB first** |
| Parity bit (optional) | 1 | Even or odd parity |
| Stop bit(s) | 1 (or 2) | **1** |

High voltage = 1, low voltage = 0.

{% include fig.html src="l03-uart-frame.svg" caption="UART frame for 'a': idle high, start bit 0, data LSB first, even parity, stop bit 1." %}


{: .example }
> **HW1 Q1 style — send `'a'` with 7 data bits, even parity, 1 stop bit.**
>
> `'a'` = 0x61 = `110 0001` (7 bits, MSB→LSB).
> Sent LSB first: `1 0 0 0 0 1 1`.
> Number of 1s = 3 (odd) → **even parity bit = 1** to make the total even.
>
> Line sequence: `idle(1)` · `0` (start) · `1 0 0 0 0 1 1` (data) · `1` (parity) · `1` (stop) · `idle(1)`.
>
> Each bit lasts $$ 1/\text{baud} $$ seconds, e.g. 8.68 µs at 115200 baud. The frame is 10 bits long.

**Pros:** simple, widely supported, no clock wire. **Cons:** one-to-one only; strict pre-agreement on settings.

**Uses:** serial console for configuring/debugging, PLCs and industrial sensors, GPS and Bluetooth modules.

## I²C (Inter-Integrated Circuit)

- Philips (now NXP), 1982. **Synchronous**, **multi-master, multi-slave**, packet switched.
- Design goals: **simplicity and low cost**.
- **Two wires**: **SDA** (serial data) and **SCL** (serial clock).
- Speeds: 100 kbps (standard), 400 kbps (fast), up to 5 Mbps (ultra-fast).
- **Open-drain** outputs, so **pull-up resistors** are required. Any device can pull a line low; nobody drives it high.
- **ACK** bit after every byte.
- Uses: low-speed ADC/DAC, small OLED/LCD, configuration/monitoring, RTCs, NVRAM.

### How it works

- Data on SDA is **sampled while SCL is high**; SDA may only change while SCL is low.
- **START**: SDA falls while SCL is high. **STOP**: SDA rises while SCL is high.
- After START, the master sends the **7-bit address + R/W̄ bit** (8 bits), then the addressed slave pulls SDA low for one **ACK** bit.
- Each data byte (8 bits) is followed by an ACK (or NACK) bit: **9 clock cycles per byte**.
- 10-bit addressing also exists (sent across two address bytes).

{% include fig.html src="l03-i2c-timing.svg" caption="I²C: SDA may only change while SCL is low; START and STOP are the exceptions." %}


{: .example }
> **HW1 Q2 style — time to send 10 data bytes at 100 kHz.**
>
> Address frame: 7-bit address + R/W̄ + ACK = **9 bits** (sent once).
> Each data byte: 8 bits + ACK = **9 bits** → 10 × 9 = **90 bits**.
> Total ≈ 9 + 90 = **99 clock cycles** (plus START/STOP conditions).
>
> $$ t \approx \frac{99}{100\,000\ \text{Hz}} = 0.99\ \text{ms} $$
>
> Effective data rate = 80 bits / 0.99 ms ≈ 80.8 kbps, lower than the 100 kHz clock because of the address and ACK overhead.

**Pros:** only two wires; many devices on one bus; synchronous. **Cons:** slower than SPI; short (on-board) distances; no built-in error checking; possible **address conflicts**.

## SPI (Serial Peripheral Interface)

- Motorola, 1980. **Synchronous**, **full duplex**, **single master**.
- Four lines:
  - **SCLK** — serial clock (from master)
  - **MOSI** — Master Out, Slave In
  - **MISO** — Master In, Slave Out
  - **CS / SS** — chip select, **active low**; one per slave
- **No ACK**, no addressing (chip select picks the slave), no fixed top speed (10 Mbps+).
- Dual and Quad SPI use 2 or 4 data lines but are **half duplex**.
- Uses: SD cards, LCDs, flash memory, sensors, MCU-to-MCU links.

### Timing and modes

Transmission starts when **CS goes low**. Master and slave each shift out one bit per clock (MSB first in the slide example), so they **exchange** a byte: in the example the master sends `0xA5` on MOSI while the slave returns `0xBA` on MISO. When CS is high, MISO is high-impedance (Hi-Z).

{% include fig.html src="l03-spi-mode0.svg" caption="SPI Mode 0 exchange: master sends 0xA5 on MOSI while the slave returns 0xBA on MISO." %}


| Mode | CPOL | CPHA | Clock idle | Sample on | Shift on |
|:--|:--|:--|:--|:--|:--|
| 0 | 0 | 0 | Low | Rising edge | Falling edge |
| 1 | 0 | 1 | Low | Falling edge | Rising edge |
| 2 | 1 | 0 | High | Rising edge | Falling edge |
| 3 | 1 | 1 | High | Falling edge | Rising edge |

{: .exam }
> The slide asks you to **redraw the Mode 0 diagram for Mode 1**: keep the clock idling low, but now data changes on the **rising** edge and is sampled on the **falling** edge, so every data transition moves half a clock period later.

### Multiple slaves

- **Regular (independent) mode**: one CS line per slave; SCLK, MOSI and MISO shared.
- **Daisy chain**: one shared CS. Master MOSI → SDI of slave 1; SDO of slave 1 → SDI of slave 2; …; SDO of the last slave → master MISO. Data shifts through every slave like a long shift register (e.g. LED drivers, or monitors chained by one cable).

```mermaid
flowchart LR
  M["Master"] -- "MOSI" --> S1["Slave 1<br/>SDI → SDO"]
  S1 -- "SDO1 → SDI2" --> S2["Slave 2<br/>SDI → SDO"]
  S2 -- "SDO2 → SDI3" --> S3["Slave 3<br/>SDI → SDO"]
  S3 -- "SDO3 → MISO" --> M
  M -. "SCLK + one shared CS to all" .-> S2
```
<p class="figcap">SPI daisy chain: data shifts through every slave like one long shift register.</p>


{: .example }
> **HW1 Q3 idea — daisy chain timing.** Slaves can be:
> - **Store-and-forward**: slave 1 holds a whole byte, and only passes it on during the next byte period. To reach slave *n*, the master shifts *n* bytes.
> - **1-bit pass-through**: each bit appears at SDO one clock after it entered SDI, so SDO1 is SDI1 delayed by one clock.

**Pros:** fast; full duplex; simple direct connection; separate CS per slave. **Cons:** more pins than I²C; no error checking; no ACK; scales poorly with many slaves.

### Summary table

| | UART | I²C | SPI |
|:--|:--|:--|:--|
| Synchronous? | Async | Sync | Sync |
| Selecting a device | One-to-one | Address | Chip-select pin |
| A → B | A's Tx → B's Rx | Master "write" | MOSI |
| B → A | B's Tx → A's Rx | Master "read" | MISO |
| Wires | 2 (Tx, Rx) | 2 (SDA, SCL) | 4 (+1 CS per slave) |
| Duplex | Full | Half | Full |
| ACK | No | Yes | No |

## CAN (Controller Area Network)

- Developed by **Bosch** to connect car **ECUs** (electronic control units: engine, airbags, audio…).
- **Robust, multi-master, asynchronous** broadcast bus. An ECU broadcasts a message; other ECUs check it and decide to accept or ignore.
- Advantages: simple and low cost, easy access (one point to reach all ECUs), extremely robust, efficient.

### Physical layer

- Two-wire **twisted pair**: CAN High and CAN Low. No standard connector (DB9 is common; OBD2, J1939, M12 adapters; contactless induction readers).
- **Differential signalling**: the receiver looks at $$ V_{\text{CANH}} - V_{\text{CANL}} $$.
  - **Dominant (logic 0)**: CANH ≈ 3.5 V, CANL ≈ 1.5 V → difference ≈ **2 V**.
  - **Recessive (logic 1)**: both ≈ 2.5 V → difference ≈ **0 V**.
  - Thresholds: > 0.9 V read as dominant, < 0.5 V as recessive.
- **Noise immunity**: a ground shift or an electrical spike hits both wires equally, so the **difference is unchanged**.

{% include fig.html src="l03-can-differential.svg" caption="CAN dominant vs recessive bits on CAN High and CAN Low." %}


### Bit timing

No clock line. Receivers synchronise using edges in the data:
- **Hard synchronisation** at the first recessive → dominant edge (start of frame, SOF).
- **Resynchronisation** at later recessive → dominant edges during the frame.

### Link layer: bus arbitration

The **identifier** is both the message ID and the bus-access priority. **Smaller ID = higher priority.** The bus behaves as a **wired-AND**: if anyone sends 0 (dominant), the bus reads 0.

Each node sends its ID bit by bit while listening. If a node sends 1 but reads 0, it has lost and stops transmitting (it becomes a listener and retries next round). The winner then transmits its data exclusively.

{: .example }
> IDs: ID1 = `11111101`, ID2 = `11010110`, ID3 = `11011011`.
>
> | Bit | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
> |:--|:--|:--|:--|:--|:--|:--|:--|:--|
> | ID1 | 1 | 1 | **1** | | | | | |
> | ID2 | 1 | 1 | 0 | 1 | **0** | 1 | 1 | 0 |
> | ID3 | 1 | 1 | 0 | 1 | **1** | | | |
> | Bus | 1 | 1 | 0 | 1 | 0 | 1 | 1 | 0 |
>
> ID1 drops out at bit 3, ID3 at bit 5. **ID2 wins** (it is the smallest number). Note: priority belongs to the **message**, not the device.

{% include fig.html src="l03-can-arbitration.svg" caption="Each node listens while sending; a node that sends 1 but reads 0 stops and retries later." %}


### Higher layers

Application protocols such as **OBD2** read diagnostic trouble codes (DTCs, which explain the check-engine light) and real-time data (RPM, fuel level).

## PWM (Pulse Width Modulation)

**Problem:** you want variable LED brightness or motor speed, but the board only has a fixed supply and no sliding resistors.

**Idea (water faucet analogy):** switch the supply fully on and off quickly. The fraction of time it is on sets the average power delivered.

$$ \text{duty cycle} = \frac{t_{\text{on}}}{T},\qquad V_{\text{out}} = V_{\text{in}} \times \text{duty cycle} $$

{: .example }
> 3.3 V supply, 25% duty cycle → average 0.825 V.

{% include fig.html src="l03-pwm.svg" caption="The same 3.3 V supply at 25%, 50% and 75% duty cycle." %}


**PWM vs an analog voltage controller:** higher power efficiency (the switch is either fully on or fully off, so little is lost as heat), faster response, simpler circuits.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l03" %}

## Check yourself

<details markdown="block">
<summary>1. Build the UART frame for 'C' (0x43) with 8 data bits, odd parity, 1 stop bit.</summary>

0x43 = `0100 0011`. LSB first: `1 1 0 0 0 0 1 0`. Three 1s → odd already → odd parity bit = 0.
Line: start `0`, data `1 1 0 0 0 0 1 0`, parity `0`, stop `1`.
</details>

<details markdown="block">
<summary>2. How long to read 4 bytes from an I²C sensor at 400 kHz?</summary>

Address + R/W̄ + ACK = 9 bits; 4 × 9 = 36 bits; total ≈ 45 bits → 45 / 400 000 ≈ 112.5 µs.
</details>

<details markdown="block">
<summary>3. Why does CAN use differential signalling?</summary>

Noise and ground shifts affect both wires the same way, so the difference between CANH and CANL (which carries the bit) is unchanged. This makes it robust in electrically noisy vehicles.
</details>

<details markdown="block">
<summary>4. Three CAN messages with IDs 0x3, 0x5, 0x7 contend. Which wins and in which bit does each loser drop out (3-bit IDs)?</summary>

0x3 = 011, 0x5 = 101, 0x7 = 111. Bit 1: 0x3 sends 0, others send 1 → bus 0 → 0x5 and 0x7 drop out. 0x3 wins.
</details>

<details markdown="block">
<summary>5. Why is SPI faster than I²C?</summary>

Push-pull drivers instead of open-drain with pull-ups (sharper edges), no addressing or ACK overhead, full duplex, and no protocol speed cap.
</details>
