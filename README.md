# Xyvora

A gaming-focused operating system for hardware nobody else wants.

Xyvora is a small OS, an optimization panel, a browser built for playing games, and a
cloud-gaming front end — all designed to run on a cheap, ancient, fanless Chromebook with
almost no disk space and barely any RAM.

The machine we are building it for is the **Acer C720**. Not "compatible with" it, not
"also runs on" it. The C720 *is* the target. Every decision in this project comes from that
one sentence, and if something doesn't fit on a 2 GB / 16 GB C720, it doesn't ship.

---

## Status

**Early.** Right now this repository holds the design documents — this README is the
specification. There is no installable build yet, no ISO to download, and nothing to flash.
When there is, it will say so here, with the exact image size and the exact model it was
tested on.

If you are here expecting to install something today: you can't yet. If you are here because
you have a C720 in a drawer and want it to do something useful again: you're in the right
place, and this is the plan.

---

## The target machine: Acer C720

Released in 2013, sold by the truckload to schools, and now available secondhand for less
than the price of lunch. It is a genuinely good piece of hardware — a real x86 CPU, no fan,
all-day battery — wrapped around the two smallest numbers in computing: **2 GB of RAM and
16 GB of storage.**

### Specifications

| Component | Specification |
| --- | --- |
| **CPU** | Intel Celeron 2955U — Haswell, 2 cores / 2 threads, 1.4 GHz, no turbo, 2 MB cache, 15 W TDP |
| **GPU** | Intel HD Graphics (Haswell), shared memory, hardware H.264 decode |
| **RAM** | 2 GB DDR3L-1600 (some models 4 GB) — **soldered to the board, not upgradable** |
| **Storage** | 16 GB or 32 GB M.2 2242 SSD — **replaceable** |
| **Display** | 11.6" 1366 × 768 TN panel (the C720P adds touch) |
| **Battery** | 3-cell, ~8.5 hours rated, charges over the original barrel jack |
| **Weight** | 1.25 kg / 2.76 lb |
| **Ports** | 1 × USB 3.0, 1 × USB 2.0, HDMI, SD card reader, 3.5 mm combo jack |
| **Wireless** | 802.11 a/b/g/n dual-band, Bluetooth 4.0 |
| **Webcam** | 720p |
| **Cooling** | **Fanless** — passive heatsink only |
| **Firmware** | Chrome OS with developer mode and legacy boot (SeaBIOS) support |
| **Original OS** | Chrome OS |

### The two numbers that define the project

**16 GB of storage.** After the factory Chrome OS install and its recovery partition, a
stock 16 GB C720 has roughly 8–10 GB free. That is not a lot of room. A modern browser
alone can install a bigger footprint than that. Xyvora's entire installed system, including
its browser, has to fit inside the space a single game uses today.

**2 GB of RAM.** The operating system, the compositor, the browser, and whatever is playing
the game all share two gigabytes. Chrome OS idled around 700 MB–1 GB on this machine and
was considered lean. We have to be leaner, and we have to survive a browser tab.

Everything else — the fanless chassis, the 15 W CPU, the 768-pixel-tall screen — is a
secondary constraint that shapes the design but rarely the headline.

---

## Why the C720

It is the perfect worst-case target:

- **Cheap and plentiful.** Schools bought them in bulk and dumped them in bulk. A working
  one costs less than a decent dinner.
- **It has a real x86 CPU.** Not an ARM tablet chip, not a locked-down console. A Haswell
  core with a real instruction set and a real Linux story.
- **No fan.** Nothing to clog, nothing to spin, nothing to hear. Silence is a feature.
- **All-day battery.** 8.5 hours on a machine from 2013 still beats most gaming laptops.
- **The storage is replaceable.** The RAM is soldered, but the M.2 2242 SSD pops out. A
  128 GB drive is a $20 upgrade that turns this from a toy into a real machine.
- **Legacy boot works.** Developer mode plus SeaBIOS means we can boot something that isn't
  Chrome OS. That is the entire prerequisite for this project.

If Xyvora runs well here, it runs well anywhere. Every other machine is easier.

---

## Design constraints, in numbers

These budgets are the contract. A feature that doesn't fit does not get built, or it gets
moved to the cloud.

### Storage budget — installed system, 16 GB C720

| Slice | Target | Notes |
| --- | --- | --- |
| Bootloader + kernel | ~250 MB | One kernel, no fallback bloat |
| Read-only base system | ~2 GB | Compressed, single image, verified at boot |
| Writable layer | ~1.5 GB | Settings, accounts, update staging |
| Swap file | ~1 GB | On top of compressed RAM swap (see below) |
| Browser + shader caches | ~1 GB | Pruned automatically on shutdown |
| **Installed total** | **≈ 5.75 GB** | Leaves ~8 GB free on a stock 16 GB drive |
| Free headroom | remainder | Room for an update to download *before* it installs |

The goal is a system that installs in **under 6 GB** and still leaves more than half the
drive empty, because an update that can't download is a bricked machine.

### RAM budget — 2 GB C720

