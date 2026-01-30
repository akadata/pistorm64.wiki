# PiStorm64 Wiki

Welcome to the PiStorm64 wiki. This is the living notebook for everything around running, hacking, and extending PiStorm64 on real Amiga hardware.

We break the mold a little, 68030, 68881 is default CPU/FPU and untested likely 68020 , 68010, 68000 emulation prevented without changing the compile option to allow min CPU.

The goal: make it easy for someone who just unboxed a Pi and an adapter to get from “bare board” to “daily‑driver Amiga with RTG, network, audio, and storage” – then keep going into deep internals when curiosity demands it.

---

## Start here (on‑ramp)

* **Introduction** – What PiStorm64 is, what it is not, supported machines, and rough feature overview.
* **Quickstart** – Step‑by‑step from SD card flash to Workbench boot.
* **Build & Install** – Building the emulator, kernel module, and tools on Linux; installing to `/opt/amiga`.
* **Configuration** – The `default.cfg` anatomy, mapping RAM/ROM/RTG, enabling PiSCSI, A314, AHI, etc.
* **Platform: Amiga** – How the Pi ties into the Amiga bus, autoconfig, Z2/Z3 memory layout, kickstarts.
* **Compatibility** – Known‑good games, demos, and productivity setups; quirks and workarounds.

---

## Feature guides

Storage & filesystems

* **[PiSCSI](PiSCSI)** – Virtual SCSI devices, HDF layout, RDB, partitions, and boot priority.
* **ADF Read/Write** – Using ADF images as virtual floppies, including write‑back and testing.

Graphics & RTG

* **[RTG](RTG)** – How the RTG card is presented to AmigaOS, Picasso96 config, resolutions, and performance notes.

Communication & integration

* **[A314](A314)** – Shared‑memory link between Amiga and Pi, message passing, and example use‑cases.
* **Remote Workbench** – Running Workbench as a remote session on the Pi, file sharing, and tooling.
* **Networking** – Pi‑side network stack, virtual NIC, TCP/IP stacks (AmiTCP/Roadshow/etc.).

Audio

* **Audio / AHI** – Pi‑backed audio output, AHI modes, latency, and mixer notes.

Hardware specifics

* **Pi0 Mounts** – Mechanical mounting, power, and thermals when using Pi Zero / Pi Zero 2 W.

---

## Development & internals

* **Dev Environment** – Directory layout under `/opt/amiga`, cross‑compilers, and build helpers.
* **Tools** – Diagnostic tools, benchmarks, and scripts used during development.
* **Janus Bus Engine** – The contract between the Amiga side and Linux side for devices like PiSCSI and RTG.
* **CPLD** – Glue logic, pin‑outs, and how the Pi talks to the Amiga bus electrically.
* **Changes & Comparison** – How this fork differs from upstream PiStorm projects (and why).
* **Known Issues** – Current bugs, errata, and temporary workarounds.
* **Troubleshooting** – Boot failures, Guru Meditations, and “it worked yesterday” checklists.

---

## External docs

Some topics live better as dedicated pages or external references:

* **GitHub RTG page** – The main RTG overview and screenshots in the GitHub wiki: [https://github.com/akadata/pistorm64/wiki/RTG](https://github.com/akadata/pistorm64/wiki/RTG)
