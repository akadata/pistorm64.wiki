# Build and Install

## Build targets

- PiOS: Debian Trixie 13
```bash
sudo apt-get install vim-nox clang llvm libssl-dev \
     linux-headers-6.12.62+rpt-rpi-v8 \
     libdrm-dev libegl1-mesa-dev libgles2-mesa-dev \
     libgbm-dev  libasound2-dev
```

- Emulator:
```
make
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
- Full - a Complete install and system customisation 
```bash
make full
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
