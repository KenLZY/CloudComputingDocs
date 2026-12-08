---
layout: default
title: "L20 · Cloud & On-Device AI II"
parent: Cloud & On-Device AI
nav_order: 2
---

# L20 · Cloud & On-Device AI II
{: .no_toc }

Training across many devices without pooling raw data: federated learning, federated distillation, and split learning.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain why training data spread across devices motivates distributed learning.
> - Run a FedAvg round with sample-weighted averaging.
> - Explain IID vs non-IID data and its effect on FL accuracy; trade local steps vs communication.
> - Compute per-label score summaries and teacher targets in federated distillation.
> - Explain split learning: cut layer, activations forward, gradients back; and what sets its traffic.
> - Compare sequential vs parallel SL, minibatch size, stragglers and federated split distillation.
> - Choose between FL, FD and SL.

---

## Learning across devices

**Example:** activity recognition (Still / Walking / Running) from wearable motion. Watch A records mostly walking, watch B mostly running. A **shared model** can learn from both.

**What should devices send?**
- **Central training**: upload raw samples and train on the server. Costs **bandwidth** and gives the server **personal sensor traces**.
- **Training with local data**: keep recordings on devices, send **training messages**, and have the server **coordinate**.

| Method | Exchange |
|:--|:--|
| **Federated learning (FL)** | Local models; exchange **weight updates** |
| **Federated distillation (FD)** | Local models; exchange **prediction scores** |
| **Split learning (SL)** | **One model split** between device and server; exchange **features and gradients** |

## Federated learning

**Clients** = participating devices learning one shared model from local data.


```mermaid
sequenceDiagram
  participant S as Server
  participant A as Client A (20 windows)
  participant B as Client B (80 windows)
  S->>A: shared weights w
  S->>B: shared weights w
  Note over A: train locally
  Note over B: train locally
  A->>S: updated w_A
  B->>S: updated w_B
  Note over S: FedAvg: w = 0.2·w_A + 0.8·w_B
```
<p class="figcap">One federated learning round. Raw data never leaves the clients.</p>

**One round:**
1. Server sends the current shared weights.
2. Each client **trains a local copy** on its own data.
3. Clients **upload updated weights**.
4. Server **aggregates** (averages) them.
5. Download the new shared weights for the next round.

### FedAvg

Average corresponding weights, **weighted by sample count**:

{: .formula }
> $$ w_{\text{global}} = \sum_k \frac{n_k}{n}\, w_k, \qquad n = \sum_k n_k $$

{: .example }
> Client A: 20 training windows; client B: 80. Shares: A **20%**, B **80%**.
> If one weight is 0.5 at A and 0.1 at B: $$ 0.2(0.5) + 0.8(0.1) = 0.18 $$.

### Non-IID data

**IID**: each client's samples come independently from the **same distribution**. **Non-IID**: clients see different mixes.

| | Still | Walking | Running |
|:--|:--|:--|:--|
| Client A | 10% | 80% | 10% |
| Client B | 10% | 20% | 70% |

{% include fig.html src="l20-noniid.svg" caption="Non-IID clients pull the shared model in different directions." %}


Different mixes pull local updates in **different directions**. On MNIST and CIFAR-10, a **one-class-per-client** split reaches **lower test accuracy** than an IID split over the same communication rounds.

### Local steps vs exchanges

Training **several local steps** before each exchange needs **fewer rounds** (less communication), but on non-IID data more local steps make client models **diverge**.

### Gboard next-word prediction

Phones trained Gboard models locally and uploaded updates. In the **2026** deployment, phones send **encrypted examples** for server training inside a **trusted execution environment (TEE)** that isolates the training process (**confidential federated learning**).

## Federated distillation

