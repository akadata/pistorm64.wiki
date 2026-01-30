# CPLD Setup (WIP)

This page is a work in progress. Expect rough edges, missing screenshots, and the occasional FC-line gremlin.

The goal here is simple:

* Get a working toolchain on a modern Linux box (Arch in these examples).
* Detect a USB-Blaster-style programmer.
* Build and flash the PiStorm FC CPLD image.
* Capture enough data from testers to make this repeatable.

This page does not try to cover full hardware bring-up, board revisions, or jumper settings on every clone under the sun. Those belong in board-specific sub-pages.

## 1. Scope

Covered here:

* Installing Intel Quartus / ModelSim on Arch Linux.
* Detecting USB-Blaster compatible programmers.
* Building PiStorm FC CPLD bitstreams from the repo RTL.
* Programming via Quartus GUI or command line.
* What information to report back when something fails.

Not covered (yet):

* Full signal-level documentation of the FC line.
* Board-specific jumper settings or alternate CPLD pinouts.
* Timing margins or oscilloscope-level debugging.

## 2. Requirements

You need:

* A supported USB-Blaster or compatible JTAG programmer.

* Intel/Altera Quartus Lite (20.1 used in the examples).

* Access to the PiStorm FC RTL under:

  `rtl/fc_amiga/fc_amiga/`

* A PiStorm FC-capable board wired correctly to the CPLD.

Hardware must be connected in a safe state:

* Amiga powered down while wiring JTAG.
* No hot-plugging JTAG on a live, glitchy bus.
* Check polarity on the JTAG header twice before powering anything.

## 3. Tooling on Arch Linux

On Arch, Quartus Lite can be installed from AUR:

```bash
yay -S quartus-free-devinfo-arria_lite
```

This installs the Intel FPGA tools under:

* Quartus: `/opt/intelFPGA/20.1/quartus/`
* ModelSim: `/opt/intelFPGA/20.1/modelsim_ase/bin/`

Example contents of the ModelSim bin directory:

```text
drill      jobspy  qhgencomp  qhsim     qvlcom    sm_entity  vcover  vencrypt   vlib   vopt  wlf2log     xml2ucdb
dumplog64  qhcvt   qhlib      qrun      sccom     triage     vcd2wlf vdel       vlog   vovl  wlf2vcd
flps_util  qhdel   qhmake     qverilog  scgenmod  vcom       vdir    vgencomp   vmake  vsim  wlfman
hm_entity  qhdir   qhmap      qvhcom    sdfcom    vcd2wlf    verror  vhencrypt  vmap   vrun  wlfrecover
```

Other distros will have different install paths, however the flow is the same: Quartus + jtagconfig must be present and runnable.

## 4. USB-Blaster detection

First make sure the host can see the programmer at all.

After plugging in the USB-Blaster:

```bash
dmesg | tail
```

You should see the device attach on USB.

Then ask Quartus which JTAG devices are visible:

```bash
sudo /opt/intelFPGA/20.1/quartus/bin/jtagconfig
```

Typical outcomes:

* JTAG chain listing one or more FPGA/CPLD devices → good.
* "Insufficient port permissions" → the device exists, however permissions are wrong.
* Nothing at all → either wrong cable, wrong USB port, or programmer not supported.

Running `jtagconfig` as root usually bypasses permissions:

```bash
sudo /opt/intelFPGA/20.1/quartus/bin/jtagconfig
```

Long-term, a udev rule is recommended so normal users can access the programmer without sudo. Vendor/product IDs depend on the specific USB-Blaster clone, so those are not hard-coded here.

## 5. PiStorm FC RTL layout

PiStorm FC RTL lives under:

```text
rtl/fc_amiga/fc_amiga/
```

Key files:

* `pistorm_fc.v` – FC line and related CPLD logic for the Amiga bus.
* `README.md` – pinout and behavioral notes.
* `build_svf.sh` – helper script to drive Quartus and produce an `.svf` for programming.

First step is always to read the local README:

