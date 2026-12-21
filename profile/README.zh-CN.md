<div align="center">

# Linux HiSTB

**面向海思与国科微 arm64 设备的开源引导、固件、内核与 Debian 平台。**

[English](https://github.com/linux-histb) | 简体中文

</div>

这是组织主页唯一的中文入口。各子系统的详细技术文档、板级档案与贡献规范统一在 [bsp](https://github.com/linux-histb/bsp) 仓库中以英文维护，构建总览亦可查阅 [BSP 中文入口](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md)。

Linux HiSTB 为海思与国科微 arm64 机顶盒提供开源引导器、安全监控与待机固件、基于主线的 Linux 内核、纯内存救援系统以及 Debian 根文件系统配方。各机型硬件参数通过声明式板级配置独立描述，新增经实机验证的设备无需分叉平台代码。

## 快速开始

在 Ubuntu 24.04 x86-64（或 WSL2）区分大小写且路径不含空格的环境中按 [BSP 依赖说明](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md#%E5%BF%AB%E9%80%9F%E5%BC%80%E5%A7%8B) 安装工具链，并将 `<board>` 替换为下方已验证板型标识：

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

## 核心组成

- 支持位置无关加载的 U-Boot 2026.10，配套文本化 DDR 寄存器表与 USB/eMMC 引导交接。
- TF-A BL31 安全监控固件与开源 8051 NEC 红外待机唤醒固件。
- Linux 6.18.y 集成：支持 100 MHz HS400 eMMC 及 50 MHz 自动回退、硬件 TRNG、HDMI 与模拟音频并发、Mali-450 Lima、HiVXE-2.0 媒体编解码、HDMI CEC 与原厂遥控映射。
- `sources.lock` 可复现构建、只读内存硬件诊断、带确认守卫的 USB 恢复更新与纯净 Debian 13（`trixie`）根盘装配。

## 板级与芯片架构

每个 `BOARD` 独立声明接线、芯片资源、存储布局与根文件系统覆盖层，并拥有各自的构建锁、局部补丁、待机参数与产物目录。平台同时支持传统五分区与精确到扇区的 eMMC 布局、独立 uImage 与 16 KiB 页 Android v1 容器以及可选日常启动内存盘；各芯片 IP 的驱动覆盖、实测边界与默认禁用的扩展模块说明见 [GK6323V100C 驱动指南](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) 与各芯片说明中。

## 已验证设备

| BOARD | 设备 | SoC | 文档 |
| --- | --- | --- | --- |
| `cm311-5-mv033v02` | [China Mobile CM311-5 ZG (MV033V02)](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/README.md) | [GK6323V100C](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) | [原厂安卓首次迁移指南](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/docs/migration.md) |
| `e900v20d-mbg01` | [Skyworth E900V20D (5800-2AMBG01)](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/README.md) | [GK6323V100C](https://github.com/linux-histb/bsp/blob/main/boards/goke/gk6323v100c/README.md) | [原厂安卓首次迁移指南](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/docs/migration.md) |

仅列出经过物理实机验证的硬件版本。

## 源码仓库

| 仓库 | 职责 |
| --- | --- |
| [bsp](https://github.com/linux-histb/bsp) | 声明式板级配置、锁定构建、内存救援、Debian 根盘配方、Issue 与 Discussions 入口 |
| [u-boot](https://github.com/linux-histb/u-boot/tree/histb) | AArch32 引导器、DDR 寄存器表编译工具与 USB/eMMC 启动支持 |
| [trusted-firmware-a](https://github.com/linux-histb/trusted-firmware-a/tree/histb) | TF-A BL31、PSCI 关机与开源 8051 红外待机固件 |
| [linux](https://github.com/linux-histb/linux/tree/histb-6.18.y) | Linux 6.18.y 内核集成、设备树与外设驱动 |
| [.github](https://github.com/linux-histb/.github) | 组织主页与全组织社区规范模板 |

## 文档、社区与参与贡献

- [BSP 中文总览](https://github.com/linux-histb/bsp/blob/main/README.zh-CN.md) · [BSP English Guide](https://github.com/linux-histb/bsp#readme) · [CM311-5 ZG 首次迁移指南](https://github.com/linux-histb/bsp/blob/main/boards/cmcc/cm311-5-mv033v02/docs/migration.md) · [E900V20D MBG01 首次迁移指南](https://github.com/linux-histb/bsp/blob/main/boards/skyworth/e900v20d-mbg01/docs/migration.md)
- [Board profiles](https://github.com/linux-histb/bsp/blob/main/boards/README.md) · [RAM rescue](https://github.com/linux-histb/bsp/blob/main/rescue/README.md) · [Debian root filesystem](https://github.com/linux-histb/bsp/blob/main/rootfs/README.md)
- [社区讨论 (Discussions)](https://github.com/linux-histb/bsp/discussions) · [Contributing guide](https://github.com/linux-histb/bsp/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/linux-histb/.github/blob/main/SECURITY.md)

## 致谢

Linux HiSTB 的内核与安全固件工作承接了 `hiper25` 及 [HiSilicon-Development](https://github.com/HiSilicon-Development) 社区在 GK6323/Hi3798 Linux 6.18.y 驱动、设备树、TF-A `gk6323v100c` BL31 平台以及 AArch32 启动跳板方面的先导成果，并依托上游 [U-Boot](https://docs.u-boot.org/)、[Trusted Firmware-A](https://www.trustedfirmware.org/)、[Linux](https://www.kernel.org/)、[Mesa](https://www.mesa3d.org/)（Lima）与 [Debian](https://www.debian.org/) 社区。

Linux HiSTB 是独立开源项目，与海思、国科微、中国移动及任何终端硬件厂商不存在隶属、授权、背书或官方代表关系。
