# Kernel PiStorm64 JANUS Bus Engine – RTG Setup (PiGFX / Picasso96)

This guide documents the **correct, repeatable** way to enable RTG on **Kernel PiStorm64 (JANUS Bus Engine)** systems. It exists because the crucial details are usually scattered across forums, half‑remembered posts, and outdated CGX-era advice.

This is **not** a generic PiStorm RTG guide. It reflects how PiStorm64 actually works today: Pi-side DRM + Raylib + PiGFX feeding Picasso96 on the Amiga.

---

## What RTG Means in PiStorm64

RTG on PiStorm64 consists of three layers:

1. **Pi-side graphics output**
   Kernel PiStorm64 uses DRM/KMS + Raylib on the Raspberry Pi to render a framebuffer.

2. **PiGFX card driver**
   `pigfx020.card` (formerly `pigfx020.card`) is the Picasso96 **card driver** that bridges the Pi-side framebuffer to the Amiga.

3. **Picasso96 on the Amiga**
   Picasso96 provides screen modes, memory handling, and application integration.

Only when **all three** are present does RTG work correctly.

---

## Prerequisites

### Hardware

* Amiga with PiStorm / PiStorm64 installed
* Raspberry Pi (Pi Zero W2, Pi 4, or Pi 5 supported)
* HDMI monitor connected to the Pi

### Software (Amiga side)

* Workbench 3.1 or later
* Picasso96 installed (Aminet or iComp version)

### Software (Pi side)

* Kernel PiStorm64 built and working
* PiGFX enabled in your config

---

## Step 1 – Obtain Picasso96

You need **Picasso96 itself** before PiGFX can work.

Choose one:

* **Aminet (shareware)**
  Download `Picasso96.lha` from Aminet

* **iComp (commercial, recommended)**
  Purchase from [https://icomp.de/](https://icomp.de) (registration required)

Extract the archive on the Amiga.

---

## Step 2 – Prepare Kernel PiStorm64 (Pi Side)

Stop the emulator or service:

```
sudo systemctl stop pistorm64
```

Update the source tree (clean tree assumed):

```
cd ~/pistorm64
git pull --ff-only
```

If you have local changes:

```
git reset --hard
```

Rebuild:

```
make clean
make
```

Flash CPLD/bitstream only if required by your hardware revision:

```
./flash.sh
```

---

## Step 3 – Enable RTG in the Config

Edit your config file (example: `default.cfg`):

```
setvar rtg
setvar piscsi6 platforms/amiga/pistorm.hdf
```

Start the emulator:

```
sudo ./emulator --config default.cfg
```

Boot the Amiga.

---

## Step 4 – Install Picasso96 on the Amiga

From the extracted `Picasso96Install` directory:

* Run **Setup**
* Click **Proceed** for all prompts
* When asked to select a graphics card:

  * You may select **none**
  * If the installer aborts, select **Picasso IV** as a placeholder
* Install to default locations (`SYS:Libs`, etc.)
* When prompted for **P96_PrinterPatch** → select **No**

Complete the install.

---

## Step 5 – Install PiGFX Card Driver (Critical Step)

This is the part most guides get wrong.

### The PiGFX card driver file

* File name: `pigfx.card` (older builds: `pigfx020.card`)
* This is **not** a monitor file

### Correct install location

```
LIBS:Picasso96/
```

Example:

```
copy pigfx020.card LIBS:Picasso96/
```

This replaces the existing PiGFX card driver.

**Do NOT place this file in `DEVS:Monitors/`.**

---

## Step 6 – Run PiGFX Installer (PiStorm Utility Disk)

From the PiStorm utility drive:

```
PISTORM:rtg/PiGFX Install/PiGFX Installer
```

* Accept all defaults
* When prompted, point it to your **Picasso96Install** directory
* Proceed until completion

This step wires PiGFX into Picasso96 properly.

---

## Step 7 – Define RTG Modes

Open:

```
Workbench → Prefs → Picasso96Mode
```

* Select **PiStorm RTG (PiGFX)**
* Scroll down and click **Save**
* Reboot when prompted

After reboot:

```
Workbench → Prefs → ScreenMode
```

* Select a PiGFX mode (start with **1280×720 HiColor**)
* Click **Save**

The Pi HDMI output will now display Workbench.

---

## Notes and Caveats

* **Real3D 1.4 does NOT use RTG**
  Disable RTG for Real3D benchmarking to keep results honest.

* **RTG output depends on DRM device selection**
  For deterministic output, set environment variables:

```
PISTORM_ROOT=/opt/pistorm64
RAYLIB_DRM_DEVICE=/dev/dri/card0
RAYLIB_DRM_CONNECTOR=HDMI-A-1
```

* **Pi boot without HDMI** may default to composite output. Configure `config.txt` to force HDMI.

---

## Final Result

You now have:

* Pi-side GPU rendering via DRM + Raylib
* PiGFX acting as a virtual graphics card
* Picasso96 providing native RTG modes
* A clean, reproducible RTG setup for Kernel PiStorm64

Cold drink optional, but strongly recommended.