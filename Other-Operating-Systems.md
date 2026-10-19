# Other operating systems (Haiku, ReactOS, Plan 9, Android and more)

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Use each project's official download page (e.g. https://www.haiku-os.org/get-haiku/ , https://reactos.org/download/ , https://www.android-x86.org/ , https://chromeenterprise.google/os/chromeosflex/ , https://9front.org/ , https://www.redox-os.org/ , https://www.templeos.org/). Commercial systems (BeOS, AmigaOS, MorphOS, QNX) need media you own.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## 9front

- **Profile to pick:** New VM Wizard → Other → **9front**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **9front**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** 9front (Plan 9 fork) → x86_64 + pc, std VGA, IDE, e1000. Attach 9front ISO; networking is central.


## AmigaOS

- **Profile to pick:** New VM Wizard → Other → **AmigaOS**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `amigaone` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **AmigaOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** AmigaOS → PowerPC / amigaone. Requires qemu-system-ppc with amigaone machine support.


## Android

- **Profile to pick:** New VM Wizard → Other → **Android**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `virtio`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Android**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Android → AArch64 virt + VirtIO.


## BeOS

- **Profile to pick:** New VM Wizard → Other → **BeOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `pentium3`
- **Defaults:** RAM 256 MB, disk 8 GB, network `rtl8139`, sound `es1370`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **BeOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** BeOS → x86 (i386 PC). Use a BeOS-compatible disk/ISO.


## Chrome OS Flex

- **Profile to pick:** New VM Wizard → Other → **Chrome OS Flex**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 40 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `chromeos_flex`, `virtio_vga`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Chrome OS Flex**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Chrome OS Flex: extract recovery .bin, attach as raw disk (not ISO), install to VirtIO/qcow2. Prefer VirtIO VGA; on Linux/KVM try VirtIO VGA (GL). Not official in VMs.


## ChromeOS

- **Profile to pick:** New VM Wizard → Other → **ChromeOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ChromeOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ChromeOS (Brunch/Chromium OS style) → x86_64 + Q35. For Google’s Flex recovery .bin use “Chrome OS Flex” instead.


## Fuchsia

- **Profile to pick:** New VM Wizard → Other → **Fuchsia**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Fuchsia**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Fuchsia → x86_64 + Q35/VirtIO. Official workflow often uses Google ffx + QEMU; AQEMU gives a starting preset.


## Haiku (32-bit)

- **Profile to pick:** New VM Wizard → Other → **Haiku (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Haiku (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Haiku 32-bit → i386 PC.


## Haiku (64-bit)

- **Profile to pick:** New VM Wizard → Other → **Haiku (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Haiku (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Haiku → x86_64 (PC) + Q35 with VirtIO.


## KolibriOS

- **Profile to pick:** New VM Wizard → Other → **KolibriOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`, `isapc`) · **CPU:** `pentium3`
- **Defaults:** RAM 128 MB, disk 2 GB, disk bus `ide`, display `std` (alternatives: `cirrus`), network `ne2k_pci` (alternatives: `rtl8139`, `none`), sound `sb16`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **KolibriOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** KolibriOS → x86 (i386 PC).


## MenuetOS

- **Profile to pick:** New VM Wizard → Other → **MenuetOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, network `rtl8139`, sound `sb16`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MenuetOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MenuetOS 64-bit → qemu-system-x86_64. Boot from floppy image (FDA) or ISO; distinct from 32-bit KolibriOS.


## Minix

- **Profile to pick:** New VM Wizard → Other → **Minix**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Minix**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Minix 3 → i386 PC. IDE disk recommended for classic images.


## MorphOS

- **Profile to pick:** New VM Wizard → Other → **MorphOS**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `sam460ex` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MorphOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MorphOS → PowerPC / sam460ex. Requires qemu-system-ppc with sam460ex.


## Other

- **Profile to pick:** New VM Wizard → Other → **Other**
- **Arch:** Host arch (`qemu-system-host`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, network `e1000`, sound `hda`
- **Accelerator:** Native accelerator for host arch
- **Firmware:** Machine default firmware
- **Profile flags:** `host_default`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Other**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Generic default from host architecture. Computer Type remains fully editable.


## Plan 9

- **Profile to pick:** New VM Wizard → Other → **Plan 9**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Plan 9**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Plan 9 → x86_64 + pc, std VGA, IDE, e1000. Prefer 9front for an actively maintained fork.


## QNX

- **Profile to pick:** New VM Wizard → Other → **QNX**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 10 GB, network `e1000`, sound `hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `qnx_rtc`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **QNX**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** QNX Neutrino → x86_64 PC. Timer-sensitive: AQEMU adds -rtc clock=vm. Legacy QNX 4 may need i386.


## ReactOS (32-bit)

- **Profile to pick:** New VM Wizard → Other → **ReactOS (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 1024 MB, disk 4 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `rtl8139` (alternatives: `e1000`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ReactOS (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ReactOS 32-bit (proven AQEMU profile): i386 + pc, Force TCG / pentium3, std VGA, IDE (classic -hda), e1000, AC97, usb-tablet, native display, 1 GB, 1 CPU.


## ReactOS (64-bit)

- **Profile to pick:** New VM Wizard → Other → **ReactOS (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `qemu64`
- **Defaults:** RAM 4096 MB, disk 8 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `rtl8139` (alternatives: `e1000`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ReactOS (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ReactOS 64-bit (experimental builds) → x86_64 PC. Prefer 32-bit for stable ISOs.


## Redox OS

- **Profile to pick:** New VM Wizard → Other → **Redox OS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 10 GB, network `e1000`, sound `hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Redox OS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Redox OS (Rust microkernel) → x86_64 + Q35, std VGA. Use official Redox images.


## RISC OS

- **Profile to pick:** New VM Wizard → Other → **RISC OS**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RISC OS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RISC OS → ARM virt. Needs a specialized RISC OS image; machine choice may need tuning.


## SerenityOS

- **Profile to pick:** New VM Wizard → Other → **SerenityOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SerenityOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SerenityOS → x86_64 (PC) + Q35 with VirtIO.


## SteamOS

- **Profile to pick:** New VM Wizard → Other → **SteamOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 64 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `steamos`, `uefi`, `nvme_disk`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SteamOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SteamOS recovery (.bz2→.img): UEFI + NVMe install disk required (/dev/nvme0n1). After install, force Plasma before reboot — Gaming Mode needs Deck AMD GPU (passthrough optional).


## TempleOS

- **Profile to pick:** New VM Wizard → Other → **TempleOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 2 GB, network `rtl8139`, sound `pcspk`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TempleOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** TempleOS → x86 (i386 PC).

