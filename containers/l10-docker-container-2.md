---
layout: default
title: "L10 · Docker Container II"
parent: Containers
nav_order: 4
---

# L10 · Docker Container II
{: .no_toc }

Limiting a container's memory, CPU and block I/O, and the Linux cgroups and namespaces that make containers work.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Set memory and swap limits and predict what happens when a process exceeds them.
> - Explain why CPU shares are relative weights, not absolute limits.
> - Set block I/O weight and bps/iops limits.
> - Explain how cgroups implement limits and namespaces implement isolation.
> - Name the namespace types and demonstrate UTS and PID namespaces.
> - Predict container behaviour under restart policies (HW3 Q2).

---

## Recap: attach vs exec in-class activity

```bash
docker run -d ubuntu /bin/bash -c "while true; do sleep 1; echo I_am_in_container; done"
docker attach <id>
docker exec -it <id> bash
ps -elf          # inside the container
```

| Question | Answer |
|:--|:--|
| Can you attach to an Ubuntu bash that isn't running anything? | If it was started without `-it`, bash has no terminal, exits immediately, and there is nothing to attach to. With `docker run -dit ubuntu` you can attach to the waiting shell. |
| Can you execute a command through `docker attach` here? | No. The main process is the echo loop, which doesn't read input. |
| Can you see the text output in `docker exec`? | Not directly: exec starts a new process whose output is its own. Use `attach` or `docker logs -f`. |

## Resource limits

**Goal:** stop one container from **hogging** resources and degrading the others. Docker can limit **memory**, **CPU** and **block I/O**.

### Memory

A container's memory = physical memory + swap.

| Flag | Meaning |
|:--|:--|
| `-m`, `--memory` | Memory limit, e.g. `100M`, `2G` |
| `--memory-swap` | Limit for **memory + swap** combined |

```bash
docker run -m 200M --memory-swap=300M ubuntu   # 200 MB RAM + 100 MB swap
```

{: .example }
> Stress test with `progrium/stress`:
> ```bash
> docker run -it -m 200M --memory-swap=300M progrium/stress --vm 1 --vm-bytes 280M
> ```
> `--vm 1` starts one memory-stress worker; `--vm-bytes 280M` makes it allocate 280 MB.
> - **280 MB** ≤ 300 MB total → runs fine (spills into swap).
> - **310 MB** > 300 MB → the worker is **killed** (OOM) and the container exits.

### CPU

```bash
docker run --name container_A -c 1024 ubuntu
docker run --name container_B -c 512  ubuntu
```

- `-c` / `--cpu-shares`, default **1024**.
- Shares are a **relative weight**, not an absolute quantity. They only matter when containers **compete** for CPU.

{: .example }
> 1. Start A (1024 shares) and B (512 shares), both running CPU stress (`--cpu N` sets the number of worker threads; match it to your cores).
> 2. `top` on the host: **A gets about twice the CPU of B** (2/3 vs 1/3).
> 3. `docker pause container_A`.
> 4. Now **B uses the whole CPU**: an idle neighbour's share is redistributed.
>
> *Does `--cpu` change the result?* It only sets how many workers each container runs. With enough threads to saturate the cores, the 2:1 split is set by the shares.

### Block I/O

- By default all containers get **equal** disk read/write access.
- `--blkio-weight` changes a container's **relative** I/O priority (like CPU shares).
- Absolute limits:
  - **bps** (bytes per second): `--device-read-bps`, `--device-write-bps`
  - **iops** (I/O operations per second): `--device-read-iops`, `--device-write-iops`

## Underlying technologies

{: .key }
> **cgroups implement resource limits. Namespaces implement resource isolation.**

```mermaid
flowchart LR
  K["Host Linux kernel"] --> CG["cgroups<br/>how much a process can use<br/>(/sys/fs/cgroup)"]
  K --> NS["namespaces<br/>what a process can see"]
  CG --> L["memory: -m, --memory-swap<br/>cpu: --cpu-shares<br/>blkio: --blkio-weight, bps, iops"]
  NS --> V["mnt · pid · net<br/>uts · user · ipc"]
```


### cgroups (control groups)

- Flags like `--cpu-shares` and `-m` are **configuring cgroups**.
- Config lives under **`/sys/fs/cgroup/`**.
  - **cgroup v1**: one folder per container, named after its **long ID**, under each controller (cpu, memory, blkio…).
  - Recent Ubuntu uses **cgroup v2**, a single unified hierarchy with a different layout.

### Namespaces

A namespace gives a group of processes an **isolated, sliced view** of a global resource:

| Namespace | Isolates |
|:--|:--|
| **Mount** | Filesystem mount points, including `/` |
| **PID** | Process IDs |
| **Network** | Network resources: interfaces, IP addresses, ports, routes |
| **UTS** | **Hostname** (and domain name) |
| **User** | UID/GID number space |
| **IPC** | Inter-process communication, e.g. POSIX message queues |

{: .example }
> **UTS namespace**: each container has its own hostname, by default its **short ID**. Change it with `-h`:
> ```bash
> docker run -h myhost -it ubuntu   # hostname inside = myhost
> ```
>
> **PID namespace**: containers are just **processes on the host**. `ps axf` on the host shows them in the process tree under `containerd-shim`. Inside a container, `ps` shows only that container's processes, starting from **PID 1**.

## Restart policies (HW3 Q2)

`docker run --restart <policy>`: `no` (default), `on-failure[:N]`, `always`, `unless-stopped`.

```mermaid
flowchart TB
  E{"Container's main<br/>process ends"} -->|"exit 0 or exit 1"| R1["always: restart"]
  E -->|"docker stop"| R2["always: stays stopped<br/>until started again"]
  D{"Docker daemon<br/>restarts"} --> R3["always: restarted,<br/>even if stopped before"]
  D --> R4["unless-stopped: stays<br/>stopped if stopped manually"]
```
<p class="figcap">How the always policy reacts to each event in HW3 Q2.</p>


With **`--restart always`**:

| Event | Restarted? |
|:--|:--|
| Main process exits with code 0 | Yes |
| Main process exits with code 1 | Yes |
| `docker stop` | **No**: a manual stop is respected until the container is started again |
| Docker daemon restarts | **Yes**: an `always` container comes back even if it had been stopped manually (`unless-stopped` would not) |

`docker restart` is different: it is a **manual** stop + start that you trigger. It works whatever the policy.

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l10" %}

## Check yourself

<details markdown="block">
<summary>1. `-m 100M --memory-swap=100M`: how much swap can the container use?</summary>

None. memory-swap is the total, so swap = 100 − 100 = 0.
</details>

<details markdown="block">
<summary>2. Three containers with CPU shares 1024, 1024, 2048, all busy on one core. CPU split?</summary>

25% / 25% / 50%.
</details>

<details markdown="block">
<summary>3. Which namespace lets two containers both listen on port 80?</summary>

The network namespace. Each has its own network stack, and port publishing maps them to different host ports.
</details>
