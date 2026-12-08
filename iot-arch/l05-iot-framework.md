---
layout: default
title: "L5 · IoT Framework"
parent: IoT Architecture & Protocols
nav_order: 1
---

# L5 · IoT Framework
{: .no_toc }

An example IoT telemetry architecture, the seven layers and pillar design principles of the AWS IoT well-architected framework, and API gateways.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Trace device telemetry from ingestion through hot/warm/cold storage.
> - Explain serverless compute, connecting lambda calculus → functional programming → AWS Lambda.
> - Name the seven layers of the IoT Lens and give an AWS service in each.
> - Match general design principles to layers, and recall the pillar-specific principles.
> - Describe the three functions of a gateway: routing, aggregation, offloading.

---

## Example architecture: device telemetry


```mermaid
flowchart LR
  D["Devices<br/>sensors + firmware"] -- "MQTT" --> GW["IoT endpoint<br/>(AWS IoT Core)"]
  GW --> RE["Rules engine"]
  RE --> Q["Stream / queue<br/>Kinesis, SQS"]
  Q --> L["Serverless functions<br/>AWS Lambda"]
  L --> HOT[("Hot store<br/>dashboards, alerts")]
  L --> WARM[("Warm store<br/>recent history")]
  Q --> COLD[("Cold store<br/>S3 archive")]
  MGMT["Device management<br/>registry, config, OTA"] <--> GW
```
<p class="figcap">Telemetry path from device to hot, warm and cold storage.</p>

A typical cloud IoT pipeline:

1. **Device telemetry**: devices publish readings (usually via MQTT) to an IoT endpoint.
2. **Telemetry data ingestion**: a rules engine / stream decouples arrival from processing, then writes into storage tiers:
   - **Hot**: recent data needed with low latency (dashboards, alerts).
   - **Warm**: recent history queried occasionally.
   - **Cold**: archive in an object store (e.g. S3), cheap and slow.
3. **Backend device management**: registry, configuration, OTA updates.
4. **Serverless architecture**: functions triggered by events, with no servers to manage.

### Serverless compute: from maths to the cloud

| Lambda calculus (maths) | Functional programming (code) | AWS Lambda (cloud service) |
|:--|:--|:--|
| A model of computation built from defining and applying functions | Programs built by composing functions; pure functions, immutable data | Runs your code when invoked; AWS manages servers and scaling |
| $$ (\lambda x.\, x + 1)\ 4 = 5 $$ | `(lambda x: x+1)(4)` | Event `{"x": 4}` → handler `add1(event["x"])` → `5` |

{: .key }
> "Serverless" doesn't mean no servers: it means **you don't manage them**. The handler can be written in any programming style.

## The seven layers (AWS IoT Lens)

The AWS IoT Lens of the well-architected framework splits an IoT workload into **seven logical layers**:

```mermaid
flowchart LR
  L1["1 · Design &<br/>Manufacturing"] --> L2["2 · Edge<br/>HW, firmware"]
  L2 --> L3["3 · Provisioning<br/>identity, PKI"]
  L3 --> L4["4 · Communication<br/>MQTT, IoT Core"]
  L4 --> L5["5 · Ingestion<br/>rules, queues"]
  L5 --> L6["6 · Analytics<br/>storage, ML"]
  L6 --> L7["7 · Application<br/>management, users"]
```
<p class="figcap">The seven IoT Lens layers, from building the device to the apps that use its data.</p>


| # | Layer | What it covers | Examples |
|:--|:--|:--|:--|
| 1 | **Design & Manufacturing** | Product concept, requirements, prototyping, layout, component sourcing, manufacturing. Deciding what the device is for. | — |
| 2 | **Edge** | Physical hardware, embedded OS, firmware | ESP32, Arduino, FreeRTOS, AWS IoT SDK |
| 3 | **Provisioning** | PKI to create unique device identities; workflow to send config; maintenance and decommissioning | AWS IoT registry, Certificate Authority (CA), public/private keys |
| 4 | **Communication** | Connectivity; message routing between devices and between devices and cloud | MQTT, AWS IoT Core, Device Shadow, API Gateway |
| 5 | **Ingestion** | Collect device data; **decouple** communication from downstream processing | AWS IoT rules engine, Greengrass, Kinesis, SQS |
| 6 | **Analytics** | Storage, analytics and ML | Amazon S3, SageMaker |
| 7 | **Application** | Management apps (operate, inspect, secure, OTA updates) and user apps | AWS IoT Device Management |

