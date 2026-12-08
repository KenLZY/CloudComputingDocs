---
layout: default
title: "L8 · Docker Image"
parent: Containers
nav_order: 2
---

# L8 · Docker Image
{: .no_toc }

What is inside an image: base images, kernel vs user space, layers and copy-on-write.
{: .fs-5 .fw-300 }

<details markdown="block">
  <summary>Table of contents</summary>
  {: .text-delta }
1. TOC
{:toc}
</details>

{: .objectives }
> - Pull, inspect and run the `hello-world` image, and explain why it is a base image.
> - Explain kernel space (bootfs) vs user space (rootfs) and why containers share the host kernel.
> - Explain how Docker can run several Linux distributions on one kernel.
> - Describe image layers, why they exist, and how copy-on-write lets a container modify a read-only image.

---

## Hello-world example

```bash
docker pull hello-world        # pull the image (name:tag, default tag "latest")
docker images hello-world      # check its details: repository, tag, image ID, size
docker run hello-world         # run it
```

The official Dockerfile (from `github.com/docker-library`) is essentially:

```dockerfile
FROM scratch
COPY hello /
CMD ["/hello"]
```

## Base images

A **base image** is (1) built **from scratch** and (2) meant for other images to extend.

- `hello-world` is a base image because it is built `FROM scratch`.
- More commonly a base image is a **Linux distribution**, e.g. `docker pull centos`. These are larger because they include the distro's **user space**.

### What does "from scratch" mean?

Linux = **kernel space** + **user space**:

| Part | Filesystem | Contents |
|:--|:--|:--|
| Kernel space | **bootfs** | Bootloader and kernel. Unmounted after boot |
| User space | **rootfs** | `/dev`, `/proc`, `/bin`, `/etc`, `/lib`, … |

A container **reuses the host kernel**, so an image only needs a **rootfs**. `scratch` is an empty rootfs: the hello-world image contains a single **statically linked binary** and no `/bin` or `/lib`.

{: .example }
> **HW2 Q1 idea — inspect the hello-world root filesystem.** The container exits immediately, so you can't `exec` into it. Instead:
> ```bash
> docker create --name hw hello-world
> docker export hw | tar -t          # list the rootfs: just /hello (plus Docker's /dev, /etc, /proc stubs)
> # or: docker cp hw:/ ./hw-rootfs
> ```
> You'll find one static binary and no shell, no `/bin`, no `/lib`.

### Running several Linux distributions on one kernel

Distributions differ in their **rootfs** (user space), not their kernel: Ubuntu uses `apt`, CentOS uses `yum`. So Docker can run Ubuntu and CentOS containers side by side on one host.

{: .example }
> Host kernel: 6.2.0-26. Start and enter a CentOS 8 container; `/etc/redhat-release` confirms CentOS 8, but `uname -r` shows **6.2.0-26**, the **host's** kernel, not the 4.x kernel CentOS 8 normally ships with.
>
> **A container cannot upgrade its kernel.**

## Extending a base image

```dockerfile
FROM debian                     # ① build on top of the Debian base image
RUN apt-get install -y emacs    # ② install Emacs
RUN apt-get install -y apache2  # ③ install Apache2
CMD ["/bin/bash"]               # ④ run bash when the container starts
```

Each instruction that changes the filesystem adds a **layer** on top of the previous one.

## Why layers?

**Resource sharing.** Many images can share the same base image, and Docker keeps **only one copy** of each layer on disk and in memory.

### Modifying a read-only image: copy-on-write

- Image layers are **read-only**.
- Starting a container adds a thin **writable container layer** on top.
- A file is **copied up** into the container layer **only when it is modified** → **copy-on-write**.
- So the container layer stores **only the changes**; the image underneath is untouched and still shared.


{% include fig.html src="l08-image-layers.svg" caption="Read-only image layers shared by all containers, with a thin writable layer per container." %}

### Layer conflicts

If two layers contain the same path (say `/a`), the container searches **top to bottom** and the **upper layer wins**: upper directories overlay lower ones.

```
  ┌──────────────────────────┐  writable container layer  (changes only)
  ├──────────────────────────┤  image layer: add apache2  (read-only)
  ├──────────────────────────┤  image layer: add emacs    (read-only)
  ├──────────────────────────┤  base image: debian        (read-only)
  └──────────────────────────┘  host kernel (shared, not in the image)
```

---

## Flashcards

Flip through the key facts from this lecture. Mark each card **Got it** or **Again**; the round ends when you know them all.

{% include flashcards.html decks="l08" %}

## Check yourself

<details markdown="block">
<summary>1. Ten containers run from the same 200 MB Ubuntu image. Roughly how much disk do the image layers use?</summary>

About 200 MB: the read-only layers are stored once and shared. Each container adds only its own writable layer for the files it changes.
</details>

<details markdown="block">
<summary>2. Why is a CentOS image much bigger than hello-world?</summary>

It carries a full user-space rootfs (shell, libraries, package manager). hello-world is one static binary built FROM scratch.
</details>

<details markdown="block">
<summary>3. A container edits /etc/hosts from the image. What happens to the image?</summary>

Nothing. The file is copied up into the container's writable layer and edited there (copy-on-write). The image layer stays read-only.
</details>
