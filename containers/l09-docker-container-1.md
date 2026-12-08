---
layout: default
title: "L9 · Docker Container I"
parent: Containers
nav_order: 3
---

# L9 · Docker Container I
{: .no_toc }

Building images with `docker commit` and Dockerfiles, image caching, and operating containers with run, attach and exec.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Build an image with `docker commit` and explain why it is discouraged.
> - Write a Dockerfile; explain RUN vs CMD vs ENTRYPOINT and build-time vs run-time.
> - Predict when Docker reuses its build cache and how instruction order affects it.
> - Create, list and identify containers; explain `run` vs `create`.
> - Explain the difference between `docker attach` and `docker exec`.
> - Read the container state machine and access an inactive container's filesystem.

---

## Building a Docker image

### Method 1: `docker commit`

Idea: just **save** your modifications. Three steps:

```bash
docker run -it ubuntu                 # 1. run a container (-it = interactive terminal)
apt-get update && apt-get install -y vim   # 2. modify it (inside the container)
exit
docker commit <container> ubuntu-with-vim  # 3. save the container as a new image
```

{: .warning }
> `docker commit` is **not recommended**: it is manual and error-prone, and it is **hard to audit** (nobody can see what was done, so malicious programs could hide inside). It is still useful for understanding how images are built.

### Method 2: Dockerfile

```dockerfile
FROM ubuntu
RUN apt-get update && apt-get install -y vim
```

```bash
docker build -t ubuntu-with-vi .
```

### Dockerfile instructions

| Instruction | When it runs | Purpose |
|:--|:--|:--|
| `FROM` | Build time | Base image |
| `RUN` | **Build time** | Install applications and packages; result is baked into a layer |
| `CMD` | **Run time** | **Default** command when the container starts; **replaced** if you pass a command to `docker run` |
| `ENTRYPOINT` | **Run time** | Makes the container run as an application/service; **always executed**. If both exist, CMD supplies default **arguments** to ENTRYPOINT |

{: .example }
> **HW3 Q1 style.**
> ```dockerfile
> FROM ubuntu
> RUN echo "built" > /built.txt
> ENTRYPOINT ["echo", "Hello"]
> CMD ["world"]
> ```
> - `docker build` runs the `RUN` line once and stores its result.
> - `docker run img` → prints `Hello world`.
> - `docker run img SUTD` → prints `Hello SUTD`. The run arguments **override CMD** but ENTRYPOINT stays.
> - The container exits as soon as `echo` finishes, so `docker attach` to it fails: you can't attach to a stopped container.

### Image caching

Docker **reuses existing layers by default**. If you build a second Dockerfile that has the same first lines plus one more instruction, the shared lines show `Using cache` and only the new line runs.

- Disable with `docker build --no-cache`.
- **Instruction order matters**: the cache is matched from the top. Once one instruction changes (or is reordered), **every instruction after it is rebuilt**.

```mermaid
flowchart TB
  A["FROM ubuntu<br/>✓ cached"] --> B["RUN apt-get update && install vim<br/>✓ cached"]
  B --> C["RUN install curl<br/>✓ cached"]
  C --> D["COPY app/ /app<br/>✗ changed: rebuild"]
  D --> E["CMD ...<br/>✗ rebuilt too: everything after a change"]
  style D fill:#fbe0e0,stroke:#dd2e2e
  style E fill:#fbe0e0,stroke:#dd2e2e
```


{: .exam }
> Put rarely-changing steps (installing packages) **before** often-changing ones (copying your source code), so edits to code don't invalidate the package layer.

### Summary: image structure

Read-only image layers + a writable container layer; copy-on-write; the container stores only changes (see [L8](l08-docker-image)).

## Operating a Docker container

### Creating a container from an image

```bash
docker run [OPTIONS] IMAGE [COMMAND] [ARG...]
docker run ubuntu            # runs and exits immediately (bash has no terminal)
docker run -d ubuntu         # -d: detached / background
docker run ubuntu pwd        # runs pwd → prints "/" then exits
```

`docker run` **always creates a new container**.

### Listing containers