In basic FL, bigger models mean more weights to send every round. **FD exchanges summaries of class scores instead**: devices summarise their scores → server combines → devices use them as **teacher targets** (as in [knowledge distillation](l19-cloud-on-device-ai-1#knowledge-distillation)).

### One summary per label

Group each device's labelled examples by **true activity** and average the output scores within each group.

{: .example }
> Watch A, examples labelled **Walking**:
>
> | | Still | Walking | Running |
> |:--|:--|:--|:--|
> | Example 1 | 15% | 75% | 10% |
> | Example 2 | 5% | 85% | 10% |
> | **Summary sent** | **10%** | **80%** | **10%** |

### Training with peer predictions

The server averages peers' summaries **per label**. A device uses the summary for its example's **true label** as the teacher target.

```mermaid
flowchart LR
  A["Watch A<br/>Walking summary<br/>10 / 80 / 10 %"] --> S["Server:<br/>average per label"]
  B["Watch B<br/>Walking summary<br/>20 / 70 / 10 %"] --> S
  S -- "teacher for Walking<br/>15 / 75 / 10 %" --> C["Watch C<br/>trains its Walking examples"]
```


{: .example }
> Walking summaries: A = (10, 80, 10)%, B = (20, 70, 10)% → teacher for C = **(15, 75, 10)%**. Watch C trains its Walking examples toward this target (plus its own labels).

Payload size depends on (#labels × #classes), **not** the model size.

### Communication vs accuracy

In the slide's experiment, **FD sent far fewer bits** per pass through the data (log scale) but reached **lower test accuracy** than FL.

### Variant: shared reference examples

All devices predict on the **same shared reference examples**; the server combines predictions **per example** (a 2026 approach gives **less weight to uncertain predictions**). Each device still trains its own model.

## Split learning

A device may be unable to train the full model. **Split** it at a **cut layer**: early layers on the device, later layers on the server.

- FD shares **final scores**; SL exchanges **intermediate features (activations) and gradients**.
- Messages move **at every training step**.

### Training across the cut

```mermaid
sequenceDiagram
  participant D as Device (early layers)
  participant S as Server (later layers + labels)
  D->>S: cut activations for a minibatch
  Note over S: forward pass, loss with labels,<br/>update later layers
  S-->>D: gradient at the cut
  Note over D: backpropagate, update early layers
```
<p class="figcap">Split learning exchanges activations forward and gradients back at every training step.</p>


1. Device runs early layers on motion data → sends **cut activations**.
2. Server runs later layers, computes the **loss** (so the server **needs the labels**) and updates later layers.
3. Server returns the **gradient at the cut**.
4. Device backpropagates it to update early layers.

### Communication: FL vs SL

| | Federated learning | Split learning |
|:--|:--|:--|
| What moves | Model parameters | Cut activations and gradients |
| When | Usually after several local steps | Every training step |
| Size set by | Number of parameters | **Activation size × batch size** |

Choose the cut to **balance device compute and network traffic**. **Adaptive model splitting** (Jetson testbed, 2026) moves the cut as workload and network conditions change.

### Sequential vs parallel SL

- **Sequential**: devices **take turns** (steps 1–8 in sequence).
- **Parallel (with concatenation)**: devices send features **in the same step**; the server concatenates them (e.g. cats in step 1, dogs in step 2).

### Minibatch size

A **minibatch** = samples used in one training step. For the same data, **larger batches** send more per message but need **fewer exchanges** (experiment: non-IID MNIST, 10 devices, no delays).

### Stragglers

A **straggler** misses the server's training deadline.
- **Fixed concatenation** must **wait** for every scheduled device.
- **Average pooling** can combine aligned features **of the same label** from the **ready** devices (e.g. average A and C when B is late).
- Frequent skips can **under-represent** the late device's activities.

### Federated split distillation

A late device misses that step's gradient. As in FD, the server sends **teacher activity scores** back, and the device trains a **local predictor** from those scores.

## Comparing the three methods

| Method | What is exchanged | How often | When it fits |
|:--|:--|:--|:--|
| **FL** | Model weights / updates | Once per round, after local steps | Clients can train the **same full model** and send updates |
| **FD** | Prediction scores | At exchange rounds | Models share output labels; **score exchange saves traffic** |
| **SL** | Activations and gradients at the cut | **Every minibatch** | Clients **need help** training the full model and the link supports frequent exchanges |

Compare **accuracy, device workload and total traffic** for the same task.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l20" %}

## Check yourself

<details markdown="block">
<summary>1. Clients with 30, 50, 20 samples and weights 1.0, 0.4, 0.0. FedAvg result?</summary>

0.3(1.0) + 0.5(0.4) + 0.2(0.0) = 0.5.
</details>

<details markdown="block">
<summary>2. Why does FD's traffic not grow with model size?</summary>

It sends per-label average class scores (#labels × #classes numbers), not weights.
</details>

<details markdown="block">
<summary>3. In split learning, why does the server need labels, and is that a privacy concern?</summary>

The loss is computed at the end of the model, on the server, so the server needs the true labels. Labels and activations can leak information. Variants that keep the head on the device avoid sending labels.
</details>

<details markdown="block">
<summary>4. Doubling the batch size in SL: effect on message size and count per epoch?</summary>

Each message roughly doubles (activations scale with batch size); the number of exchanges halves.
</details>