Microsoft's Azure IoT reference architecture organises the same ideas differently (things → insights → actions).

## General design principles

| Principle | Main layer(s) |
|:--|:--|
| **Decouple ingestion from processing** | Ingestion |
| **Design for offline behaviour** | Edge, Communication |
| **Lean data at the edge, enrich in the cloud** | Edge, Analytics |
| **Handle personalisation** (e.g. Wi-Fi SSID and password) | Provisioning, Edge |
| **Devices regularly send status checks** | Communication, Application |

## Pillar-specific design principles

| Pillar | Sub-areas | Principles |
|:--|:--|:--|
| **Operational excellence** | Preparation, operation, evolution | Plan for device provisioning; implement device bootstrapping; document device communication patterns; implement OTA updates; functionally test physical assets |
| **Security** | IAM, detective controls, infrastructure, data, response | Manage the device security lifecycle holistically; least-privilege permissions; secure credentials at rest; device identity lifecycle management; holistic view of data security |
| **Reliability** | Foundations, change management, failure management | Simulate device behaviour at production scale; buffer messages from the rules engine with streams or queues; design for failure and resiliency |
| **Performance efficiency** | Selection, review, monitoring, trade-offs | Use managed services; process data in batches; use event-driven architecture |
| **Cost optimisation** | Cost-effective resources, matching supply and demand, optimising over time | Manage manufacturing cost trade-offs |

## Topics the course builds on

The rest of the module expands pieces of this picture: the **API gateway** (below), **communication protocols** ([L6](l06-iot-protocols)), **serverless and microservices** ([containers, L7–L10](../containers/)), and **working with data**.

## API gateways

A **gateway** is a network node that connects two different networks and **translates** between them. Gateways matter for security because they:
- manage access between networks,
- transform data between formats,
- direct traffic to the correct services.

Roughly: an **API gateway** fronts **services**; an **application gateway** fronts **resources and data**.

### Three main functions

```mermaid
flowchart LR
  C["Client"] -->|"one endpoint<br/>api.example.com"| G["API gateway<br/>auth · rate limit · cache<br/>TLS · logging"]
  G -->|"route /devices"| S1["Device service"]
  G -->|"route /alerts"| S2["Alert service"]
  G -->|"aggregate"| S3["Profile service"]
  S1 --> DB1[("DB")]
  S2 --> DB2[("DB")]
  S3 --> DB3[("DB")]
```
<p class="figcap">Routing hides services behind one endpoint, aggregation fans one request out, and offloading moves shared work into the gateway.</p>


1. **Routing**: route incoming requests to back-end services. Clients see **one endpoint** (one URL) and the services stay hidden. Improves availability, because the gateway can route around a failed instance.
2. **Aggregation**: take **one client request** and fan it out to **several back-end services** (e.g. distributed databases), then combine the results into one response.
3. **Offloading**: move cross-cutting functions out of each service and into the gateway:
   - authentication and authorisation
   - rate limiting, retry policies, circuit breaking
   - caching
   - compression
   - SSL/TLS offloading
   - logging and monitoring

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l05" %}

## Check yourself

<details markdown="block">
<summary>1. A device uses AWS IoT Core over MQTT, and a rule sends the data into Kinesis. Which layers are involved?</summary>

IoT Core / MQTT = Communication layer. The rules engine and Kinesis = Ingestion layer.
</details>

<details markdown="block">
<summary>2. Why "decouple ingestion from processing"?</summary>

So bursts of incoming data or slow/failed processing don't drop messages or back-pressure devices. A queue or stream buffers data, and processing can scale independently (also a Reliability-pillar principle).
</details>

<details markdown="block">
<summary>3. Which gateway function is a mobile app home screen that pulls profile, devices and alerts in one call?</summary>

Aggregation: one client request fans out to several services.
</details>

<details markdown="block">
<summary>4. Where do X.509 device certificates belong?</summary>

Provisioning layer (PKI for unique device identities). Securing them at rest is a Security-pillar principle.
</details>
