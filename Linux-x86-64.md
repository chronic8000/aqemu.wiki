# Linux on x86-64

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Download the 64-bit ISO from the distribution's official site. RHEL needs a free Red Hat Developer account.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## AlmaLinux

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **AlmaLinux**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **AlmaLinux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** AlmaLinux → x86_64 (PC) + Q35 with VirtIO.


## Alpine Linux (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Alpine Linux (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Alpine Linux (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Alpine Linux → x86_64 (PC) + Q35 with VirtIO.


## Arch Linux (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Arch Linux (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arch Linux (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arch Linux → x86_64 (PC) + Q35 with VirtIO.


## CentOS Stream

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **CentOS Stream**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **CentOS Stream**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** CentOS Stream → x86_64 + Q35 with VirtIO (RHEL upstream).


## Debian (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Debian (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Debian (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Debian → x86_64 (PC) + Q35 with VirtIO.


## elementary OS

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **elementary OS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **elementary OS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** elementary OS → x86_64 + Q35 with VirtIO.


## Fedora (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Fedora (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Fedora (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Fedora → x86_64 (PC) + Q35 with VirtIO.


## Generic Linux (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Generic Linux (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Generic Linux (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Generic Linux → x86_64 (PC) + Q35 with VirtIO. Change Computer Type for other arches.


## Gentoo

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Gentoo**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Gentoo**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Gentoo → x86_64 (PC) + Q35 with VirtIO.


## Kali Linux

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Kali Linux**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Kali Linux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Kali Linux → x86_64 (PC) + Q35 with VirtIO.


## Linux Mint (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Linux Mint (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Linux Mint (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Linux Mint → x86_64 (PC) + Q35 with VirtIO.


## NixOS

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **NixOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NixOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NixOS → x86_64 + Q35 + VirtIO. UEFI/OVMF recommended for modern installers.


## openSUSE (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **openSUSE (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **openSUSE (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** openSUSE → x86_64 (PC) + Q35 with VirtIO.


## Pop!_OS

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Pop!_OS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `virtio_vga_gl`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Pop!_OS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Pop!_OS → x86_64 + Q35. Prefer VirtIO VGA (GL) on Linux/KVM for COSMIC/GNOME.


## RHEL

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **RHEL**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RHEL**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RHEL → x86_64 (PC) + Q35 with VirtIO.


## Rocky Linux

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Rocky Linux**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Rocky Linux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Rocky Linux → x86_64 (PC) + Q35 with VirtIO.


## Slackware

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Slackware**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, network `virtio-net-pci`, sound `hda_virtio`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Slackware**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Slackware → x86_64 (PC) + Q35 with VirtIO.


## SUSE Linux

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **SUSE Linux**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SUSE Linux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SUSE Linux → x86_64 (PC) + Q35 with VirtIO.


## Tiny Core Linux (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Tiny Core Linux (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Tiny Core Linux (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Tiny Core Linux → x86_64 (PC) + Q35 with VirtIO.


## TrueNAS SCALE

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **TrueNAS SCALE**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 32 GB, disk bus `nvme` (alternatives: `virtio-scsi-pci`, `ahci`), display `virtio-vga` (alternatives: `bochs-display`, `std`), network `virtio-net-pci` (alternatives: `e1000e`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `truenas`, `4kn_default`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TrueNAS SCALE**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** TrueNAS SCALE (Linux/Debian/ZFS) → x86_64 + Q35 with VirtIO. Defaults to 4096-byte (4Kn) native sector size for optimal OpenZFS performance.


## Ubuntu (64-bit)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Ubuntu (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Ubuntu (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Ubuntu desktop → x86_64 + Q35, 4 GB RAM recommended (GNOME live/install fails on 2 GB under TCG). Prefer WHPX/KVM; CPU max.


## IPSW Restore Companion (Ubuntu)

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **IPSW Restore Companion (Ubuntu)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`, `pc`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`), network `virtio-net-pci` (alternatives: `e1000`), sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **IPSW Restore Companion (Ubuntu)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Same as Apple → iPhone IPSW Restore Companion: Ubuntu Server VM with installer ISO mounted for ChefKiss Inferno restores.


## Void Linux

- **Profile to pick:** New VM Wizard → Linux > x86_64 (64-bit PC) → **Void Linux**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Void Linux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Void Linux → x86_64 + Q35 with VirtIO.

