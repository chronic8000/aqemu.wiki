> **Docs v1** · last updated 31 October 2026 · [Read this page on the website](https://chronic8000.github.io/aqemu/docs/guest-os.html) · [Get AQEMU on the Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) (£12.99, 7-day trial)

A **guest** is the operating system inside your VM. AQEMU's New VM Wizard has a ready-made **profile** for each OS below: the emulator, machine, CPU, memory, disk and devices to start with, plus a tip. Pick **Guest Operating System** on the wizard's first page and choose from the tree.

## How many? (counted from the source)

| What | Count | Where it comes from |
| --- | --- | --- |
| Named operating systems in the wizard | **144** | `resources/wizard_trees.json` (`operating_systems`), not counting consoles/boards, lab setups, helper VMs and "Other" |
| Consoles, retro machines and dev boards | **69** | the **Consoles & Retro** branch |
| Lab setups (advanced) | **13** | the **Lab** branch |
| Ready-made wizard profiles in total | **230** | `os_profiles` in the same file |
| Saved VM templates | **25** | `resources/os_templates/*.aqvmt` |
| QEMU machine types AQEMU knows about | **1,175** across **37** QEMU emulators | `docs/qemu_machine_catalog.json` (generated on a Linux host) |

A profile is a starting point, not a promise that every release of that OS installs cleanly. Some tips say "experimental", and they mean it.

## Guides by family

| Family | Guide | OSes |
| --- | --- | --- |
| Windows | [Windows guests](Windows-Guests) | 31 (Windows 1.x – Windows 11, Windows Server 2000 – 2025) |
| Windows 11 on ARM | [Windows 11 on ARM, host by host](Windows-11-on-ARM-by-Host) | Windows 11 (ARM64) on every host |
| Linux | [Linux guests](Linux-Guests) | 47 (x86_64, ARM64 and 32-bit x86 distros, plus Linux on IBM Z) |
| BSD | [BSD guests](BSD-Guests) | 8 |
| DOS and OS/2 | [DOS, OS/2 and retro PCs](DOS-OS2-and-Retro-PCs) | 7 |
| Unix and workstations | [Unix and workstation guests](Unix-and-Workstation-Guests) | 16 (Solaris, illumos, IRIX, HP-UX, Tru64, OpenVMS, SCO, AIX, NeXTSTEP, OPENSTEP) |
| Other | [Other operating systems](Other-Guest-Operating-Systems) | 22 (Haiku, ReactOS, ChromeOS, SteamOS, Android, Plan 9…) |
| TrueNAS | [TrueNAS and storage labs](TrueNAS-Guests) | 3 TrueNAS installs + 3 storage labs |
| Apple (experimental) | [macOS and classic Mac OS](macOS-and-Classic-Mac-OS---Experimental) · [iOS / Apple SoC](iOS-and-Apple-SoC---Experimental) | 10 |
| Boards | [ARM, RISC-V, PowerPC, MIPS and other boards](ARM-RISC-V-and-Other-Boards) | 69 |

31 + 47 + 8 + 7 + 16 + 22 + 3 + 10 = **144**.

## Apple entries

Apple guests are **experimental**. AQEMU doesn't include, distribute or tell you where to get any Apple software, firmware or keys. You source those yourself.

| Wizard entry | Covered in |
| --- | --- |
| macOS, Mac OS X Intel, Darwin | [macOS guide](macOS-and-Classic-Mac-OS---Experimental) (Intel path) |
| Mac OS 6, Mac OS 7, Mac OS 8, Mac OS 9, Mac OS X PPC | [macOS guide](macOS-and-Classic-Mac-OS---Experimental) (classic Mac paths) |
| iOS (ARM64) | [iOS / Apple SoC guide](iOS-and-Apple-SoC---Experimental) |
| macOS Apple Silicon (ARM64) | No profile of its own yet. See the [macOS guide](macOS-and-Classic-Mac-OS---Experimental). |
| NeXTSTEP, OPENSTEP | [Unix and workstation guests](Unix-and-Workstation-Guests) |

## Lab setups

The **Lab** branch holds 13 advanced setups for people who already know QEMU: PowerNV, s390x Debian, RISC-V virt lab, LoongArch virt lab, WoA native Linux, WoA x86 via TCG, Original Xbox, Android (AOSP Emulator), macOS (OpenCore), Nitro Enclave, SEV-SNP Guest, TDX Guest and Darwin research shell. They aren't covered in the v1 guides.

## Speed in one line

A guest is fast only when its CPU family matches your PC and AQEMU can use WHPX (Windows) or KVM (Linux). Otherwise it runs under TCG, which is slower but runs nearly anything. Details: [Accelerators](Accelerators).

| Your PC | Fast guests |
| --- | --- |
| Windows x64 / Linux x64 | Guests that use `qemu-system-x86_64` |
| Windows ARM64 / Linux ARM64 | Guests that use `qemu-system-aarch64` |

---

More: [Documentation Hub](Documentation) · [New VM Wizard](New-VM-Wizard)


---

*This page mirrors [`docs/guides/guest-os/README.md`](https://github.com/chronic8000/aqemu/blob/master/docs/guides/guest-os/README.md) and is re-synced from the repo, so edits made here can be overwritten. To change it for good, open a pull request or an [issue](https://github.com/chronic8000/aqemu/issues).*  
[Website version](https://chronic8000.github.io/aqemu/docs/guest-os.html) · [Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) · [Source on GitHub](https://github.com/chronic8000/aqemu)