```bash
cd rtl/fc_amiga/fc_amiga
less README.md
```

That file should describe:

* Target device (CPLD/FPGA type).
* JTAG chain expectations.
* Any board-specific quirks for this RTL block.

## 6. Building an SVF bitstream

From the repo root:

```bash
cd rtl/fc_amiga/fc_amiga
./build_svf.sh
```

Expected behaviour:

* Quartus command-line tools run.
* A `.svf` programming file is generated in the same directory (or a documented output directory).

If the script fails:

* Capture the full terminal output.
* Note your Quartus version and any AUR package versions.
* Check that `quartus_sh` and related tools exist under `/opt/intelFPGA/20.1/quartus/bin/`.

Do not guess at switches in the script. The script is the canonical flow; if it breaks, that is useful data.

## 7. Programming the CPLD

### 7.1 Quartus GUI (Programmer)

1. Start Quartus.
2. Open **Programmer** (Tools → Programmer).
3. Click **Hardware Setup** and select your USB-Blaster.
4. Press **Auto Detect** to scan the JTAG chain.
5. Add the generated `.svf` or device-specific `.pof`/`.sof` file.
6. Tick **Program/Configure**.
7. Press **Start**.

Watch the status:

* "100% (Successful)" → good.
* Any error messages → note them exactly for the test report.

### 7.2 Command-line flow (generic)

The exact command depends on device type (CPLD vs FPGA), however the basic pattern starts with confirming the chain:

```bash
sudo /opt/intelFPGA/20.1/quartus/bin/jtagconfig
```

For some devices, programming is done via `quartus_pgm`:

```bash
sudo /opt/intelFPGA/20.1/quartus/bin/quartus_pgm -m jtag -o "p;output_file.pof"
```

or via SVF playback tools depending on your board and flow. The `build_svf.sh` README should state the correct invocation for this design.

## 8. FC mode and software integration

Status as of this document:

* FC mode is present in RTL however is stubbed in software and not yet enabled by default.
* The CPLD image described here is primarily for bring-up and validation, not for end-user production yet.
* The emulator and kernel-side components will grow into this FC support once timing and mappings are proven stable.

In practice that means:

* Expect "it programs and the board still boots" as the first level of success.
* FC-specific behaviour (for example, new cycles, extra address decoding) may not yet be exercised by current software.

## 9. Known issues and practical notes

* Some Linux systems require root for JTAG access unless udev rules grant user-level permissions to the programmer device node.
* Dark GTK themes can make parts of the Quartus UI (notably Pin Planner and Assignment Editor) unreadable. Running with a light theme saves eye strain.
* Not all USB-Blaster clones behave the same. Some work perfectly, some need extra udev tweaks, some are unreliable on certain USB controllers.

Hardware safety:

* Never flash a CPLD while the Amiga is in an unknown power state.
* Do not change JTAG connections with power applied to either end.
* If the Amiga fails to boot after flashing, power down immediately and re-check the bitstream and pin mapping.

## 10. What testers should report

To make this page better than a vague "it worked for me", please report:

1. **Board and CPLD**

   * Exact board model (PiStorm FC variant, custom carrier, etc.).
   * CPLD / FPGA type and markings (for example, EPM240T).

2. **Programmer**

   * USB-Blaster or clone model.
   * Any extra adapters, level shifters, or JTAG interface boards.

3. **Host environment**

   * OS and version (for example, Arch Linux, kernel version).
   * Quartus version (for example, 20.1 Lite via AUR `quartus-free-devinfo-arria_lite`).
   * Whether you needed root or custom udev rules.

4. **JTAG detection**

   * Output of:

     ```bash
     /opt/intelFPGA/20.1/quartus/bin/jtagconfig
     ```

   * Whether the device was detected first time or required cable tweaks.

5. **Build results**

   * Result of `./build_svf.sh` (success/failure).
   * Any error messages from Quartus command-line tools.

6. **Programming outcome**

   * Whether programming completed successfully.
   * Any status/warning
