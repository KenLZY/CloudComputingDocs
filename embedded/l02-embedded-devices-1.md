---
layout: default
title: "L2 · Embedded Devices I"
parent: Embedded Systems
nav_order: 1
---

# L2 · Embedded Devices I
{: .no_toc }

Processors, computer architecture, memory, and a first look at I/O, using the ESP32 as the running example.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Define an embedded system and explain why it is resource constrained.
> - Compare an MCU with an MPU.
> - Distinguish von Neumann from Harvard architecture, and RISC from CISC.
> - Describe the four integration levels of the ESP32 board (core → chip → module → dev board).
> - Compare SRAM, DRAM, PSRAM, NVRAM, ROM, EEPROM and Flash.
> - Read the ESP32 memory map and explain why code executed from flash is cached.
> - Compute the bandwidth gap between on-chip SRAM and off-chip QSPI memory.

---

## What is an embedded system?

An embedded system is a **purpose-built** combination of hardware and software that serves one specific, dedicated application. Because it is built for one job, the design aims to **minimise cost, size and energy**, so the system is **resource constrained**.

Every embedded system contains three things: a **processor**, **memory**, and **I/O**.

## Processor types: MCU vs MPU

| | Microprocessor (MPU) | Microcontroller (MCU) |
|:--|:--|:--|
| Use case | General purpose, strong processing, balanced power | Application specific, low power, low latency |
| Architecture | Needs external components (RAM, storage, peripherals); multi-core, high clock, advanced ISA; can be heterogeneous (big.LITTLE) | Single chip: processor + memory + I/O |
| Optimised for | Throughput | Latency (real-time) |
| Memory | On-chip cache | On-chip flash (usually) |
| Peripherals | None built in | Specialised peripherals |
| Software | Full OS | Bare-metal or RTOS |
| Examples | Desktops, laptops, servers | Thermometer, coffee maker, washing machine |

{: .key }
> Think of an MPU as **a processor** and an MCU as **a whole controller / computer on one chip**.

## Computer architecture

A programmable computer separates the **processor** from **memory**. The processor fetches instructions from memory; its registers (program counter **PC**, instruction register **IR**, general-purpose registers) hold instructions and data while it works.

A **bus** is the communication system that moves data between components. There are **data buses** and **address buses**.

### Classification 1: do instructions and data share memory and buses?

- **von Neumann**: one memory holds both instructions and data, with **a single set** of address/data buses between processor and memory.
- **Harvard** (named after the Harvard Mark I): **separate** memories for instructions and data, with **two sets** of buses, which gives **greater memory bandwidth** because an instruction fetch and a data access can happen at the same time.

{% include fig.html src="l02-vonneumann-harvard.svg" caption="von Neumann shares one memory and bus; Harvard splits instruction and data paths." %}


### Classification 2: instruction set architecture (ISA)

| RISC (Reduced Instruction Set Computer) | CISC (Complex Instruction Set Computer) |
|:--|:--|
| Compact, uniform instructions, which makes **pipelining** easy ("like Tetris": same-shaped blocks fit together) | Many addressing modes, long and variable instructions |
| More lines of code, so a **larger memory footprint** | **High code density** |
| Compilers can optimise effectively | Embedded code often needs manual assembly optimisation |

### Where real processors sit

