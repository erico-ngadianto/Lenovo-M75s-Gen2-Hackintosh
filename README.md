<div align="center">

# Lenovo ThinkCentre M75s Gen 2

**macOS Sequoia 15.8.5 Hackintosh Guide · Ryzen 7 PRO 4750G · Radeon Vega 8 (Renoir) · 64 GB DDR4**

[![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.5-000000?style=flat-square&logo=apple&logoColor=white)](#installation-summary)
[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.9-0071C5?style=flat-square)](https://github.com/acidanthera/OpenCorePkg/releases)
[![CPU](https://img.shields.io/badge/CPU-Ryzen%207%20PRO%204750G-ED1C24?style=flat-square&logo=amd&logoColor=white)](https://www.amd.com/en/support/downloads/drivers.html/processors/ryzen-pro/ryzen-pro-4000-series/amd-ryzen-7-pro-4750g.html)
[![iGPU](https://img.shields.io/badge/iGPU-Vega%208%20%28NootedRed%29-B91C1C?style=flat-square)](https://github.com/steve12311/NootedRed/releases)
[![RyzenHV](https://img.shields.io/badge/Virtualization-RyzenHV%200.7.8-6E40C9?style=flat-square)](https://github.com/OverlordDev/ryzen-hypervisor.framework/releases/tag/v0.7.8)
[![Docker](https://img.shields.io/badge/Docker-Desktop%204.97.0-2496ED?style=flat-square&logo=docker&logoColor=white)](#installation-summary)

[Installation Summary](#installation-summary) · [Benchmarks](#cinebench-2026) · [Screenshots](#screenshots) · [Setup Guide](#1-prepare-the-installer) · [Kexts](#3-add-the-kexts) · [RyzenHV](#6-enable-ryzenhv-optional)

</div>

---

I wanted to see how much I could do on this small Lenovo using just the graphics built into the 4750G. I started with OpenCore on a 16 GB USB stick, moved the EFI to the internal SSD, then added RyzenHV so I could run Linux and Docker Desktop without leaving macOS.

## Installation Summary

*Last verified: 26 December 2026*

| Component | Status | Final configuration and results |
| --- | :---: | --- |
| **Boot** | ✅ Working | macOS 15.8.5 (`24H350`) boots directly from a Samsung 840 PRO 128 GB SATA SSD via OpenCore 1.0.9. |
| **CPU & Memory** | ✅ Working | 8 cores / 16 threads, correct 3.6 GHz timestamp counter, 64 GB DDR4 (4 × 16 GB at 2667 MT/s). |
| **Graphics** | ✅ Working | Radeon Vega 8 (`1002:1636`), Metal 3, Gigabyte G27Q20 at 2560 × 1440 and 120 Hz over HDMI. |
| **Audio** | ⚠️ Partial | HDMI and Realtek ALC623 work at startup. Audio after sleep and DisplayPort wake remain inconsistent. |
| **Ethernet & USB** | ✅ Working | Realtek Gigabit Ethernet works. My custom map covers 15 logical USB connections across three controllers. |
| **Virtualization** | ✅ Working | RyzenHV 0.7.8 activates automatically at boot. QEMU ran Alpine Linux 3.25.1 with up to 4 vCPUs. |
| **Containers** | ✅ Working | Docker Desktop 4.97.0 (Intel), Engine 29.9.2 and Compose 5.6.1. I ran `hello-world` and served nginx on port `8088`. |

### Cinebench 2026

*Latest saved CPU result — recorded on 25 December 2026 with macOS 15.8.5, before adding RyzenHV.*

| Single thread | Multiple threads | MP ratio |
| ---: | ---: | ---: |
| **286 pts** | **2,680 pts** | **9.38×** |

## Screenshots

<table align="center">
  <tr>
    <td align="center">
      <img src="assets/about-this-mac.png" alt="About This Mac — iMac Pro, 3.6 GHz AMD Ryzen 7 PRO 4750G, AMD Radeon RX Renoir Graphics 2 GB, 64 GB DDR4, macOS Sequoia 15.8.5" height="420" />
      <br />
      <sub><strong>About This Mac</strong></sub>
    </td>
    <td align="center">
      <img src="assets/system-settings-about.png" alt="System Settings General About — macOS Sequoia 15.8.5, G27Q20 27-inch 2560x1440 display, Sequoia SSD" height="420" />
      <br />
      <sub><strong>System Settings → General → About</strong></sub>
    </td>
  </tr>
</table>

---

## 1. Prepare the installer

1. Back up the SSD and its EFI partition. Keep a bootable recovery USB separate from the installer.
2. Reserve **2 GB UMA** for integrated graphics in BIOS. Enable **AMD SVM** for virtualization.
3. Create a [Sequoia installer USB](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/). Generate an EFI for your hardware with [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify). Select `iMacPro1,1` and generate your own SMBIOS identifiers.
4. Place the `EFI` folder on the USB’s EFI partition. Edit `EFI/OC/config.plist` for the steps below.

> [!IMPORTANT]
> Always generate your own SMBIOS values and keep serial numbers, MLB, ROM, and system UUID private.

<details>
<summary>ACPI, UEFI and security settings on my M75s</summary>

- **ACPI** — `SSDT-EC.aml`, `SSDT-PLUG-ALT.aml`, `SSDT-USB-Reset.aml`, `SSDT-USBX.aml`
- **UEFI drivers** — `HfsPlus.efi`, `OpenCanopy.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi`
- **Kernel quirks** — `DisableIoMapper = false`, `XhciPortLimit = false`
- **Security** — My setup uses reduced SIP and `SecureBootModel = Disabled`. I haven’t established which reductions are necessary. Keep serial numbers, MLB, ROM and system UUID private.

</details>

## 2. Configure AMD CPU timing

[OpenCore 1.0.9](https://github.com/acidanthera/OpenCorePkg/releases) can derive the CPU frequency from AMD P-state data. This fallback gave the 4750G the correct **3.6 GHz** timing reference on my M75s.

1. Set `Kernel → Quirks → ProvideCurrentCpuInfo` to `true`.
2. Apply [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla). Set the core-count byte to `08` in all four core-count patches for the 4750G’s eight physical cores.
3. For Sequoia (Darwin 24), enable the Shaneee / Zormeister PAT patch and disable the alternative PAT patch for that kernel.

## 3. Add the kexts

Copy entries 1–13 into `EFI/OC/Kexts` and enable them in `Kernel → Add` in the order below. I added RyzenHV in step 6. These versions reflect my installed bundles, including development builds.

| Order | Kext | My version | Purpose |
| ---: | --- | --- | --- |
| 1 | [Lilu.kext](https://github.com/acidanthera/Lilu) | `1.7.3` | Plugin framework |
| 2 | [NootedRed.kext](https://github.com/steve12311/NootedRed/releases) | `1.0.0 pre-release.4` | Vega 8 graphics acceleration |
| 3 | [AppleALC.kext](https://github.com/acidanthera/AppleALC) | `1.9.9` | Realtek onboard audio |
| 4 | `AppleMCEReporterDisabler.kext` | `1.2` | Disables the incompatible MCE reporter |
| 5 | `CtlnaAHCIPort.kext` | `341.0.2` | SATA controller support |
| 6 | [NVMeFix.kext](https://github.com/acidanthera/NVMeFix) | `1.1.4` | NVMe power management |
| 7 | [RealtekRTL8111.kext](https://github.com/Mieze/RTL8111_driver_for_OS_X) | `2.4.2` | Gigabit Ethernet |
| 8 | [RestrictEvents.kext](https://github.com/acidanthera/RestrictEvents) | `1.1.7` | macOS compatibility patches |
| 9 | [USBToolBox.kext](https://github.com/USBToolBox/kext) | `1.2.0` | USB port mapping support |
| 10 | `UTBMap.kext` | `1.1` | Custom USB port map |
| 11 | [VirtualSMC.kext](https://github.com/acidanthera/VirtualSMC) | `1.3.9` | Apple SMC emulation |
| 12 | [AMDRyzenCPUPowerManagement.kext](https://github.com/trulyspinach/SMCAMDProcessor/releases) | `0.7.2` | Ryzen power management |
| 13 | [SMCAMDProcessor.kext](https://github.com/trulyspinach/SMCAMDProcessor/releases) | `1.0.1` | CPU sensor readings |
| 14 | [RyzenHV.kext](https://github.com/OverlordDev/ryzen-hypervisor.framework/releases/tag/v0.7.8) | `0.7.8` | AMD hardware virtualization |

> [!NOTE]
> Generate `UTBMap.kext` for your own ports with [USBToolBox](https://github.com/USBToolBox/tool). Entries 12 and 13 come from the same `0.7.2f1` package.

## 4. Configure graphics and audio

1. Use the **RELEASE** build of [steve12311’s NootedRed](https://github.com/steve12311/NootedRed/releases), tag `v1.0.0-pre-release.4` (commit `de7413c`). Load it after Lilu and leave WhateverGreen out.
2. Append `-NRedDisplayFix -NRedVideoFix` to `boot-args` under `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82`.
3. For the Realtek ALC623, set `layout-id` to integer `13` under `DeviceProperties → Add → PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)`.

> [!TIP]
> The internal EFI uses pre-release 4. Steve’s separate [HDMI wake build](https://github.com/steve12311/NootedRed/issues/26#issuecomment-8085833993) kept HDMI audio working across three wake cycles on my USB setup.

## 5. Install Sequoia on the SSD

1. Use [ocvalidate](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/ocvalidate) from the matching OpenCore release before deploying the EFI.
2. Press **F12** at startup, select the UEFI USB and install Sequoia on the intended SSD. Continue through the USB during installation.
3. Copy the USB’s `EFI/BOOT` and `EFI/OC` folders to the SSD’s EFI partition, preserving any other operating system’s boot files. Eject the USB and restart from the SSD.

## 6. Enable RyzenHV (optional)

> [!WARNING]
> RyzenHV is experimental. Keep a bootable EFI without it and shut down guests before putting the host to sleep.

1. Extract the [RyzenHV 0.7.8 macOS x86_64 package](https://github.com/OverlordDev/ryzen-hypervisor.framework/releases/tag/v0.7.8). Copy `RyzenHV.kext` to the internal `EFI/OC/Kexts` folder.
2. Enable it last in `Kernel → Add`. Set `BundlePath` to `RyzenHV.kext`, `ExecutablePath` to `Contents/MacOS/RyzenHV` and `PlistPath` to `Contents/Info.plist`.
3. Append `rhv_enable_svm=1 rhv_hv=1` to the graphics boot arguments. My full `boot-args` entry is:

   ```text
   debug=0x100 keepsyms=1 -NRedDisplayFix -NRedVideoFix rhv_enable_svm=1 rhv_hv=1
   ```

4. Restart from the SSD. From the extracted RyzenHV directory, run the following command once to install the privileged startup service that enables `kern.hv_support` at boot:

   ```sh
   ./rhv autostart install
   ```
