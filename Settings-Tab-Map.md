> **Docs v1** · last updated 31 October 2026 · [Read this page on the website](https://chronic8000.github.io/aqemu/docs/settings-tabs.html) · [Get AQEMU on the Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) (£12.99, 7-day trial)

Select a VM in the list on the left, and its settings appear in tabs on the right. When you change something, click **Apply** to save it, or **Discard Changes** to undo it.

AQEMU-wide settings (not per VM) are in **File → Preferences…**. See [Preferences](Preferences).

---

| Tab | Sub-tabs | What it's for | Full guide |
| --- | --- | --- | --- |
| **Info** | — | A read-only summary of the VM, with a screenshot. Choose what it shows under **Preferences → Info Tab**. | — |
| **Machine** | — | CPU, memory, accelerator, boot order, graphics, mouse, sound, disk bus, and special panels for some guests | [Machine tab](#machine-tab) below |
| **Media** | Device Manager, Folder Sharing, Computer Ports, Boot Kernel, Special Images | Disks, CDs, floppies, shared folders, ports, direct kernel boot, flash/ROM images | [Storage and disks](Storage-and-Disks) |
| **Display** | VNC Remote, SPICE Remote, QEMU Window | Where the guest appears, plus remote viewing | [Display](Display-Mouse-and-Keyboard) |
| **Network** | Network, Redirections, TFTP/SAMBA | Network cards, port forwarding, TFTP and SMB | [Networking](Networking) |
| **Storage** | — | **Enable TrueNAS Guest Integration** | [TrueNAS](TrueNAS-Guests) |

## Machine tab

| Area | Settings |
| --- | --- |
| **Machine** | **Machine** (board), **CPU Model**, **Architecture**, **CPUs**, **Accelerator** |
| **Options** | **Name**, **Boot** order, **Graphics**, **Resolution**, **Keyboard** |
| **Mouse** | **Pointer mode** (Seamless / Relative), **Mouse device**, **USB controller**, **USB version**, **SPICE agent mouse** ([details](Display-Mouse-and-Keyboard#2-mouse-seamless-or-relative)) |
| **Memory** | A memory slider with the host's free memory shown, and **Remove limitation on maximum amount of memory** |
| **Sound** | Sound Blaster 16, ENSONIQ ES1370, Yamaha YM3812, AC97, Gravis Ultrasound GF1, PC Speaker, Intel HDA, cs4231a, VirtIO Sound, USB Audio, plus `-audiodev`, timer period and HDA codec |
| **Disk bus** | **Interface** for the main disk ([details](Storage-and-Disks#4-disk-interface-the-bus)) |
| **Checkboxes** | **Enable ACPI (Power & System Control)**, **Snapshot mode**, **Use local time**, **Fullscreen mode** |
| **Advanced** | Extra options for power users |

Some guests show an extra panel:

- **Windows 11 ARM:** **Apply VirtIO defaults** and a **Mode** chooser (Install Windows / First boot / Normal / OOBE). See [Windows 11 on ARM](Windows-11-and-Legacy-Windows#1-windows-11-on-arm).
- **Intel macOS (experimental):** OpenCore, installer image, **Apple SMC OSK** (AQEMU never pre-fills this), **Launch via WSL/KVM** and AMD GPU passthrough. See [macOS](macOS-and-Classic-Mac-OS---Experimental).
- **Apple SoC / iOS (experimental):** DeviceTree, kernel and boot arguments. See [iOS (Apple SoC)](iOS-and-Apple-SoC---Experimental).

> **Snapshot mode** throws away every change when the VM stops. See [Snapshots](Snapshots-and-Saved-State).

---

[Documentation Hub](Documentation) · [Preferences](Preferences) · [Menus](Menus-Reference)


---

*This page mirrors [`docs/reference/settings/README.md`](https://github.com/chronic8000/aqemu/blob/master/docs/reference/settings/README.md) and is re-synced from the repo, so edits made here can be overwritten. To change it for good, open a pull request or an [issue](https://github.com/chronic8000/aqemu/issues).*  
[Website version](https://chronic8000.github.io/aqemu/docs/settings-tabs.html) · [Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) · [Source on GitHub](https://github.com/chronic8000/aqemu)
