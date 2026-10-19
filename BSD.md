# BSD

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** All free from the projects: https://www.freebsd.org/where/ , https://www.netbsd.org/ , https://www.openbsd.org/faq/faq4.html , https://www.dragonflybsd.org/download/ , https://ghostbsd.org/download , TrueNAS CORE from https://www.truenas.com/download/.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## DragonFly BSD

- **Profile to pick:** New VM Wizard → BSD → **DragonFly BSD**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **DragonFly BSD**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** DragonFly BSD → x86_64 (PC) + Q35 with VirtIO.


## FreeBSD (32-bit)

- **Profile to pick:** New VM Wizard → BSD → **FreeBSD (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **FreeBSD (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** FreeBSD 32-bit → i386 PC.


## FreeBSD (64-bit)

- **Profile to pick:** New VM Wizard → BSD → **FreeBSD (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **FreeBSD (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** FreeBSD → x86_64 (PC) + Q35 with VirtIO.


## GhostBSD

- **Profile to pick:** New VM Wizard → BSD → **GhostBSD**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **GhostBSD**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** GhostBSD → x86_64 + Q35 with VirtIO (FreeBSD-based desktop).


## NetBSD (32-bit)

- **Profile to pick:** New VM Wizard → BSD → **NetBSD (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NetBSD (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NetBSD 32-bit → i386 PC.


## NetBSD (64-bit)

- **Profile to pick:** New VM Wizard → BSD → **NetBSD (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NetBSD (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NetBSD → x86_64 (PC) + Q35 with VirtIO.


## OpenBSD (32-bit)

- **Profile to pick:** New VM Wizard → BSD → **OpenBSD (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenBSD (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenBSD 32-bit → i386 PC.


## OpenBSD (64-bit)

- **Profile to pick:** New VM Wizard → BSD → **OpenBSD (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenBSD (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenBSD → x86_64 (PC) + Q35 with VirtIO.


## TrueNAS CORE

- **Profile to pick:** New VM Wizard → BSD → **TrueNAS CORE**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 32 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`, `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `virtio-net-pci` (alternatives: `e1000e`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `truenas`, `4kn_default`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TrueNAS CORE**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** TrueNAS CORE (FreeBSD/ZFS) → x86_64 + Q35 with VirtIO. Defaults to 4096-byte (4Kn) native sector size for optimal ZFS performance.

