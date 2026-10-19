# Linux on 32-bit x86

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Download a 32-bit (i386/i686) ISO from the distribution's official site or archive; many distros have dropped new 32-bit releases.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## Alpine Linux (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Alpine Linux (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 512 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Alpine Linux (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Alpine Linux 32-bit → i386 PC. Prefer for older ISOs.


## Arch Linux (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Arch Linux (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arch Linux (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arch Linux 32-bit → i386 PC. Prefer for older ISOs.


## Debian (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Debian (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Debian (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Debian 32-bit → i386 PC. Prefer for older ISOs.


## Fedora (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Fedora (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Fedora (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Fedora 32-bit → i386 PC. Prefer for older ISOs.


## Generic Linux (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Generic Linux (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Generic Linux (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Generic Linux 32-bit → i386 PC. Prefer for older ISOs.


## Linux Mint (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Linux Mint (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Linux Mint (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Linux Mint 32-bit → i386 PC. Prefer for older ISOs.


## openSUSE (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **openSUSE (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **openSUSE (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** openSUSE 32-bit → i386 PC. Prefer for older ISOs.


## Tiny Core Linux (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Tiny Core Linux (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 256 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Tiny Core Linux (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Tiny Core Linux 32-bit → i386 PC. Prefer for older ISOs.


## Ubuntu (32-bit)

- **Profile to pick:** New VM Wizard → Linux > x86 32-bit (Legacy PC) → **Ubuntu (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Ubuntu (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Ubuntu 32-bit → i386 PC. Prefer for older ISOs.

