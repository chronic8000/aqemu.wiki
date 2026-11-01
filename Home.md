**AQEMU VM Manager** is a desktop front end for QEMU on Windows and Linux. It turns QEMU's long command lines into a wizard and ready-made profiles, with an embedded display, so you can run other operating systems and other CPU architectures in a window.

- **Microsoft Store:** £12.99 with a 7-day trial, for Windows x64 and Windows on Arm (ARM64): https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki
- **Linux x64 and ARM64:** build from the open-source code: https://github.com/chronic8000/aqemu (GPLv2)
- **Website and docs:** https://chronic8000.github.io/aqemu/
- **Bugs and requests:** https://github.com/chronic8000/aqemu/issues

## Get support
**Stuck? We reply.** Pick whichever suits you:
- **Facebook:** message or comment on the [Chronic Engineering Page](https://www.facebook.com/profile.php?id=61596274823653). Bugs reported there get logged on GitHub.
- **GitHub:** open an issue at [GitHub Issues](https://github.com/chronic8000/aqemu/issues). In the app, **Help → Copy setup for a GitHub issue** copies your AQEMU version, host and QEMU path.
- **Docs:** [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]] · [[Documentation]] · [website docs](https://chronic8000.github.io/aqemu/docs/)

The New VM Wizard has **230 operating system profiles**, and AQEMU's machine catalog lists **1,175 QEMU machine types**. See [[Guest Operating Systems|Guest-Operating-Systems]].

These pages mirror the **Docs v1** in the repo's [`docs/`](https://github.com/chronic8000/aqemu/tree/master/docs) folder (last updated 31 October 2026). Each page links to its website version.

### Start here
- [[Documentation|Documentation]]: AQEMU v1 documentation: getting started on each host, the New VM Wizard, settings, networking, storage, troubleshooting and guides for every guest OS.
- [[Install from the Microsoft Store|Install-from-the-Microsoft-Store]]: Install AQEMU from the Microsoft Store: price, 7-day trial, and what you get.
- [[First Start|First-Start]]: What happens the first time you open AQEMU, and the First Start Wizard.
- [[Your First Virtual Machine|Your-First-Virtual-Machine]]: Make and start your first virtual machine in AQEMU, step by step.
- [[Command Line|Command-Line]]: The AQEMU command line: start, stop and query VMs over D-Bus on Linux.

### Hosts
- [[Host Windows x64|Host-Windows-x64]]: Running AQEMU on Windows x64: WHPX, KVM through WSL, and which guests run fast.
- [[Host Windows ARM64|Host-Windows-ARM64]]: Running AQEMU on Windows on ARM (Snapdragon): WHPX for ARM64 guests and TCG for the rest.
- [[Host Linux x64|Host-Linux-x64]]: Running AQEMU on Linux x64: KVM, Xen and TCG.
- [[Host Linux ARM64|Host-Linux-ARM64]]: Running AQEMU on Linux ARM64: KVM for ARM64 guests and TCG for the rest.

### Using AQEMU
- [[New VM Wizard|New-VM-Wizard]]: The AQEMU New Virtual Machine Wizard and its seven ways to make a VM.
- [[Session Toolbar|Session-Toolbar]]: Every button on the AQEMU session toolbar above a running VM.
- [[Display Mouse and Keyboard|Display-Mouse-and-Keyboard]]: AQEMU display options: embedded or separate window, mouse modes, resolution, VNC and SPICE.
- [[Networking|Networking]]: AQEMU networking: NAT, bridge, TAP, port forwarding, TFTP/SMB and network card models.
- [[Storage and Disks|Storage-and-Disks]]: AQEMU storage: disk formats, the Media tab, disk bus, conversion, SAN storage and recovery.
- [[File Transfer and Shared Folders|File-Transfer-and-Shared-Folders]]: Moving files between your computer and an AQEMU guest.
- [[Copy and Paste|Copy-and-Paste]]: Copy and paste text and files between your computer and an AQEMU guest.
- [[Snapshots and Saved State|Snapshots-and-Saved-State]]: Saved state, snapshots, snapshot mode and Recovery Checkpoint in AQEMU.
- [[Accelerators|Accelerators]]: AQEMU accelerators: TCG, WHPX, KVM and Xen, and when each one is used.
- [[Troubleshooting and FAQ|Troubleshooting-and-FAQ]]: Fix common AQEMU problems and find answers to frequently asked questions.
- [[User Guide|User-Guide]]: AQEMU user guide: first start, main window, the New Virtual Machine Wizard, settings tabs and advanced options.

### Guest operating systems
- [[Guest Operating Systems|Guest-Operating-Systems]]: Every guest operating system in the AQEMU New VM Wizard, grouped by family.
- [[Windows 11 and Legacy Windows|Windows-11-and-Legacy-Windows]]: Run Windows 11 on ARM and x86, plus Windows 9x, XP and 7, in AQEMU: defaults, lifecycle modes, TPM and OOBE tips.
- [[Windows Guests|Windows-Guests]]: Windows guests in AQEMU: the settings the wizard picks for each version.
- [[Windows 11 on ARM by Host|Windows-11-on-ARM-by-Host]]: Windows 11 on ARM64 in AQEMU, on each of the four hosts.
- [[Linux Guests|Linux-Guests]]: Linux guests in AQEMU: the settings the wizard picks for each distribution.
- [[BSD Guests|BSD-Guests]]: BSD guests in AQEMU: FreeBSD, OpenBSD, NetBSD and more.
- [[Unix and Workstation Guests|Unix-and-Workstation-Guests]]: Unix guests in AQEMU: Solaris, AIX, HP-UX, IRIX and more.
- [[DOS OS2 and Retro PCs|DOS-OS2-and-Retro-PCs]]: DOS, OS/2, consoles and retro systems in AQEMU.
- [[TrueNAS Guests|TrueNAS-Guests]]: TrueNAS guests and TrueNAS integration in AQEMU.
- [[Other Guest Operating Systems|Other-Guest-Operating-Systems]]: Other guest operating systems in AQEMU: Haiku, ReactOS, ChromeOS, Android and more.
- [[ARM RISC-V and Other Boards|ARM-RISC-V-and-Other-Boards]]: ARM and RISC-V boards in AQEMU, and the full QEMU machine list.
- [[Operating System Catalog|Operating-System-Catalog]]: Operating systems in AQEMU: Linux, BSD, Raspberry Pi, RISC-V, POWER, SPARC, IBM Z, DOS, OS/2, templates and guest tools.
- [[macOS and Classic Mac OS - Experimental|macOS-and-Classic-Mac-OS---Experimental]]: Experimental: Classic Mac OS on PowerPC and the experimental Intel macOS profile in AQEMU.
- [[iOS and Apple SoC - Experimental|iOS-and-Apple-SoC---Experimental]]: Experimental research tooling: the Apple SoC (t8030) tools in AQEMU. You supply all Apple software yourself.

### Reference
- [[Settings Tab Map|Settings-Tab-Map]]: A map of every per-VM settings tab in AQEMU.
- [[Preferences|Preferences]]: AQEMU Preferences: QEMU installation, WSL/KVM, interface, logs, network, USB and more.
- [[Menus Reference|Menus-Reference]]: Every item in the AQEMU menu bar and what it does.
- [[New VM Wizard Paths|New-VM-Wizard-Paths]]: How the AQEMU wizard paths map to QEMU machines and devices.
- [[AQEMU vs virt-manager|AQEMU-vs-virt-manager]]: How AQEMU differs from virt-manager.

## Older per-profile pages
The per-profile tables written for the wiki on 19 October 2026 are still here: [[Supported Operating Systems]].

## Editing this wiki
Any signed-in GitHub user can edit these pages. Please:
1. Keep guides accurate. Write down what you actually tested: AQEMU version, host OS and CPU, guest version.
2. **No piracy links.** Link only to official downloads, or tell readers to use media they own.
3. Put bugs in [Issues](https://github.com/chronic8000/aqemu/issues), not the wiki.
4. The pages listed above are re-synced from `docs/` in the repo. For lasting changes, open a pull request.

AQEMU does not ship operating system images, ROMs, BIOS dumps or Apple firmware. Bring your own, as the law in your country requires.
