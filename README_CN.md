# hackintosh-opencore-efi-for-asrock-z390-extreme4

[English](README.md) | **简体中文**

华擎 **Z390 极限玩家4（ASRock Z390 Extreme4）** 黑苹果 OpenCore EFI 配置文件。

| 项目 | 详情 |
| :--- | :--- |
| **主板** | ASRock Z390 Extreme4（华擎 Z390 极限玩家4） |
| **BIOS 版本** | `4.30` |
| **OpenCore 版本** | `1.0.8` |
| **SMBIOS 机型** | `iMac19,1` |
| **Clover 版本** | [hackintosh-clover-efi-for-asrock-z390-extreme4](https://github.com/teslia/hackintosh-clover-efi-for-asrock-z390-extreme4) |

---

## 已测试 macOS 版本

| 分支 | macOS 版本 | 已测试版本 |
| :--- | :--- | :--- |
| **`master`** | **macOS Sonoma** | `14.8.9` |
| `Ventura` | macOS Ventura | `13.0` – `13.7.8` |
| `Monterey` | macOS Monterey | `12.0.*` – `12.6` |
| `BigSur` | macOS Big Sur | `11.0` – `11.6.x` |
| `Catalina` | macOS Catalina | `10.15.4` – `10.15.7` |

---

## 重要说明

> [!IMPORTANT]
> **必须重新生成三码**  
> 本仓库中的 `SystemSerialNumber`、`MLB`、`SystemUUID` 与 `ROM` 均为随机占位值。登录 Apple 服务（iCloud、iMessage、FaceTime）前，请务必使用 **OpenCore Configurator**（见 `Tools/` 目录及 `Change SN/` 截图）或 **GenSMBIOS** 为 `iMac19,1` 生成全新的专属三码。

> [!NOTE]
> **macOS Sonoma 博通 Wi-Fi 说明（OCLP）**  
> 本 EFI 已预置 macOS Sonoma 恢复博通无线网卡（如 BCM94360 / Fenvi T919）所需的驱动与配置（`IOSkywalkFamily`、`IO80211FamilyLegacy`、`AMFIPass`、`Kernel -> Block` 屏蔽原生 `IOSkywalkFamily`、`SecureBootModel = Disabled`、`csr-active-config = 03080000`）。  
> 进入 Sonoma 后，按以下步骤完成补丁即可恢复 Wi-Fi：
> 1. 在「系统设置 → 隐私与安全性 → 文件保险箱」中**关闭 FileVault**并等待解密完成。
> 2. 运行 **OpenCore Legacy Patcher (OCLP)**，**仅点击 `Post-Install Root Patch` → `Start Root Patching`**，等待完成后重启即可恢复 Wi-Fi 与隔空投送（AirDrop）。
> 3. **切勿点击 OCLP 中的 `Build and Install OpenCore`**，否则会覆盖本黑苹果 EFI。
>
> *如果你不使用博通 Wi-Fi（仅使用板载有线网卡），可将 `Misc -> Security -> SecureBootModel` 改回 `Default`，并按需移除上述 Wi-Fi 补丁驱动与 `Kernel -> Block` 项。*

> [!TIP]
> **按需微调说明**
> - **屏蔽不支持的独立显卡（如 NVIDIA）**：在 `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args` 中追加 `-wegnoegpu`。
> - **USB 端口定制**：已内置适配华擎 Z390 Extreme4（`iMac19,1`）的 15 端口 `USBMap.kext` 并关闭 `XhciPortLimit = false`（启用 `HS01–04/06/07/10(内置)/12` + `SS01–04/06/07/10`）。如个别机箱接口未覆盖，可使用 **USBToolBox** 或 **USBMap** 按需调整。
> - **图形引导界面缩放**：默认 `UEFI -> Output -> UIScale = 2`（适合 4K HiDPI 显示器）；1080p / 2K 显示器可改为 `0`（自动）或 `1`。
> - **隐藏辅助工具**：`UEFI Shell` 与 `CleanNvram` 默认隐藏，在 OpenCore 引导菜单按 **空格键（Spacebar）** 即可显示。

---

## 已测试功能

- [x] CPU 原生 XCPM 变频（`SSDT-PLUG`，`iMac19,1` 与 `i9-9900K` 原生匹配，无需 `CPUFriend`）
- [x] Intel UHD Graphics 630 显卡硬件加速（QE/CI 与 Metal）
- [x] DisplayPort 4K 视频与音频输出
- [x] HDMI 视频与音频输出
- [x] 板载 Realtek ALC1220 声卡输出（`layout-id = 7`）
- [x] 板载 Intel I219V7 千兆有线网卡（`IntelMausi`）
- [x] USB 2.0 / USB 3.0（内置 15 端口定制 `USBMap.kext`，已关闭 `XhciPortLimit`）
- [x] 睡眠与唤醒（`SSDT-GPRW` + `GPRW to XPRW`）
- [x] 原生 NVRAM（`SSDT-PMC` + `WriteFlash = true`）
- [x] 随航（Sidecar）
- [x] OpenCanopy 图形引导界面（`Acidanthera\GoldenGate` 主题）
- [x] Windows 双系统引导与 SMBIOS 隔离（`CustomSMBIOSGuid`、`UpdateSMBIOSMode = Custom`、`LauncherOption = Full`）
- [x] Broadcom 博通 Wi-Fi 与蓝牙（Sonoma 下需配合 OCLP Root Patch）

---

## 内置组件

### ACPI SSDT 补丁
- `SSDT-AWAC.aml` — 禁用 AWAC 时钟，启用兼容 RTC
- `SSDT-EC-USBX.aml` — 注入伪造 EC 设备与 USB 供电参数
- `SSDT-GPRW.aml` — 配合 `GPRW to XPRW` 修复睡眠秒醒
- `SSDT-PLUG.aml` — 注入 `plugin-type = 1`，开启原生 XCPM 变频
- `SSDT-PMC.aml` — 为 Intel 300 系主板开启原生 NVRAM
- `SSDT-SBUS-MCHC.aml` — 修复 SMBus 与 MCHC 设备

### UEFI 驱动
- `OpenRuntime.efi`（`1.0.8`）
- `HfsPlus.efi`
- `OpenCanopy.efi`（`1.0.8`）

### Kext 驱动

| Kext | 版本 | 作用 |
| :--- | :--- | :--- |
| `Lilu.kext` | `1.7.2` | 核心内核补丁框架 |
| `VirtualSMC.kext` | `1.3.8` | SMC 模拟（含 `SMCProcessor`、`SMCSuperIO`） |
| `WhateverGreen.kext` | `1.7.1` | Intel UHD 630 显卡驱动与帧缓冲补丁 |
| `AppleALC.kext` | `1.9.8` | Realtek ALC1220 板载声卡驱动（`layout-id = 7`） |
| `IntelMausi.kext` | `1.0.8` | Intel I219V7 千兆有线网卡驱动 |
| `USBMap.kext` | `1.0` | 华擎 Z390 Extreme4 15 端口 USB 定制表（`iMac19,1`） |
| `AMFIPass.kext` | `1.4.1` | macOS 14+ OCLP Root Patch AMFI 兼容（`MinKernel = 23.0.0`） |
| `IOSkywalkFamily.kext` | `1.2.0` | macOS 14+ 博通无线网络框架回退（`MinKernel = 23.0.0`） |
| `IO80211FamilyLegacy.kext` | `1.0.0` | macOS 14+ 博通无线驱动栈，含 `AirPortBrcmNIC`（`MinKernel = 23.0.0`） |

---

## 已测试硬件配置

### 配置 1
- **CPU**：Intel Core i9-9900K
- **内存**：DDR4-2666 8GB × 4（32GB）
- **硬盘**：Lexar 480GB NVMe SSD
- **显示器**：ViewSonic VP2780 4K（DisplayPort）

### 配置 2
- **CPU**：Intel Core i7-9700K
- **内存**：DDR4-2666 16GB × 2（32GB）
- **硬盘**：Samsung 970 EVO 500GB NVMe SSD
- **显示器**：ViewSonic VX2780-4k-hd-3 4K（DisplayPort）+ AOC 2778x 2K 60Hz（HDMI）
- **无线 / 蓝牙**：BCM4360 PCIe Wi-Fi

---

## BIOS 设置

1. **Exit**
   - `Load UEFI Defaults`
2. **Advanced**
   - `CPU Configuration` → `Intel Virtualization Technology`：**Enabled**
   - `Chipset Configuration` → `VT-d`：**Disabled**
   - `Chipset Configuration` → `Onboard HD Audio`：**Enabled**
   - `Super IO Configuration`：**Disabled**
   - `USB Configuration` → `XHCI Hand-off`：**Enabled**
3. **Boot**
   - `CSM (Compatibility Support Module)`：**Disabled**
4. **Security**
   - `Secure Boot`：**Disabled**（默认）