| Consumer | Target | Notes |
| --- | --- | --- |
| Kernel + drivers | ~150 MB | Trimmed config, no unused modules |
| Base system services | ~200 MB | One supervisor, no per-service waste |
| Compositor / shell | ~250 MB | The desktop itself |
| Gaming browser (one tab) | ~350 MB | The browser is the biggest single app |
| Cloud gaming stream client | ~250 MB | Video decode runs on the GPU |
| **Headroom** | **~800 MB** | Space for the OS to breathe and recover |

Compressed RAM swap (zram) is on by default, so a burst of pressure degrades gracefully
instead of freezing the machine. The out-of-memory killer is tuned to sacrifice the browser
tab before it sacrifices the session.

---

## Design principles

1. **Nothing big lives on the disk.** Games, textures, assets, saves — they stream or they
   don't happen. Local storage is for the OS and caches, nothing else.
2. **Every megabyte of RAM is budgeted.** "It'll probably fit" is not a budget. Each service
   has a ceiling and a test that enforces it.
3. **Idle should be silent and cool.** On a fanless 15 W Haswell, sustained load is heat,
   heat is throttling, and throttling is a bad experience. Background work is rare and
   short.
4. **The heavy lifting happens on the server.** Cloud gaming exists precisely because this
   machine cannot render modern games. We lean on that instead of fighting it.
5. **Stock hardware, no upgrades required.** A 2 GB / 16 GB C720 is the minimum target. A
   4 GB / 32 GB unit is the recommended one. Neither needs a soldering iron.
6. **Boring technology wins.** Nothing clever, nothing experimental, nothing that needs a
   recent CPU feature. On hardware this old, reliability *is* the feature.

---

## What's in the box (planned)

### 1. The OS

A minimal, read-only-root operating system built around the C720's actual hardware. Small
enough to live in the storage budget above, quiet enough to run fanless, and boring enough
to trust. Updates are atomic — either the whole system image swaps or nothing changes.

### 2. The optimization menu

One panel that exposes the few knobs that actually matter on this hardware: power profile,
CPU governor, swap behavior, cache clearing, what starts at boot, and how much of the RAM
budget each component is using. No hundred-setting config file — a short list of switches
with a visible effect on thermals, battery, and responsiveness.

### 3. The gaming browser

A browser that is not a general-purpose web platform wearing a hat. Built for opening a
game, a launcher, or a storefront, and staying out of the way: low idle memory, aggressive
tab suspension, no background telemetry, GPU-accelerated video decode so streams stay cheap.

### 4. Cloud gaming

The reason the machine is viable at all. Streamed games run on a server and arrive as a
video feed the C720's GPU can decode in hardware. The local machine's job is to decode video
and send input — both of which a 2013 Celeron does well. This is where the RAM and storage
budgets pay for themselves: almost nothing is installed, and almost nothing is computed
locally.

---

## Minimum and recommended hardware

| | Minimum | Recommended |
| --- | --- | --- |
| Model | Acer C720 (2 GB / 16 GB) | Acer C720 (4 GB / 32 GB) or 2 GB + swapped SSD |
| RAM | 2 GB | 4 GB |
| Storage | 16 GB | 32 GB, or any M.2 2242 SSD |
| Experience | Runs, tightly | Comfortable headroom |

The 2 GB / 16 GB machine is the floor we design against, not a supported-afterthought. But
honestly: if you have a 16 GB model, a 128 GB M.2 2242 drive costs about $20 and removes the
single most painful constraint in this document.

---

## Caveats before you get excited

- **Installing anything else erases Chrome OS.** Enabling developer mode and legacy boot on
  a C720 is a one-way trip unless you restore the original image. Read the process before
  you start, and back up anything you care about.
- **The RAM is soldered.** There is no RAM upgrade. 2 GB is 2 GB forever.
- **The 16 GB drive is the tight one.** The 32 GB model has real breathing room; the 16 GB
  model is where the storage budget earns its keep.
- **The panel is 1366 × 768.** Interfaces have to be designed for 768 pixels of height, not
  scaled down from a desktop layout.
- **Fanless means it throttles.** Long compiles, local rendering, or anything sustained will
  heat-soak and slow down. Cloud gaming sidesteps this; local heavy work does not.
- **This is a 2013 machine.** Some C720 units have had a hard life. Check the battery health
  and the SSD before you plan around one.

---

## Roadmap

1. Write down the constraints. ← *you are here*
2. Pick and trim a base system that fits the storage and RAM budgets.
3. Boot it on real C720 hardware and measure — idle RAM, install size, boot time, battery.
4. Build the optimization menu.
5. Build the gaming browser.
6. Wire up cloud gaming.
7. Publish the first image, with its real size and the model it was tested on.

Every step is judged against the same question: **does it still fit on a 2 GB / 16 GB
C720?**

---

## Contributing

This project has one rule and it is not negotiable: a change that pushes the installed
system past ~6 GB, or pushes idle RAM past the budget above, does not get merged. Bring
numbers with your pull request, not opinions.

If you have a C720, you are the most valuable contributor here — you have the hardware
everyone else is guessing about. Tell us what actually happens.
