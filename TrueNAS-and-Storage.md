# TrueNAS and storage appliances

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Free from https://www.truenas.com/download/ (CORE and SCALE).

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## TrueNAS CORE

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **TrueNAS CORE**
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


## TrueNAS SCALE

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **TrueNAS SCALE**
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


## TrueNAS SCALE (ARM64)

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **TrueNAS SCALE (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 32 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `truenas`, `4kn_default`, `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TrueNAS SCALE (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** TrueNAS SCALE (ARM64 / Linux / ZFS) → AArch64 + virt with VirtIO. Defaults to 4096-byte (4Kn) native sector size for optimal OpenZFS performance.


## TrueNAS lab

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **TrueNAS lab**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 16 GB, disk bus `virtio-scsi-pci`, display `virtio-vga` (alternatives: `std`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `truenas`, `4kn_default`, `truenas_lab`, `uefi`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TrueNAS lab**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** TrueNAS lab: 8 GB RAM, UEFI, four empty 4Kn VirtIO-SCSI disks with unique serials, and a VirtIO NIC. No pool is created. Boot your own TrueNAS ISO.


## Folder-backed disks

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **Folder-backed disks**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 16 GB, disk bus `virtio-scsi-pci` (alternatives: `nvme`), display `virtio-vga` (alternatives: `std`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `truenas`, `4kn_default`, `folder_backed`, `uefi`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Folder-backed disks**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Creates empty 4Kn disks in a folder you choose and attaches them with VirtIO-SCSI or NVMe. No pool is created.


## Storage network

- **Profile to pick:** New VM Wizard → TrueNAS / Storage → **Storage network**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` · **CPU:** `max`
- **Defaults:** RAM 8192 MB, disk 16 GB, disk bus `virtio-scsi-pci`, display `virtio-vga` (alternatives: `std`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `truenas`, `4kn_default`, `storage_network`, `uefi`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Storage network**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Four empty VMs on one loopback multicast network: two TrueNAS nodes, a Linux client, and a Windows client. No operating system and no pool is created.

