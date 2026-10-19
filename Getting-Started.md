# Getting Started

## Install
**Windows 10/11 x64 and Windows on Arm (ARM64):** install [AQEMU VM Manager from the Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=wiki) (paid, with a 7-day trial). The Store gives you the right build for x64 or ARM64 and updates it automatically. The ARM64 build runs natively on Snapdragon laptops, with no x86 emulation.

**Linux** (x86-64 and aarch64, including Raspberry Pi 5): build from source at https://github.com/chronic8000/aqemu (CMake/Meson, Qt5), or use a package or release from [GitHub Releases](https://github.com/chronic8000/aqemu/releases) where one exists for your platform. You need QEMU from your distro, or point AQEMU at a custom QEMU folder.

## Your first VM
1. Get an install ISO from the OS vendor (see each guide).
2. **New VM Wizard**. The guest list starts collapsed: open a family and pick the profile. [[Supported Operating Systems]] lists them all.
3. The profile fills in the architecture, machine, CPU, RAM, disk, display, network and firmware. Change anything you need.
4. AQEMU creates the VM in its own folder, with the disk next to the `.aqemu` file.
5. Attach the ISO, **Power On**, and install in the embedded display.

## Accelerators
| Host | Accelerator | Notes |
|---|---|---|
| Windows x64 | **WHPX** (Windows Hypervisor Platform) | Turn on the *Windows Hypervisor Platform* optional feature. Used for x86/x86-64 guests only. |
| Windows ARM64 | **ARM64 WHPX** (new in 1.6.0) | ARM64 guests only. Needs **Windows 11 24H2 build 26100.3915 or later** with the hypervisor enabled. Otherwise the guest uses TCG. |
| Linux | **KVM** | When `/dev/kvm` works and the guest arch matches the host (x86 on x86, ARM64 on ARM64 such as a Pi 5). |
| Any | **TCG** | Software emulation. Always available and used for every cross-architecture guest. It's slower. |

AQEMU never forces an accelerator onto a guest that can't use it. **Windows 95/98/ME are forced to TCG**, because WHPX hangs them at the splash screen. Choosing TCG explicitly means pure TCG.

Next: [[Supported Operating Systems]] · [[Troubleshooting]]
