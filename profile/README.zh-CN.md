<div align="center">

# Linux HiSTB

**面向海思与国科微 arm64 设备的开源引导、固件、内核与 Debian 平台。**

[English](https://github.com/linux-histb) | 简体中文

</div>

这是组织主页唯一的中文入口。各子系统的详细技术文档、板级档案与贡献规范统一在 [bsp](https://github.com/linux-histb/bsp) 仓库中以英文维护，构建总览亦可查阅 [BSP 中文入口](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md)。

Linux HiSTB 为海思与国科微 arm64 机顶盒提供从开源引导器、安全监控与待机微码、主线化 Linux 内核、纯内存救援系统到 Debian 根文件系统的完整开源方案。单板硬件差异收纳在声明式配置目录中，后续新增已验证机型无需分叉平台代码。

## 快速开始

在区分大小写且路径无空格的 Ubuntu 24.04（或 WSL2）环境中安装[构建依赖](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md#快速开始)，将 `<board>` 替换为下表中的已验证板型标识：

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

## 核心能力

- 位置无关 U-Boot 2026.10 引导支持，采用开源纯文本 DDR 寄存器表编译方案与 USB/eMMC 双路径引导。
- TF-A BL31 安全固件与开源 8051 NEC 红外关机待机及冷启动唤醒微码。
- Linux 6.18.y 集成：支持 eMMC HS400 及 50 MHz 自动降级保护、硬件随机数、双路并发 ALSA 音频、Mali-450 Lima 图形、HiVXE-2.0 硬件编解码、HDMI CEC 与原厂遥控映射。
- `sources.lock` 可复现锁定构建、纯内存只读硬件诊断、U 盘受控更新与 Debian 13（`trixie`）根盘装配。

## 板级配置与芯片支持

每个 `BOARD` 单独选择板级连线、芯片资源、分区表和根文件系统覆盖层。构建锁、补丁、固件和产物按板隔离。相同工具可以处理五分区或扇区级 eMMC 布局、独立 uImage 或 16 KiB 页的 Android v1 容器，并按需添加日常启动内存盘。[板级配置指南](https://github.com/linux-histb/bsp/blob/main/boards/README.md)说明如何接入其他板型与芯片。

各芯片 IP 核的内核驱动覆盖、硬件实测状态以及默认关闭的可选板级外设边界，统一记录在 [GK6323V100C 驱动指南](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) 与各芯片说明中。

## 已验证设备

| BOARD | 设备 | SoC |
| --- | --- | --- |
| `cm311-5-mv033v02` | [China Mobile CM311-5 ZG (MV033V02)](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/README.md) | [GK6323V100C](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) |

仅列出经过物理实机验证的硬件版本。

## 源码仓库

| 仓库 | 职责 |
| --- | --- |
| [bsp](https://github.com/linux-histb/bsp) | 声明式板级配置、锁定构建、内存救援与 Debian 根盘配方 |
| [u-boot](https://github.com/linux-histb/u-boot/tree/histb) | AArch32 引导器、DDR 寄存器表编译工具与 USB/eMMC 启动支持 |
| [trusted-firmware-a](https://github.com/linux-histb/trusted-firmware-a/tree/histb) | TF-A BL31、PSCI 关机与开源 8051 红外待机固件 |
| [linux](https://github.com/linux-histb/linux/tree/histb-6.18.y) | Linux 6.18.y 内核集成、设备树与外设驱动 |
| [.github](https://github.com/linux-histb/.github) | 组织主页 |

## 文档与参与贡献

- [BSP 中文总览](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md) · [BSP English Guide](https://github.com/linux-histb/bsp#readme)
- [Board profiles](https://github.com/linux-histb/bsp/blob/main/boards/README.md) · [RAM rescue](https://github.com/linux-histb/bsp/blob/main/rescue/README.md) · [Debian root filesystem](https://github.com/linux-histb/bsp/blob/main/rootfs/README.md)
- [Contributing guide](https://github.com/linux-histb/bsp/blob/main/CONTRIBUTING.md)

Linux HiSTB 是独立开源项目，与海思、国科微、中国移动及任何终端硬件厂商不存在隶属、授权、背书或官方代表关系。
