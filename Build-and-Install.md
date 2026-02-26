# Build and Install

## Build targets

- PiOS: Debian Trixie 13
```bash
sudo apt-get install vim-nox clang llvm libssl-dev \
     linux-headers-6.12.62+rpt-rpi-v8 \
     libdrm-dev libegl1-mesa-dev libgles2-mesa-dev \
     libgbm-dev  libasound2-dev
```
- Clone Pistorm64: 
```bash
git clone https://github.com/akadata/pistorm64
```

- User and Groups:
```bash
# Create group pistorm with GID 1001 (only if it doesn't already exist)
sudo groupadd pistorm 2>/dev/null || true

# Create system user pistorm, primary group pistorm, home /opt/pistorm64, no-login shell
sudo useradd \
    -g pistorm \
    -d /opt/pistorm64 \
    -s /usr/sbin/nologin \
    -r \
    pistorm 2>/dev/null || true

# Add your user to pistorm group
sudo usermod -aG pistorm $USER```


- Full Install:
```bash
cd ~/pistorm64
make full
```

- UAE JIT backend (bring-up/developer use only): JIT does not currently work 
  and having found we don't actually need JIT, it may be removed.
  Choice 343x A600 9.97x A4000 68040 @25MHz speed with 189Mips, 104 MFlops and 
  181953 truthful Dhrystones and 3.77x Chip. 1120x Fast 1123x ROM speeds 
  with Virtual Amiga status on SysInfo 4.5b12 or fake it with JIT and a 12mb binary vs 2.2M without 
  on a standard kernel and almost double those with custom kernel 
```
make USE_UAE_JIT=0 uae-jit
```

- Clean:
```
make clean
```

- Emulator and partial rebuilds 
```bash
make -j4 emulator 
``` 

- Kernel module:
```
make kernel_module
make kernel_install
```

- Disable RTG or ALSA if needed:
```
make USE_RAYLIB=0
make USE_ALSA=0
```

## Install layout (runtime)

The canonical runtime layout is:

- `/opt/pistorm64/emulator`
- `/opt/pistorm64/a314/` (all A314 host services)
- `/opt/pistorm64/data/` with `lsegout.bin`, `adfs/`, `fs/`, `a314-shared/`

Do not place Python code under `data/a314-shared/`.

## Environment variables

The emulator sets the following before starting A314 services:

- `PISTORM_ROOT`
- `PISTORM_A314`
- `PISTORM_DATA`
- `A314_SHARED`
- recommended: `A314_CONF`, `A314_FS_CONF`

All Python services must use env-based paths (no `~` or hard-coded `/opt`).

## Runtime recommendation

- Use Musashi/non-JIT for normal operation.
- JIT remains under active bring-up and is not yet a stable production path.

- Make help: 
```bash
Available targets:
make                             Build emulator (kmod backend default)
make PISTORM_KMOD=0              Build emulator with legacy userspace GPIO - Depreciated. 
make clean                       Remove build artifacts
make amiga-net                   Build Amiga net driver (.device)
make amiga-net64                 Build Amiga net64 driver (.device)
make amiga-piscsi                Build Amiga PiSCSI driver + bootrom
make amiga-piscsi64              Build Amiga PiSCSI64 Z3 driver + bootrom
make amiga-pirtg64               Build Amiga PiRTG64 driver (.card)
make amiga-ahi                   Build Amiga AHI driver (.audio)
make amiga-pissa                 Build Amiga PISSA crypto tools
make amiga-pissl                 Build Amiga PISSL TLS tools
make amiga-all                   Build all Amiga-side drivers
make amiga-clean                 Clean Amiga-side driver build artifacts
make piscsi64-remote             Build PiSCSI64 remote export daemon (Linux/Unix)
make piscsi64-remote-server      Build PiSCSI64 remote export daemon alias (Linux/Unix)
make piscsi64-remote-client      Build PiSCSI64 remote probe client
make install [PREFIX=… DESTDIR=…] Install emulator, data/, configs, piscsi.rom + piscsi64.rom, a314 files
make install-boot-firmware       Safely install boot/firmware config+cmdline (preserves current root=, rootfstype=)
make uninstall [PREFIX=… DESTDIR=…] Remove installed tree
make kernel_module               Build pistorm.ko + z3bus.ko (out-of-tree)
make kernel_module_pistorm       Build pistorm.ko only (out-of-tree)
make kernel_module_z3bus         Build z3bus.ko only (out-of-tree)
make kernel_install              Install pistorm.ko + z3bus.ko via kernel_module/Makefile (no build)
make kernel_install_build        Build + install pistorm.ko + z3bus.ko
make kernel_install_pistorm      Install pistorm.ko only via kernel_module/Makefile
make kernel_install_z3bus        Install z3bus.ko only via kernel_module/Makefile
make kernel_clean                Clean kernel module build outputs
make                             Build interactive bus monitor
make full                        Stop emulator, rebuild kmod+userland, install
make uae-jit                     Build UAE AArch64 JIT objects (libuae.a)
make uae-opcodes                 Regenerate UAE CPU/JIT opcode tables
```