- `docker ps` — running containers only.
- `docker ps -a` — containers in **all** states. Use this if `docker ps` shows nothing because your container already exited.

### Identifying a container

- **Name**: set with `--name`, or a random one is generated.
- **Container ID**: a long 64-hex-char ID; the **short ID** is its first **12 characters**.

Either can be used in commands like `docker stop <name|id>`.

### Entering a running container: attach vs exec


```mermaid
flowchart LR
  subgraph CT["Container"]
    PID1["PID 1: main process<br/>(echo loop)"]
    SH["PID 7: bash<br/>(new process)"]
  end
  T1["Your terminal"] -- "docker attach<br/>stdin/stdout of PID 1" --> PID1
  T2["Your terminal"] -- "docker exec -it bash<br/>starts a new process" --> SH
```
<p class="figcap">attach joins the main process's I/O; exec starts a new process next to it.</p>

| | `docker attach <c>` | `docker exec -it <c> bash` |
|:--|:--|:--|
| What it does | Connects your terminal's stdin/stdout/stderr to the container's **main process** | Starts a **new process** (e.g. a shell) inside the container |
| New process? | No | Yes |
| Use it to | **See output** of the main process | Do anything else: inspect, debug, run commands |
| Leaving | **Ctrl-P Ctrl-Q** detaches without stopping it (Ctrl-C would signal the main process) | `exit` ends only the new shell |

`docker logs -f <c>` also shows the output without attaching.

{: .example }
> ```bash
> docker run -d ubuntu /bin/bash -c "while true; do sleep 1; echo I_am_in_container; done"
> docker attach <id>      # see "I_am_in_container" every second
> docker exec -it <id> bash
> ps -elf                 # shows PID 1 = the loop script, plus your bash
> ```

### Other commands

`stop`, `start`, `restart`, `pause`, `unpause`, `rm` (delete).

### Container state machine


```mermaid
stateDiagram-v2
  direction LR
  [*] --> Created: docker create
  [*] --> Running: docker run
  Created --> Running: docker start
  Running --> Paused: docker pause
  Paused --> Running: docker unpause
  Running --> Stopped: docker stop / kill / process exits
  Stopped --> Running: docker start / restart
  Created --> Deleted: docker rm
  Stopped --> Deleted: docker rm
  Deleted --> [*]
```
<p class="figcap">Docker container lifecycle.</p>

| From | Command / event | To |
|:--|:--|:--|
| image | `docker create` | **created** |
| image | `docker run` (= create + start) | **running** |
| created | `docker start` | running |
| running | `docker pause` | **paused** |
| paused | `docker unpause` | running |
| running | `docker stop`, `docker kill`, or main process exits | **stopped (exited)** |
| stopped | `docker start` / `docker restart` | running |
| running | `docker restart` | running (stop, then start) |
| created / stopped | `docker rm` | **deleted** |

{: .key }
> **`create` vs `run`:** `docker create` only creates the container (state *created*); `docker run` = `create` + `start`.

### Accessing an inactive container

Some containers exit too quickly to `attach` or `exec`. Their filesystems are still accessible while they are *created* or *stopped*:

```bash
docker create --name mycontainer ubuntu   # create, don't start
docker cp mycontainer:/ /local/path       # copy its root filesystem out
ls /local/path
```

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l09" %}

## Check yourself

<details markdown="block">
<summary>1. You change only the last RUN line of a 6-line Dockerfile. Which lines rebuild?</summary>

Only the changed line (and any after it). Earlier lines come from cache.
</details>

<details markdown="block">
<summary>2. `docker run myimg ls -l` — what happens to CMD? To ENTRYPOINT?</summary>

CMD is replaced by `ls -l`. If ENTRYPOINT is set, it still runs, with `ls -l` as its arguments. Use `--entrypoint` to override ENTRYPOINT.
</details>

<details markdown="block">
<summary>3. Can you run a command through `docker attach` on a container whose main process is a loop that only echoes?</summary>

No. attach connects to the main process's I/O, and the loop doesn't read input. Use `docker exec` to run commands.
</details>
