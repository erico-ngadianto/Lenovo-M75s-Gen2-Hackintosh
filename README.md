# Lenovo ThinkCentre M75s Gen 2 • macOS Sequoia

**Ryzen 7 PRO 4750G · Radeon Vega 7 · 64 GB RAM · OpenCore**  
Build log updated 26 December 2026

I wanted to run macOS on this small Lenovo using its integrated graphics. Once the desktop was usable, I tested whether the same machine could boot Linux in QEMU and run Docker Desktop. It did both. The remaining problem I notice most often is audio after waking from sleep.

This is a record of one M75s Gen 2. I keep the boot files and machine identifiers private. The steps below explain how I built and tested the setup, with links to the projects I used.

[Hardware](#hardware) · [Setup](#how-i-set-it-up) · [Kexts](#kext-inventory) · [Sleep tests](#display-and-audio-after-sleep) · [Virtualization](#ryzenhv-and-docker) · [Recovery](#recovery)

## What works

| Component | Result on this machine |
| --- | --- |
| Startup | Sequoia 15.8.5 (24H350) boots from the internal SSD with the USB removed. |
| CPU and clock | macOS reports 8 physical cores and 16 logical CPUs. Both CPU and TSC frequency readings returned 3.6 GHz. |
| Integrated graphics | Metal 3 and HDMI at 2560 × 1440, 120 Hz. Chrome video playback improved with Steve’s NootedRed fork. |
| Ethernet | Realtek wired networking works in normal use. One experimental graphics configuration had repeatable TCP failures after wake. |
| HDMI audio | Works at startup. A separate HDMI wake build passed three wake tests. See the [test results](#display-and-audio-after-sleep) before comparing builds. |
| DisplayPort | Intermittent blackouts and wake failures. I use HDMI for daily work. |
| Analog audio | Works at startup. After sleep, the front jack can distort and the internal speaker can go silent. |
| USB | Custom port map installed. Full port-by-port coverage remains unverified. |
| Virtualization | RyzenHV passed its self-test on 16 logical CPUs. I booted Alpine with 1 and 4 vCPUs and ran containers on Docker Desktop. |

## Hardware

| Part | My configuration |
| --- | --- |
| Computer | Lenovo ThinkCentre M75s Gen 2, small form factor |
| CPU | AMD Ryzen 7 PRO 4750G, Renoir |
| Graphics | Integrated Radeon Vega 7, PCI ID `1002:1636`, 2 GB reserved UMA, no discrete GPU |
| Memory | 64 GB DDR4, 4 × 16 GB at 2667 MT/s |
| macOS drive | Samsung 840 PRO 128 GB SATA SSD |
| Audio and network | Realtek ALC623, AppleALC layout 13 · Realtek RTL8111-family Ethernet |
| Display | Gigabyte G27Q20 connected directly over HDMI |

## How I set it up

### 1. Build the USB first

I used [OpCore-Simplify](https://github.com/lzhoang2801/OpCore-Simplify) as my starting point. For a rebuild, start with the hardware report for your own machine, then compare the generated EFI with [Dortania’s AMD guide](https://dortania.github.io/OpenCore-Install-Guide/AMD/zen.html). Lenovo shipped several configurations under the M75s name.

1. Back up the target drive and keep a separate, tested boot USB. Record your firmware settings before changing them. My setup uses 2 GB of reserved graphics memory, and AMD SVM was available for the later virtualization tests.
2. Prepare a [macOS installer USB](https://dortania.github.io/OpenCore-Install-Guide/installer-guide/) and place the OpenCore `EFI` folder at the root of its EFI volume. Check that both `EFI/BOOT/BOOTx64.efi` and `EFI/OC/OpenCore.efi` are present.
3. Review the CPU patches, ACPI, drivers and kext order below. Generate your **own** SMBIOS identifiers. Validate the plist with the [ocvalidate utility](https://github.com/acidanthera/OpenCorePkg/tree/master/Utilities/ocvalidate) from the same OpenCore release as your loader.
4. Use F12 at startup to select the UEFI USB. In the installer, identify the intended macOS drive by model and capacity before making any disk changes. Continue booting through the USB during installation and select the installer or the new macOS volume as appropriate.
5. Test a cold start, a restart, network access, video playback, sound and each USB port. Keep virtualization out of the first boot test so a graphics or storage problem is easier to isolate.

### 2. Check the settings that mattered on my 4750G

| OpenCore setting | Value in my configuration |
| --- | --- |
| `PlatformInfo → Generic → SystemProductName` | `iMacPro1,1` |
| `Kernel → Quirks → ProvideCurrentCpuInfo` | `true` |
| `Kernel → Quirks → XhciPortLimit` | `false` |
| `Kernel → Quirks → DisableIoMapper` | `false` |
| AMD kernel patches | [AMD Vanilla](https://github.com/AMD-OSX/AMD_Vanilla), 8 physical cores, Shaneee / Zormeister PAT variant for Darwin 24 |
| Audio device property | `layout-id = 13` at `PciRoot(0x0)/Pci(0x8,0x1)/Pci(0x0,0x6)` |
| Enabled ACPI tables | `SSDT-EC.aml`, `SSDT-PLUG-ALT.aml`, `SSDT-USB-Reset.aml`, `SSDT-USBX.aml` |
| Enabled UEFI drivers | `HfsPlus.efi`, `OpenCanopy.efi`, `OpenRuntime.efi`, `ResetNvramEntry.efi` |

**The core count matters.** In my four AMD Vanilla core-count patches the count byte is `08` for eight physical cores. For Sequoia the applicable 13.3+ entry has `Replace = BA 08 00 00 00`. A six-core M75s needs its own value. Follow the instructions for the patch set you actually use.

**Security and version notes.** My build has a custom, reduced SIP configuration and OpenCore `SecureBootModel` set to `Disabled`. Those are observations about this machine. I have not established which reductions are necessary. The validator I ran was 1.0.9. I still need to confirm the exact OpenCore binary version on the internal drive.

### 3. Check timekeeping and USB before moving to the SSD

Early on, my system clock ran about 3.6 times too fast. I made these checks part of every baseline test.

```sh
sw_vers
sysctl hw.physicalcpu hw.logicalcpu
sysctl hw.cpufrequency machdep.tsc.frequency
system_profiler SPDisplaysDataType SPAudioDataType
```

I looked for `8` physical cores, `16` logical CPUs and `3600000000` for both frequency readings. I also checked elapsed time against another clock. These readings alone do not measure live boost frequency.

I used [USBToolBox](https://github.com/USBToolBox/tool) with a machine-specific `UTBMap.kext`. For a new map, check each physical port with both USB 2 and USB 3 devices where applicable. Save the map with the matching EFI backup.

Once I could boot reliably from USB, I backed up the internal EFI, transferred the tested OpenCore setup and verified an independent boot from the internal SSD. For later experiments I changed one component at a time on the USB.

## Kext inventory

These are the 14 enabled entries in my internal `Kernel → Add` list, in order. The version column records local bundle versions. Some bundles contain configuration data and may have no separate entry in `kmutil showloaded`.

| Kext | Version | Role |
| --- | --- | --- |
| [Lilu](https://github.com/acidanthera/Lilu) | 1.7.3 | Framework used by several plugins |
| [NootedRed](https://github.com/steve12311/NootedRed) | 1.0.0 | Renoir graphics, see build notes below |
| [AppleALC](https://github.com/acidanthera/AppleALC) | 1.9.9 | Onboard audio |
| AppleMCEReporterDisabler | 1.2 | MCE compatibility |
| CtlnaAHCIPort | 341.0.2 | SATA controller compatibility |
| [NVMeFix](https://github.com/acidanthera/NVMeFix) | 1.1.4 | NVMe compatibility and power management |
| [RealtekRTL8111](https://github.com/Mieze/RTL8111_driver_for_OS_X) | 2.4.2 | Ethernet |
| [RestrictEvents](https://github.com/acidanthera/RestrictEvents) | 1.1.7 | macOS compatibility patches |
| [USBToolBox](https://github.com/USBToolBox/kext) | 1.2.0 | USB mapping support |
| UTBMap | 1.1 | My USB port map |
| [VirtualSMC](https://github.com/acidanthera/VirtualSMC) | 1.3.9 | SMC emulation |
| [AMDRyzenCPUPowerManagement](https://github.com/trulyspinach/SMCAMDProcessor) | 0.7.2 | Ryzen power management |
| [SMCAMDProcessor](https://github.com/trulyspinach/SMCAMDProcessor) | 1.0.1 | CPU sensors, bundle build 1 |
| [RyzenHV](https://github.com/OverlordDev/ryzen-hypervisor.framework) | 0.7.8 | Optional hardware virtualization |

I added both AMD power and sensor kexts from the `0.7.2f1` package. Some of my other kexts carry development version numbers, so the latest tagged release may have a different number.

## Display and audio after sleep

I reported the problem in [NootedRed issue #26](https://github.com/steve12311/NootedRed/issues/26). Several builds display the same `1.0.0` version. The short IDs below are prefixes of the **driver build UUIDs** and identify which binary was tested.

| Build | Test | What I observed |
| --- | --- | --- |
| Pre-release 4, `E9778328`, internal baseline | HDMI 1440p 120 Hz with `-NRedDisplayFix -NRedVideoFix` | [One verified S3 cycle and a cable replug](https://github.com/steve12311/NootedRed/issues/26#issuecomment-8026744492) kept HDMI sound working. Other flag combinations had failures. |
| Pre-release 4, `E9778328` | DisplayPort near 60 Hz, VRR off | Adding `-NRedDPDelay` gave a cleaner wake in one test. I also saw link drops before sleep, so I cannot rule out the cable. |
| HDMI trace, `967AC1A1`, USB | HDMI wake diagnostics | [Audio dropped intermittently](https://github.com/steve12311/NootedRed/issues/26#issuecomment-8056203357). Both runs with `-NRedMMHubFix` had outgoing TCP resets after wake. The cause is still uncertain. |
| HDMI wake, `291C18BC`, USB | HDMI 1440p 120 Hz with only `-NRedDisplayFix` among the NootedRed flags | [Clean HDMI playback on all three wake checks](https://github.com/steve12311/NootedRed/issues/26#issuecomment-8085833993) across four recorded sleep intervals, longest 287 seconds. Networking worked on every check. |

[Steve’s experimental fix](https://github.com/steve12311/NootedRed/issues/26#issuecomment-8083488701) delays the first HDMI hot-plug detection after wake. The delay counter went from 0 to 3. Two wakes still logged an I²C transfer failure, yet the monitor remained available for audio. The onboard analog outputs continued to misbehave.

For a repeat test I record the output before sleep and after each wake, then play audio through the monitor. I use the sleep log to distinguish a full system sleep from the display turning off.

```sh
pmset -g stats
pmset -g log | grep -E 'Entering Sleep|Wake from|DarkWake' | tail -15
ioreg -lw0 | grep -E 'NRedHDMIWake|AppleGFXHDAEngine'
system_profiler SPAudioDataType
```

## RyzenHV and Docker

This part is optional. Start with a working macOS desktop. [RyzenHV](https://github.com/OverlordDev/ryzen-hypervisor.framework/releases) is experimental kernel software. I kept a backup from before the change. I would avoid running untrusted code on this host, and I shut down guests before sleep. I have not tested sleep with an active VM.

### From probe to native mode

1. **Probe on USB.** I added `RyzenHV.kext` 0.7.8 to `EFI/OC/Kexts` and enabled it at the end of `Kernel → Add`. The executable is `Contents/MacOS/RyzenHV` and the plist is `Contents/Info.plist`. With no RyzenHV flags, the probe saw one CPU early in boot. A rescan found all 16 logical CPUs capable of SVM.
2. **Test SVM.** I appended `rhv_enable_svm=1` to the existing boot arguments, rebooted from USB and ran a rescan. The self-test passed on 16 of 16 CPUs. At this stage `kern.hv_support` still reported 0.
3. **Test native mode.** I added `rhv_hv=1`, rebooted and checked the native front end. I used the bundled tool to enable the macOS support flag for the session, then tested actual guest workloads.
4. **Make the tested change permanent.** After making another complete EFI backup, I added only the RyzenHV bundle, its enabled entry and the two tested arguments to the internal setup. I left the existing graphics build in place.

I captured this boot argument line from my internal configuration.

```text
debug=0x100 keepsyms=1 -NRedDisplayFix -NRedVideoFix rhv_enable_svm=1 rhv_hv=1
```

I ran these checks from the extracted RyzenHV 0.7.8 directory during the native-mode test. The first command rescans the CPUs and the fourth changes the support flag for that boot.

```sh
sudo ./bin/rhv-info hv rescan
sudo ./bin/rhv-info
sudo ./bin/rhv-info selftest
sudo ./bin/rhv-info hv sysctl 1
sysctl kern.hv_support
```

After confirming an internal boot, I used `./rhv autostart install` once. This installs a privileged startup service. In this release it also checks for stale Docker HyperKit PID files at startup. After a fresh restart, before manually activating anything, I ran the following checks.

```sh
sysctl kern.hv_support
./rhv autostart status
```

The service reported `launchd: loaded`, its log had a fresh timestamp, and `kern.hv_support` was 1. I used the following workloads to assess virtualization during setup.

### What I ran

- **QEMU** booted Alpine Linux 3.25.1 x86_64 from a netboot image. I checked `nproc` inside the guest, first with 1 vCPU and then with 4. The temporary guest recreated its root filesystem on boot.
- **Docker Desktop** used the Intel 4.97.0 build with Docker Engine 29.9.2 and Compose 5.6.1. I used the RyzenHV package’s `./rhv docker-desktop get` and `./rhv docker-desktop` workflow with Docker closed during setup. I have not tested a newer Docker Desktop release.

To repeat the Docker check after the engine starts, these commands use the CLI bundled with Docker Desktop. The last command starts a temporary web server bound to this machine only.

```sh
export PATH="/Applications/Docker.app/Contents/Resources/bin:$PATH"
docker context show
docker version
docker compose version
docker run --rm hello-world
docker run --rm -p 127.0.0.1:8088:80 nginx:alpine
```

I checked for the `desktop-linux` context, a responding `linux/amd64` server, the hello-world message and the nginx welcome page at `http://localhost:8088`. Press Ctrl+C in Terminal to stop the temporary server.

## Recovery

- Before testing a new kext, keep a **boot-tested USB without the experimental change** and a complete backup of the last working EFI on another device. An archive on the macOS drive alone is inconvenient if the drive will not boot.
- If a change prevents startup, use F12 to boot the known-good USB and select the internal macOS volume. Identify the internal EFI by its parent disk and capacity before restoring the saved files. Disk numbers can change.
- To retire RyzenHV, shut down the guests and run `./rhv autostart remove` from the matching package. That removes the startup service. To remove the kernel extension as well, restore the known-good pre-RyzenHV EFI or remove its entry, bundle and both RyzenHV arguments together. Validate before rebooting.

## Credits and next tests

Thanks to [Acidanthera](https://github.com/acidanthera/OpenCorePkg), [AMD-OSX](https://github.com/AMD-OSX/AMD_Vanilla), [Dortania](https://dortania.github.io/OpenCore-Install-Guide/), [ChefKiss](https://github.com/ChefKissInc/NootedRed), [steve12311](https://github.com/steve12311/NootedRed), [OverlordDev](https://github.com/OverlordDev/ryzen-hypervisor.framework) and the maintainers linked above.

My next tests are a longer HDMI wake series, a separate check of the ALC623 after sleep and a full USB port audit. If you have the same model, please include your APU, macOS build, NootedRed build, cable type, refresh rate and sleep duration when comparing results. Please leave out serial numbers, network addresses and full EFI dumps.