| | von Neumann | Harvard |
|:--|:--|:--|
| **CISC** | Intel desktop CPUs | rare |
| **RISC** | ARM Cortex-A, some RISC-V | **Most microcontrollers** (ARM Cortex-M4, ESP32's Xtensa LX6) |

## The ESP32 as an example

### Integration levels

The MakePython ESP32 board in the course kit shows four levels of integration:

| Level | Component | Notes |
|:--|:--|:--|
| 0 | **Xtensa 32-bit LX6** microprocessor core | IP core from Cadence Tensilica |
| 1 | **ESP32-D0WD chip** (System-on-a-Chip, SoC) | Espressif, TSMC 40 nm, 5 mm × 5 mm, ~US$1 |
| 2 | **ESP32-WROVER-B module** (System-on-Module, SoM) | 31.4 × 18 mm, ~US$5; adds 4 MB SPI flash, 8 MB PSRAM, 40 MHz crystal, PCB antenna |
| 3 | **MakePython development board** | Makerfabs, 70 × 32.6 mm, ~US$15; adds 1.3-inch OLED, USB, pin headers |

{% include fig.html src="l02-esp32-levels.svg" caption="The four integration levels of the course's ESP32 board, from CPU core to development board." %}


Pin counts shrink as you go up: the SoC has 49 pins, the WROVER module 39, the MakePython board 32. Pins can be **reused** (multiplexed) for different functions.

### The ESP32 chip contains

- 2 × Xtensa LX6 cores, 448 KB ROM, 520 KB SRAM
- RTC with 16 KB SRAM and an **ULP (ultra-low-power) co-processor**
- 1 Kb eFuse, Hall sensor, crypto accelerator, Wi-Fi/Bluetooth radio
- Peripherals: GPIO, ADC, DAC, SD/SDIO/MMC, UART, I²C, I²S, PWM, SPI

### ESP32 processor

- Xtensa LX6: **RISC** ISA, **Harvard** architecture, 4 GB (32-bit) address space for both the data bus and the instruction bus, up to **240 MHz**.
- Two cores: a **protocol core** (Wi-Fi/BT stack) and an **application core**.

### MCU evolution

| Bus width | Example chip | Board | Spec |
|:--|:--|:--|:--|
| 4-bit | TI TMS 1000 (1974) | — | 1 KB ROM, 256 b RAM |
| 8-bit | AVR ATmega328P | Arduino Uno Rev3 | 20 MHz, 32 KB flash, 2 KB SRAM |
| 16-bit | TI MSP430G2553 | MSP-EXP430G2ET | 16 MHz, 16 KB flash, 512 B SRAM |
| 32-bit | NXP Kinetis KL26Z (Cortex-M0+) | micro:bit | 48 MHz, 128 KB flash, 16 KB SRAM |
| 32-bit | STM32F103C8T6 (Cortex-M3) | "Blue pill" | 72 MHz, 128 KB flash, 20 KB SRAM |
| 32-bit | ESP32-D0WD (Xtensa LX6) | ESP32 dev board | 240 MHz, 448 KB ROM, off-chip flash, 520 KB SRAM |

## Memory

### "RAM" family

- **SRAM (static RAM)**: 6 transistors per bit, **no refresh**, holds data as long as power is on. Very fast, expensive in silicon area, low density. Used for CPU caches and high-speed registers.
- **DRAM (dynamic RAM)**: 1 transistor + 1 capacitor per bit. The capacitor leaks, so it needs **periodic refresh** (hence "dynamic"). Slower than SRAM, higher density, cheaper. Used as main memory.
- **PSRAM (pseudo-static RAM)**: DRAM with a **built-in self-refresh** circuit, so it behaves like SRAM to the user. Used in IoT, mobile, MP3 players, consoles.
- **NVRAM (non-volatile RAM)**, e.g. **FeRAM** (ferroelectric RAM) in smart cards and RFID.

#### SRAM vs DRAM

| | SRAM | DRAM |
|:--|:--|:--|
| Cell | 6 transistors | 1 transistor + 1 capacitor |
| Refresh | No | Yes (charge leaks) |
| Speed | Faster | Slower (refresh cycles) |
| Active power | Lower (no refresh) | Higher (refresh) |
| Standby power | Higher (must hold state) | Lower leakage |
| Density | Lower | Higher |

### "ROM" family

ROM was traditionally non-volatile and read-only. Modern variants are rewritable:

- **PROM**: programmable once.
- **EEPROM (E²PROM)**: electrically erasable, **byte-level** erase.
- **Flash**: high speed and density but a **larger erase block**.

### Summary table

| Memory | Volatile? | Speed | Cost | Typical use |
|:--|:--|:--|:--|:--|
| DRAM | Yes | Fast | Low | General-purpose storage |
| SRAM | Yes | Very fast | High | High-speed cache |
| PSRAM | Yes | Moderate | Moderate | Expanded storage |
| NVRAM | No | Slow | Moderate | Settings, states |
| ROM | No | Slow | Low | Firmware |
| EEPROM | No | Moderate | Moderate | Config data |

### ESP32 memory

**Embedded (on-chip):**
- 448 KB internal ROM (ROM0 384 K + ROM1 64 K)
- 520 KB internal SRAM (SRAM0 192 K + SRAM1 128 K + SRAM2 200 K)
- 8 KB RTC FAST memory, 8 KB RTC SLOW memory (both SRAM)
- **No on-chip flash**

**External (via QSPI):** up to 16 MB off-chip flash and up to 8 MB off-chip SRAM (PSRAM).

### Bandwidth: on-chip vs off-chip

{: .example }
> **Internal SRAM**: 32-bit bus at 240 MHz
> $$ 32\ \text{bit} \times 240\ \text{MHz} = 7680\ \text{Mb/s} = 960\ \text{MB/s} $$
>
> **Quad-SPI PSRAM / flash** (they share the same QSPI bus): 4-bit at 80 MHz
> $$ 4\ \text{bit} \times 80\ \text{MHz} = 320\ \text{Mb/s} = 40\ \text{MB/s} $$
>
> The on-chip memory is **24× faster**. The slides ask: *how do we hide this gap?* → **cache**.

{% include fig.html src="l02-bandwidth.svg" caption="Internal SRAM vs QSPI-attached flash/PSRAM bandwidth." %}


### Memory address map (key ranges)

Data bus:

| Range | Size | Target |
|:--|:--|:--|
| `0x3FF8_0000`–`0x3FF8_1FFF` | 8 KB | RTC FAST (PRO_CPU only) |
| `0x3FF9_0000`–`0x3FF9_FFFF` | 64 KB | Internal ROM 1 |
| `0x3FFA_E000`–`0x3FFD_FFFF` | 200 KB | Internal SRAM 2 (DMA) |
| `0x3FFE_0000`–`0x3FFF_FFFF` | 128 KB | Internal SRAM 1 (DMA) |

Instruction bus:

| Range | Size | Target |
|:--|:--|:--|
| `0x4000_0000`–`0x4005_FFFF` | 384 KB | Internal ROM 0 |
| `0x4007_0000`–`0x4007_FFFF` | 64 KB | Internal SRAM 0 — **cache** |
| `0x4008_0000`–`0x4009_FFFF` | 128 KB | Internal SRAM 0 |
| `0x400A_0000`–`0x400B_FFFF` | 128 KB | Internal SRAM 1 |
| `0x400C_0000`–`0x400C_1FFF` | 8 KB | RTC FAST (PRO_CPU only) |

Data/instruction: `0x5000_0000`–`0x5000_1FFF`, 8 KB RTC SLOW.

{: .key }
> SRAM1 appears on **both** the data bus and the instruction bus (at different addresses). That is how a Harvard machine can still treat the same physical RAM as code or data.

### Why cache? (IROM — code executed from flash)

```mermaid
flowchart LR
  CPU["CPU instruction fetch<br/>0x400D_0000+"] --> C{"Hit in 2 × 32 KB<br/>SRAM0 cache?"}
  C -- "yes: 960 MB/s path" --> R["Instruction returned"]
  C -- "no" --> MMU["Flash MMU maps<br/>virtual → flash address"]
  MMU --> F["External QSPI flash<br/>40 MB/s"]
  F -->|"fill cache line"| C
```
<p class="figcap">Code placed in flash runs through the flash MMU and a small SRAM cache, so most fetches stay fast.</p>


Internal memory may be too small for a large program, so code that is not explicitly placed in IRAM or RTC memory lives in **external flash**. The ESP-IDF maps flash into the `0x400D_0000`–`0x4040_0000` region using the **flash MMU** (set up by the second-stage bootloader). Accesses to that region are **transparently cached** in two 32 KB blocks of SRAM0 at `0x4007_0000`–`0x4008_0000`, so the CPU does not feel the 24× speed drop on every instruction fetch.

## I/O peripherals: first look

The ESP32 has **3 × UART, 2 × I²C, 4 × SPI**. Full details in [L3](l03-embedded-devices-2).

- **UART**: character-oriented, **asynchronous** (no clock wire); both sides must agree on baud rate (e.g. 115200), data length, stop bits and parity.
- **I²C**: Philips 1982; 100 kbps / 400 kbps / 5 Mbps; synchronous, multi-master, multi-slave, packet switched; 2 wires (SDA, SCL); ACK per byte; open-drain with pull-up resistors; 7- or 10-bit addressing.
- **SPI**: Motorola 1980; full duplex, single master; 4 wires (SCLK, MOSI, MISO, SS); **no ACK**; clock polarity/phase modes; no top speed limit (10 Mbps+). Dual/Quad SPI are half duplex.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l02" %}

## Check yourself

<details markdown="block">
<summary>1. Why do most microcontrollers use a Harvard architecture?</summary>

Separate instruction and data buses let the core fetch the next instruction while reading or writing data, giving more memory bandwidth for the same clock. It also lets code live in flash/ROM while data lives in SRAM.
</details>

<details markdown="block">
<summary>2. The ESP32 has no on-chip flash. Where does a large program run from, and why doesn't it run 24× slower?</summary>

From external QSPI flash, mapped into the instruction address space by the flash MMU. Accesses are cached in 2 × 32 KB of SRAM0, so most instruction fetches hit fast on-chip SRAM.
</details>

<details markdown="block">
<summary>3. A board uses DRAM for its main memory. Why is its standby power lower than an SRAM-based design, even though its active power is higher?</summary>

DRAM stores bits as charge on a capacitor, which has low leakage when idle. SRAM's 6-transistor cells must be powered to hold state, so they leak more in standby. During active use DRAM spends extra energy on refresh cycles.
</details>

<details markdown="block">
<summary>4. Compute the bandwidth of a 16-bit bus at 100 MHz, in MB/s.</summary>

16 × 100 M = 1600 Mb/s = 200 MB/s.
</details>
