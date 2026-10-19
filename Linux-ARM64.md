# Linux on ARM64

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Download the ARM64 (aarch64) ISO or image from the distribution's official site (ubuntu.com, debian.org, fedoraproject.org, archlinuxarm.org, raspberrypi.com, alpinelinux.org, etc.).

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## AlmaLinux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **AlmaLinux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **AlmaLinux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** AlmaLinux (ARM64 / AArch64) → virt + VirtIO, enterprise RHEL-compatible.


## Alpine Linux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Alpine Linux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 10 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Alpine Linux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Alpine Linux (ARM64 / AArch64) → virt + VirtIO, lightweight Alpine for ARM.


## Arch Linux ARM (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Arch Linux ARM (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arch Linux ARM (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arch Linux ARM (AArch64) → virt + VirtIO, UEFI firmware. Uses KVM native acceleration on ARM hosts.


## CentOS Stream (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **CentOS Stream (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **CentOS Stream (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** CentOS Stream (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## Debian (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Debian (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Debian (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Debian (ARM64 / AArch64) → virt + VirtIO, UEFI firmware. Uses KVM native acceleration on ARM hosts.


## Fedora (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Fedora (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Fedora (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Fedora (ARM64 / AArch64) → virt + VirtIO, UEFI firmware. Uses KVM native acceleration on ARM hosts.


## Generic Linux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Generic Linux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Generic Linux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Generic Linux (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## Gentoo (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Gentoo (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 30 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Gentoo (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Gentoo (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## Kali Linux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Kali Linux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 30 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Kali Linux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Kali Linux (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## NixOS (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **NixOS (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 30 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NixOS (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NixOS (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## openSUSE (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **openSUSE (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **openSUSE (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** openSUSE Leap / Tumbleweed (ARM64) → virt + VirtIO, UEFI firmware.


## Pop!_OS (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Pop!_OS (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Pop!_OS (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Pop!_OS (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.


## Raspberry Pi OS (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Raspberry Pi OS (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi OS (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi OS (ARM64 / 64-bit) → virt + VirtIO, Debian-based.


## Rocky Linux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Rocky Linux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Rocky Linux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Rocky Linux (ARM64 / AArch64) → virt + VirtIO, enterprise RHEL-compatible.


## TrueNAS SCALE (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **TrueNAS SCALE (ARM64)**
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


## Ubuntu (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Ubuntu (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 25 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Ubuntu (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Ubuntu (ARM64 / AArch64) → virt + VirtIO, UEFI firmware. Uses KVM native acceleration on ARM hosts.


## Void Linux (ARM64)

- **Profile to pick:** New VM Wizard → Linux > ARM64 / AArch64 (Modern ARM) → **Void Linux (ARM64)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 15 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), display `virtio-gpu-pci` (alternatives: `ramfb`), network `virtio-net-pci`, sound `intel-hda` (alternatives: `none`)
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** UEFI (CODE + VARS; each VM gets its own VARS copy)
- **Profile flags:** `uefi`, `arm64_linux`, `prefer_kvm_on_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Void Linux (ARM64)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Void Linux (ARM64 / AArch64) → virt + VirtIO, UEFI firmware.

