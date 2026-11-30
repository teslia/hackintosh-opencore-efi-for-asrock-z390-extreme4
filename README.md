# hackintosh-opencore-efi-for-asrock-z390-extreme4

**English** | [简体中文](README_CN.md)

OpenCore EFI configuration for the **ASRock Z390 Extreme4** motherboard.

| Item | Details |
| :--- | :--- |
| **Motherboard** | ASRock Z390 Extreme4 |
| **BIOS Version** | `4.30` |
| **OpenCore Version** | `1.0.8` |
| **SMBIOS** | `iMac19,1` |
| **Clover Version** | [hackintosh-clover-efi-for-asrock-z390-extreme4](https://github.com/teslia/hackintosh-clover-efi-for-asrock-z390-extreme4) |

---

## Tested macOS Versions

| Branch | macOS Release | Tested Versions |
| :--- | :--- | :--- |
| **`master`** | **macOS Sonoma** | `14.8.9` |
| `Ventura` | macOS Ventura | `13.0` – `13.7.8` |
| `Monterey` | macOS Monterey | `12.0.*` – `12.6` |
| `BigSur` | macOS Big Sur | `11.0` – `11.6.x` |
| `Catalina` | macOS Catalina | `10.15.4` – `10.15.7` |

---

## Important Notes

> [!IMPORTANT]
> **Generate Your Own SMBIOS Serials**  
> The `SystemSerialNumber`, `MLB`, `SystemUUID`, and `ROM` values in this repository are randomized placeholders. Before signing into Apple services (iCloud, iMessage, FaceTime), generate a fresh set of `iMac19,1` serials using **OpenCore Configurator** (see `Tools/` and the screenshots in `Change SN/`) or **GenSMBIOS**.

> [!NOTE]
> **Broadcom Wi-Fi on macOS Sonoma (OCLP)**  
> This EFI comes pre-configured with the kexts and rules required to restore Broadcom Wi-Fi cards (such as BCM94360 / Fenvi T919) on macOS Sonoma (`IOSkywalkFamily`, `IO80211FamilyLegacy`, `AMFIPass`, `Kernel -> Block` excluding native `IOSkywalkFamily`, `SecureBootModel = Disabled`, and `csr-active-config = 03080000`).  
> After booting into Sonoma:
> 1. Disable **FileVault** in **System Settings → Privacy & Security → FileVault** and wait for decryption to finish.
> 2. Open **OpenCore Legacy Patcher (OCLP)** and run **only `Post-Install Root Patch` → `Start Root Patching`**, then reboot to restore Wi-Fi and AirDrop.
> 3. **Do NOT click `Build and Install OpenCore` in OCLP**, as it will overwrite this Hackintosh EFI.
>
> *If you do not use Broadcom Wi-Fi (Ethernet only), you can set `Misc -> Security -> SecureBootModel` back to `Default` and optionally remove the Sonoma Wi-Fi kexts and `Kernel -> Block` entry.*

> [!TIP]
> **Optional Adjustments**
> - **Disable an unsupported discrete GPU (e.g., NVIDIA)**: Append `-wegnoegpu` to `NVRAM -> Add -> 7C436110-AB2A-4BBB-A880-FE41995C9F82 -> boot-args`.
> - **USB Port Mapping**: Includes a 15-port `USBMap.kext` tailored for ASRock Z390 Extreme4 (`iMac19,1`) with `XhciPortLimit = false` (enabling `HS01–04/06/07/10(Internal)/12` + `SS01–04/06/07/10`). If any of your specific chassis ports are unmapped, re-map with **USBToolBox** or **USBMap**.
> - **Boot Picker Scaling**: `UEFI -> Output -> UIScale` defaults to `2` (HiDPI for 4K displays). For 1080p/1440p monitors, change it to `0` (Auto) or `1`.
> - **Auxiliary Boot Tools**: `UEFI Shell` and `CleanNvram` are hidden by default. Press **Spacebar** in the OpenCore boot picker to reveal them.

---

## Tested Features

- [x] Native CPU Power Management / XCPM (`SSDT-PLUG`; `iMac19,1` natively matches `i9-9900K`, no `CPUFriend` required)
- [x] Intel UHD Graphics 630 Hardware Acceleration (QE/CI & Metal)
- [x] DisplayPort 4K Video & Audio Output
- [x] HDMI Video & Audio Output
- [x] Onboard Realtek ALC1220 Audio (`layout-id = 7`)
- [x] Onboard Intel I219V7 Gigabit Ethernet (`IntelMausi`)
- [x] USB 2.0 / USB 3.0 (15-port custom `USBMap.kext`, `XhciPortLimit = false`)
- [x] Sleep & Wake (`SSDT-GPRW` + `GPRW to XPRW`)
- [x] Native NVRAM (`SSDT-PMC` + `WriteFlash = true`)
- [x] Sidecar
- [x] OpenCanopy GUI Boot Picker (`Acidanthera\GoldenGate`)
- [x] Windows Dual-Boot Support with SMBIOS Isolation (`CustomSMBIOSGuid`, `UpdateSMBIOSMode = Custom`, `LauncherOption = Full`)
- [x] Broadcom Wi-Fi & Bluetooth (via OCLP Root Patch on Sonoma)

---

## Included Components

### ACPI SSDTs
- `SSDT-AWAC.aml` — Disables AWAC clock and enables compatible RTC
- `SSDT-EC-USBX.aml` — Creates dummy EC device and injects USB power properties
- `SSDT-GPRW.aml` — Prevents instant wake from sleep (paired with `GPRW to XPRW`)
- `SSDT-PLUG.aml` — Injects `plugin-type = 1` for native XCPM CPU power management
- `SSDT-PMC.aml` — Enables native NVRAM on Intel 300-series chipsets
- `SSDT-SBUS-MCHC.aml` — Fixes SMBus and MCHC devices

### UEFI Drivers
- `OpenRuntime.efi` (`1.0.8`)
- `HfsPlus.efi`
- `OpenCanopy.efi` (`1.0.8`)

### Kexts

| Kext | Version | Purpose |
| :--- | :--- | :--- |
| `Lilu.kext` | `1.7.2` | Core kext patching framework |
| `VirtualSMC.kext` | `1.3.8` | SMC emulation (with `SMCProcessor` & `SMCSuperIO`) |
| `WhateverGreen.kext` | `1.7.1` | Intel UHD 630 graphics & framebuffer patching |
| `AppleALC.kext` | `1.9.8` | Realtek ALC1220 audio (`layout-id = 7`) |
| `IntelMausi.kext` | `1.0.8` | Intel I219V7 Gigabit Ethernet |
| `USBMap.kext` | `1.0` | Custom 15-port USB map for ASRock Z390 Extreme4 (`iMac19,1`) |
| `AMFIPass.kext` | `1.4.1` | AMFI compatibility for OCLP root patches (`MinKernel = 23.0.0`) |
| `IOSkywalkFamily.kext` | `1.2.0` | Legacy Skywalk networking stack for Sonoma+ (`MinKernel = 23.0.0`) |
| `IO80211FamilyLegacy.kext` | `1.0.0` | Legacy Broadcom Wi-Fi stack including `AirPortBrcmNIC` (`MinKernel = 23.0.0`) |

---

## Tested Hardware Configurations

### Configuration 1
- **CPU**: Intel Core i9-9900K
- **RAM**: DDR4-2666 8GB × 4 (32GB)
- **SSD**: Lexar 480GB NVMe SSD
- **Display**: ViewSonic VP2780 4K (DisplayPort)

### Configuration 2
- **CPU**: Intel Core i7-9700K
- **RAM**: DDR4-2666 16GB × 2 (32GB)
- **SSD**: Samsung 970 EVO 500GB NVMe SSD
- **Display**: ViewSonic VX2780-4k-hd-3 4K (DisplayPort) + AOC 2778x 2K 60Hz (HDMI)
- **Wi-Fi / BT**: BCM4360 PCIe Wi-Fi

---

## BIOS Settings

1. **Exit**
   - `Load UEFI Defaults`
2. **Advanced**
   - `CPU Configuration` → `Intel Virtualization Technology`: **Enabled**
   - `Chipset Configuration` → `VT-d`: **Disabled**
   - `Chipset Configuration` → `Onboard HD Audio`: **Enabled**
   - `Super IO Configuration`: **Disabled**
   - `USB Configuration` → `XHCI Hand-off`: **Enabled**
3. **Boot**
   - `CSM (Compatibility Support Module)`: **Disabled**
4. **Security**
   - `Secure Boot`: **Disabled** (default)
