# Security Policy

## Supported Versions

Security fixes are maintained on the current `main` branch and latest tagged release of [`linux-histb/bsp`](https://github.com/linux-histb/bsp), together with the component commits pinned in `sources.lock`:

| Repository | Supported Branch |
| --- | --- |
| `linux-histb/bsp` | `main` (and latest release tag) |
| `linux-histb/u-boot` | `histb` |
| `linux-histb/trusted-firmware-a` | `histb` |
| `linux-histb/linux` | `histb-6.18.y` |

## Reporting a Vulnerability

Please report suspected security vulnerabilities privately rather than opening a public issue:

- Use **GitHub Private Vulnerability Reporting** on the BSP repository:
  <https://github.com/linux-histb/bsp/security/advisories/new>

Include the affected repository and commit SHA, board ID (`BOARD`), reproduction steps, and potential impact. Do **not** include real device MAC addresses, serial numbers, SSH private keys, or vendor firmware backups.

## Scope and Security Boundaries

In-scope reports include:

- Bypasses of the RAM rescue write guard (`rescue/flash.c`, `scripts/flash_plan.py`) or read-only diagnostic mode (`rescue/audit.c`).
- Command injection, path traversal, or signature/digest verification flaws in BSP build, rootfs, or packaging scripts.
- Leaks or bypasses in `scripts/privacy_scan.py`.
- Memory safety, privilege escalation, or secure-world (`BL31` / `8051` PMOC) issues introduced by Linux HiSTB patches.

Out-of-scope items include vendor BootROM behavior, third-party private DDR training binaries kept outside Git, and physical console/hardware access to an unlocked board.
