# Contributing to Linux HiSTB

Thank you for your interest in Linux HiSTB.

- **Detailed workflow, coding standards, and test gates**: read [`linux-histb/bsp/CONTRIBUTING.md`](https://github.com/linux-histb/bsp/blob/main/CONTRIBUTING.md).
- **Issues and board proposals**: track bugs and hardware support discussions centrally in [`linux-histb/bsp/issues`](https://github.com/linux-histb/bsp/issues) and [`linux-histb/bsp/discussions`](https://github.com/linux-histb/bsp/discussions).
- **Component changes**: submit U-Boot, TF-A, and Linux patches in their respective repositories (`histb` / `histb-6.18.y`), then update `sources.lock` in `linux-histb/bsp` with the reviewed commit and tree SHA.
- **DCO required**: sign off every commit with `git commit -s` (`Signed-off-by:`).
- **Keep private assets out of Git**: never commit vendor firmware dumps, DDR `Auxcode` slices, device MAC/serial profiles, or SSH keys.
