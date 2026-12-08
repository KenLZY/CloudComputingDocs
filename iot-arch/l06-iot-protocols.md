---
layout: default
title: "L6 · IoT Protocols"
parent: IoT Architecture & Protocols
nav_order: 2
---

# L6 · IoT Protocols
{: .no_toc }

What a protocol is, where HTTP fits, and the two IoT application protocols: MQTT and CoAP.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Define a protocol and place protocols in the OSI and TCP/IP stacks.
> - Compare HTTP-based and raw TCP/UDP-based protocols.
> - Explain MQTT publish/subscribe, the broker, and QoS 0/1/2 message flows.
> - Design MQTT topics with `+` and `#`; use retained messages and Last Will.
> - Explain REST (nouns, verbs, content types) and how CoAP adapts it for constrained devices over UDP.
> - Read a CoAP header and explain piggybacked vs separate responses.

---

## What is a protocol?

A protocol defines:
- the **format and order** of messages exchanged between communicating entities, and
- the **actions** taken on transmitting or receiving a message or other event.

Examples: Wi-Fi CSMA/CA (listen before talk), cellular handover, and the serial protocols UART/I²C/SPI from [L3](../embedded/l03-embedded-devices-2).

### Protocol stacks

| OSI layer | Role | TCP/IP (5-layer) |
|:--|:--|:--|
| 7 Application | User-facing applications | Application |
| 6 Presentation | Encryption, compression | Application |
| 5 Session | Maintain connection | Application |
| 4 Transport | Transmit data with a transport protocol | Transport |
| 3 Network | Decide the path | Network |
| 2 Data link | Define the frame format | Link |
| 1 Physical | Raw bits over the medium | Physical |

{: .exam }
> The slide asks **which layer(s) I²C occupies**: physical (electrical signalling on SDA/SCL) and data link (framing with START/STOP, addressing, ACK).

- **Application**: HTTP (built on TCP).
- **Transport**: **TCP** (reliable, connection-based) and **UDP** (unreliable, connectionless).

## HTTP review

- **Simple**, **extensible**, **stateless** (but not sessionless: cookies add sessions).
- **Request–response**, **text-based** messages.
- Methods: GET, POST, PUT, DELETE.

### Protocols built on HTTP vs on TCP/UDP

| | Built on HTTP | Built directly on TCP/UDP |
|:--|:--|:--|
| Use cases | Web services, web/mobile APIs, secure message-based communication | Real-time (VoIP, video), IoT and constrained devices, HPC transfers |
| Pros | Text-based (human-readable); reliable (TCP); HTTP ports pass **firewalls** | Low overhead; good for real-time and streaming |
| Cons | High overhead; poor for streaming/real-time | Specific ports may be blocked by firewalls |
| Examples | SOAP (HTTP + XML); WebSocket (HTTP handshake, then persistent TCP); Streamable HTTP in MCP | FTP, SMTP (TCP); **MQTT (TCP)**; **CoAP (UDP)** |

## MQTT (Message Queuing Telemetry Transport)

### History

- 1999, Andy Stanford-Clark (IBM) and Arlen Nipper (Arcom): monitoring oil pipelines in **SCADA** systems over expensive **satellite** links.
- Design requirements: simple to implement, low bandwidth, **QoS**, data-agnostic, continuous session awareness.
- Opened by IBM in 2010; MQTT 3.1.1 (OASIS, 2014); MQTT 5.0 (2018).

### Core concepts


```mermaid
flowchart LR
  P1["Thermostat<br/>publisher"] -- "PUBLISH<br/>home/livingroom/temperature" --> B(("Broker"))
  P2["Door sensor<br/>publisher"] -- "PUBLISH<br/>home/door/state" --> B
  B -- "home/livingroom/#" --> S1["Dashboard<br/>subscriber"]
  B -- "home/+/temperature" --> S2["HVAC controller<br/>subscriber"]
  B -- "home/door/state" --> S3["Phone app<br/>subscriber"]
```
<p class="figcap">Publishers and subscribers never talk directly; the broker matches topics to subscriptions.</p>

