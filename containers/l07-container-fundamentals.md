---
layout: default
title: "L7 · Container Fundamentals"
parent: Containers
nav_order: 1
---

# L7 · Container Fundamentals
{: .no_toc }

Why containers exist, how they differ from virtual machines, and the ecosystem of tools around them.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Explain the software problems containers solve.
> - Define a container as lightweight, portable and self-contained, and explain each property.
> - Compare containers with virtual machines.
> - Name the two Linux features behind container isolation.
> - Describe the container ecosystem: core technologies and platform technologies.

---

## The problem

- Modern systems are **architecturally complex**: many services, languages and dependencies.
- Applications must **migrate between environments** (laptop → test → cloud) and "it works on my machine" breaks.

Shipping solved the same problem with the **standard shipping container**: any cargo, one box size, handled the same way by every ship, crane and truck. **Docker** applied this idea to software.

## What is a container?

A **lightweight, portable, self-contained** packaging technology:

| Property | Meaning | How |
|:--|:--|:--|
| **Lightweight** | Small footprint, fast start | Containers **share the host OS kernel**; **copy-on-write** filesystem, so data is copied only when a container modifies it |
| **Portable** | Build once, run anywhere | The **container image** is the unit of deployment: code + runtime + dependencies + system libraries |
| **Self-contained** | Isolated, individually deployable | Each container gets a private view of OS resources via **namespaces**; resources limited by **control groups (cgroups)** |

## Container vs virtual machine

| | Container | Virtual machine |
|:--|:--|:--|
| OS kernel | **Same** (shared host kernel) | **Different** (each VM boots its own) |
| Startup / scaling up | Fast | Slow |
| Size | Small | Large |
| Density per host | High | Low |
| Isolation | Lower, but sufficient | High |

{% include fig.html src="l07-container-vs-vm.svg" caption="Containers share the host kernel; each VM runs its own guest OS and kernel on a hypervisor." %}


{: .key }
> A container may include the OS **user space** (e.g. Ubuntu's libraries and package manager) but never its own **kernel**. A VM virtualises hardware and runs a full guest OS on a hypervisor.

## Foundation of microservices

Containers are the foundation of the **microservice architecture**, where:
- each service does **one well-defined task**;
- each can be built, tested, deployed and **scaled independently**;
- services run in separate processes and communicate through **APIs**.

That raises three questions the rest of the container lectures answer: how to **build and run** a container, how to **manage a cluster** of them, and how containers **network** with each other.

## The container ecosystem

Popularised by Docker, containers now have a large ecosystem in three groups:

### Core technologies (run containers on a host)

| Technology | Role | Analogy / example |
|:--|:--|:--|
| **Container specification** | Compatibility between solutions (Docker, CoreOS…). Led by the **Open Container Initiative (OCI)**: **runtime spec** and **image format spec** | — |
| **Container runtime** | The actual execution environment | Like the JRE for Java (runc, containerd) |
| **Container management tools** | Talk to the runtime, give users a CLI | Like the `java` command (`docker` CLI) |
| **Container definition tools** | Define container content and attributes so containers can be saved, shared and rebuilt | **Dockerfile → Docker image** |
| **Registries** | Store and share images | Docker Hub |
| **Container OS** | OS built specifically to run containers: smaller footprint, faster boot | — |

**Docker images** are **read-only templates** for creating containers. Three ways to get one:
1. build from scratch;
2. download a pre-built image from someone else;
3. build a new image on top of an existing one.

Command: `docker build` with a Dockerfile.

```mermaid
flowchart LR
  DF["Dockerfile"] -- "docker build" --> IMG["Image<br/>read-only template"]
  IMG -- "docker push" --> REG[("Registry<br/>Docker Hub")]
  REG -- "docker pull" --> IMG2["Image on<br/>another host"]
  IMG2 -- "docker run" --> CT["Container<br/>running instance"]
  IMG -- "docker run" --> CT2["Container"]
```
<p class="figcap">Build once, share through a registry, run anywhere.</p>


### Platform technologies (run containers as clusters)

| Technology | Goal |
|:--|:--|
| **Orchestration engine** (e.g. Kubernetes) | Make a container-based microservice architecture dynamic, highly available and scalable: container management, scheduling, cluster definition, **service discovery** |
| **Container management platform** (e.g. Rancher) | Manage orchestration engines, e.g. several Kubernetes clusters |
| **Container-based PaaS** | Platform to develop, deploy and manage apps as microservices |

### Supporting technologies

Container-based infrastructure: networking, service discovery, monitoring, data management, logging, security.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l07" %}

## Check yourself

<details markdown="block">
<summary>1. Why does a container start in milliseconds while a VM takes much longer?</summary>

A container is just isolated processes on an already-running host kernel. A VM must boot a whole guest OS, including its kernel.
</details>

<details markdown="block">
<summary>2. Can you run a Windows-kernel container on a Linux host without a VM?</summary>

No. Containers share the host kernel, so they need a compatible kernel.
</details>

<details markdown="block">
<summary>3. Which two Linux features implement isolation and resource limits?</summary>

Namespaces (isolation: what a process can see) and cgroups (limits: how much it can use). See L10.
</details>
