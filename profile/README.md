<div align="center">

# Linux HiSTB

**Open-source boot, firmware, kernel, and Debian platform for HiSilicon and Goke arm64 devices.**

English | [Simplified Chinese](https://github.com/linux-histb/.github/blob/main/profile/README.zh-CN.md)

[![CI](https://github.com/linux-histb/bsp/actions/workflows/ci.yml/badge.svg)](https://github.com/linux-histb/bsp/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/linux-histb/bsp)](https://github.com/linux-histb/bsp/blob/main/LICENSE)

</div>

Linux HiSTB provides an open-source bootloader, secure monitor and standby firmware, mainline-based Linux kernel, RAM rescue environment, and Debian root filesystem recipes for HiSilicon and Goke arm64 set-top boxes. Board-specific hardware parameters live in declarative profiles so additional verified devices integrate without platform forks.

## Quick start

Install the [Ubuntu 24.04 host dependencies](https://github.com/linux-histb/bsp#quick-start) on a case-sensitive filesystem without spaces, then replace `<board>` with a verified ID from [Supported hardware](#supported-hardware):

```sh
git clone https://github.com/linux-histb/bsp.git
cd bsp
export BOARD='<board>'
export HISTB_DEV_PUB="$HOME/.ssh/id_ed25519.pub"
make prepare
make check
make release
make verify
make uboot
```

## What it provides

- Position-independent U-Boot 2026.10 support with open-source text DDR register tables and USB/eMMC boot handoff.
- TF-A BL31 secure monitor and open-source 8051 NEC infrared standby/wake firmware.
- Linux 6.18.y integration covering HS400 eMMC with 50 MHz fallback, hardware TRNG, dual-stream ALSA, Mali-450 Lima, HiVXE-2.0 media codecs, HDMI CEC, and factory IR maps.
- Reproducible `sources.lock` builds, read-only RAM diagnostics, guarded USB recovery, and clean Debian 13 (`trixie`) rootfs assembly.

## Board and SoC profiles

Each `BOARD` selects its wiring, SoC resources, storage map and root filesystem overlay. Builds isolate locks, patches, firmware settings and artifacts by board. [Board profiles](https://github.com/linux-histb/bsp/blob/main/boards/README.md) support five-partition and sector-based eMMC maps, standalone uImages, Android v1 containers with 16 KiB pages and an optional daily initramfs.

The [GK6323V100C driver guide](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) details per-IP kernel driver coverage, hardware test status, and which optional SoC blocks stay disabled by default until verified on a target board.

## Supported hardware

| BOARD | Device | SoC | Guides |
| --- | --- | --- | --- |
| `cm311-5-mv033v02` | [China Mobile CM311-5 ZG (MV033V02)](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/README.md) | [GK6323V100C](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) | [First-time migration](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/docs/migration.md) |
| `e900v20d-mbg01` | [Skyworth E900V20D (5800-2AMBG01)](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/README.md) | [GK6323V100C](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) | [First-time migration](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/docs/migration.md) |

Only physically verified board revisions are listed.

## Repositories

| Repository | Responsibility |
| --- | --- |
| [bsp](https://github.com/linux-histb/bsp) | Declarative board profiles, pinned builds, RAM rescue, Debian rootfs recipes, issues, and discussions |
| [u-boot](https://github.com/linux-histb/u-boot/tree/histb) | AArch32 bootloader, DDR register compiler, and USB/eMMC boot support |
| [trusted-firmware-a](https://github.com/linux-histb/trusted-firmware-a/tree/histb) | TF-A BL31, PSCI system-off, and open-source 8051 IR standby firmware |
| [linux](https://github.com/linux-histb/linux/tree/histb-6.18.y) | Linux 6.18.y kernel integration, device trees, and drivers |
| [.github](https://github.com/linux-histb/.github) | Organization profile and community health defaults |

## Documentation, community, and contributing

- [BSP build guide](https://github.com/linux-histb/bsp#readme) · [First-time Android migration (CM311-5 ZG)](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/docs/migration.md) · [First-time Android migration (E900V20D MBG01)](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/docs/migration.md)
- [Board profiles](https://github.com/linux-histb/bsp/blob/main/boards/README.md) · [RAM rescue](https://github.com/linux-histb/bsp/blob/main/rescue/README.md) · [Debian root filesystem](https://github.com/linux-histb/bsp/blob/main/rootfs/README.md)
- [Discussions](https://github.com/linux-histb/bsp/discussions) · [Contributing guide](https://github.com/linux-histb/bsp/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/linux-histb/.github/blob/main/SECURITY.md)

## Acknowledgments

Linux HiSTB builds upon foundational GK6323/Hi3798 Linux kernel drivers, device trees, TF-A `gk6323v100c` BL31 platform support, and the AArch32 boot trampoline pioneered by `hiper25` and the [HiSilicon-Development](https://github.com/HiSilicon-Development) community, as well as upstream [U-Boot](https://docs.u-boot.org/), [Trusted Firmware-A](https://www.trustedfirmware.org/), [Linux](https://www.kernel.org/), [Mesa](https://www.mesa3d.org/) (Lima), and [Debian](https://www.debian.org/).

Linux HiSTB is an independent open-source project and is not affiliated with, authorized by, or endorsed by HiSilicon, Goke, China Mobile, or any hardware manufacturer.