- **Publish / subscribe** with a **client / broker** model. Clients never talk directly to each other.
- Operations: CONNECT/CONNACK, DISCONNECT, PUBLISH, SUBSCRIBE, PINGREQ (**keep-alive**).
- Design: on top of **TCP** (reliable); **binary** headers (efficient to parse); **bi-directional**, event-driven; **push** from the broker (low latency); several **QoS** levels.

### Why pub/sub?

- Publisher and subscriber are **decoupled** in **space** (don't know each other's address), **time** (needn't be online together) and **synchronisation** (no blocking).
- **Scalable**: brokers can be clustered to avoid a single point of failure.

### QoS levels

| QoS | Guarantee | Flow (sender → receiver) |
|:--|:--|:--|
| **0** — at most once | No acknowledgement ("fire and forget") | PUBLISH |
| **1** — at least once | Delivery acknowledged; **duplicates possible** | PUBLISH → PUBACK (resend with **DUP** flag if no PUBACK) |
| **2** — exactly once | Delivery acknowledged, then release notified and acknowledged | PUBLISH → PUBREC → PUBREL → PUBCOMP |

```mermaid
sequenceDiagram
  participant S as Sender
  participant R as Receiver
  Note over S,R: QoS 0, at most once
  S->>R: PUBLISH
  Note over S,R: QoS 1, at least once
  S->>R: PUBLISH (packet id 7)
  R-->>S: PUBACK (7)
  Note over S,R: QoS 2, exactly once
  S->>R: PUBLISH (packet id 8)
  R-->>S: PUBREC (8)
  S->>R: PUBREL (8)
  R-->>S: PUBCOMP (8)
```
<p class="figcap">The three QoS flows for one hop. QoS 1 resends with the DUP flag if PUBACK doesn't arrive.</p>


Notes from the specification (MQTT 3.1.1 §4.3):
- The spec models delivery as **sender/receiver pairs** (publisher → broker, then broker → subscriber), not end to end.
- The receiver need not finish delivering before sending PUBACK / PUBREC. When the sender receives it, **ownership** of the message transfers to the receiver, which simplifies the logic.
- QoS 2 guarantees either one copy at the broker (Method A) or one copy at the subscriber (Method B); which is implementation specific.

{: .warning }
> QoS applies **per hop**. A subscriber with a lower QoS than the publisher receives at the lower level.

### Topics

- UTF-8 strings, hierarchical with `/`, **no leading slash**: `myhome/groundfloor` rather than `/myhome/groundfloor`.
- Wildcards (subscribe only):
  - `+` matches **exactly one** level: `myhome/+/temperature`
  - `#` matches **all remaining** levels, and must be last: `myhome/groundfloor/#`

### Retained messages and Last Will

- **Retained message**: the broker stores the **latest** message on a topic (published with `retain = true`) and gives it **immediately to new subscribers**. AWS IoT supports this with limits (no wildcards, extra cost, storage limit). To **clear** a retained message, publish an **empty payload** with retain set.
- **Last Will and Testament (LWT)**: set at CONNECT. If the client disconnects **ungracefully** (no DISCONNECT), the broker publishes the will message to notify others.

{: .example }
> A thermostat publishes to `home/livingroom/temperature` with retain, so any new subscriber knows the current temperature immediately. It also sets a Last Will on `home/livingroom/thermostatStatus` with payload `"Offline"`; if it drops off, subscribers are told.

#### In-class activity (with answers)

For team *x*, publish mood to `sutd/teamx/mood`:
1. **How to publish so the lecturer sees it later?** With **retain = true**.
2. **All teams in one subscription?** `sutd/+/mood`.
3. **Remove your message?** Publish a **zero-length retained** message to the same topic.
4. **Send a last will?** Set the will topic and payload in the **CONNECT** options, then disconnect without DISCONNECT (e.g. close the connection).

### Packet format and transport

- Fixed header byte 1, bits 7–4 = **control packet type** (4-bit value, e.g. CONNECT = 1, PUBLISH = 3).
- MQTT can be carried over **WebSocket**: an HTTP port, a full-duplex channel, one TCP connection. The HiveMQ browser demo uses this.

## REST (Representational State Transfer)

REST is an **architectural style**, not a protocol. Services built in this style are **RESTful**:

- **Nouns**: resources named in a URI hierarchy. A URI should name a **thing**, not a function: `/users/{id}/accounts`, not `/getUserAccounts`.
- **Verbs**: HTTP methods, possibly with new meanings:

| Method | Meaning |
|:--|:--|
| POST | Create a resource |
| GET | Retrieve a resource |
| PUT | Change / update a resource's state |
| DELETE | Remove a resource |

- **Content types**: XML, HTML, JSON, …

## CoAP (Constrained Application Protocol)

**Goal:** an HTTP-like, **RESTful** web protocol for **constrained networks of constrained nodes**. RFC 7252, IETF CoRE working group.

### Similar to HTTP

- **Request–response**; a constrained device can be **both client and server**.
- RESTful: methods GET/PUT/POST/DELETE; resources as URIs, e.g. `coap://example.iot:5683/sutd/building1/tt24`; representations in JSON, XML, CBOR…
- Simple proxy and caching, so it is easy to translate to HTTP with a **cross-proxy**.

### Different from HTTP

- Runs over **UDP**, so it adds optional reliability with four message types:
  - **CON** — confirmable (requires ACK)
  - **NON** — non-confirmable
  - **ACK** — acknowledgement
  - **RST** — reset
- **Binary 4-byte fixed header** instead of text headers → easy parsing.
- **OBSERVE**: "subscribe" to a server resource for updates.
- **Multicast**: one request to a group of devices.

### Message format

| Field | Size | Purpose |
|:--|:--|:--|
| Ver | 2 bits | Version |
| T | 2 bits | Type (CON / NON / ACK / RST) |
| TKL | 4 bits | Token length (0–8 bytes) |
| Code | 8 bits | `c.dd`: 3-bit class + 5-bit detail, e.g. 0.01 GET, 2.05 Content, 4.04 Not Found |
| Message ID | 16 bits | Detect **duplicates**; match ACK/RST to CON/NON |
| Token | 0–8 bytes | Match **responses to requests** |
| Options, payload | variable | After a `0xFF` payload marker |

### Response patterns


```mermaid
sequenceDiagram
  participant C as Client
  participant S as Server
  Note over C,S: Piggybacked response
  C->>S: CON GET /temp (MID 0x10, Token A)
  S-->>C: ACK 2.05 Content "22.5" (MID 0x10, Token A)
  Note over C,S: Separate response
  C->>S: CON GET /temp (MID 0x11, Token B)
  S-->>C: empty ACK (MID 0x11)
  Note right of S: answer not ready yet
  S->>C: CON 2.05 Content "22.6" (MID 0x2A, Token B)
  C-->>S: ACK (MID 0x2A)
```
<p class="figcap">Message ID pairs a message with its ACK; the Token pairs the response with the request.</p>

- **Piggybacked response**: the server's ACK **carries the response** in the same message.
- **Separate response**: if the answer isn't ready, the server sends an **empty ACK** first (same Message ID), then later sends the response as a **new CON message with a new Message ID but the same Token**. The client ACKs that.
- **Non-confirmable**: request and response both NON; no ACKs.

{: .key }
> **Message ID** pairs a message with its ACK (transport-level). **Token** pairs a response with its request (application-level). The separate-response case is where they differ.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l06" %}

## Check yourself

<details markdown="block">
<summary>1. A sensor publishes at QoS 2, the dashboard subscribes at QoS 0. What does the dashboard get?</summary>

QoS 0 on the broker → subscriber hop: at most once, no ACK. QoS is per hop, and delivery is downgraded to the subscriber's level.
</details>

<details markdown="block">
<summary>2. Does `home/#` match `home`? Does `home/+` match `home/a/b`?</summary>

`home/#` also matches the parent `home`. `home/+` does not match `home/a/b`; `+` matches exactly one level.
</details>

<details markdown="block">
<summary>3. Why might a battery sensor prefer CoAP to MQTT?</summary>

CoAP runs over UDP: no TCP handshake or connection to keep alive, a smaller header, and the radio can sleep between requests. MQTT needs a persistent TCP connection with keep-alive pings.
</details>

<details markdown="block">
<summary>4. In a separate CoAP response, which field is the same in the request and the response?</summary>

The Token. The Message ID differs because the delayed response is a new confirmable message.
</details>
