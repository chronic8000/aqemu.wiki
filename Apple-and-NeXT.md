# Apple (classic Mac OS, Mac OS X, macOS) and NeXT

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Apple OS images are not shipped by AQEMU. Use media you own (original discs, or installers downloaded from Apple with your Apple ID on genuine Apple hardware) and ROMs dumped from machines you own. Darwin source/ISOs come from Apple open source (https://opensource.apple.com/).

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## Darwin

- **Profile to pick:** New VM Wizard → Apple → **Darwin**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `e1000-82545em` (alternatives: `e1000e`, `virtio-net-pci`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `intel_macos`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Darwin**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Darwin / Intel macOS path: qemu-system-x86_64 + q35. Supply OpenCore, OVMF, OSK, install media.


## iOS (ARM64)

- **Wizard path:** Apple → iOS (ARM64)
- **Arch / machine:** aarch64 (Inferno applesoc) / t8030 / s8000
- This profile has its own guide: [[iOS (Inferno)]].

## iPhone IPSW Restore Companion

- **Profile to pick:** New VM Wizard → Apple → **iPhone IPSW Restore Companion**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`, `pc`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `virtio-blk-pci` (alternatives: `ahci`), network `virtio-net-pci` (alternatives: `e1000`), sound `none`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **iPhone IPSW Restore Companion**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Ubuntu Server companion for Inferno IPSW restore. Wizard downloads the ISO, mounts it as CD-ROM, creates companion.qcow2, and shows install/SSH/idevicerestore steps. Run alongside your iOS VM.


## Mac OS 6

- **Profile to pick:** New VM Wizard → Apple → **Mac OS 6**
- **Arch:** m68k (`qemu-system-m68k`) · **Machine:** `q800` · **CPU:** `any`
- **Defaults:** RAM 64 MB, disk 2 GB, disk bus `scsi`, display `none`, network `dp83932` (alternatives: `none`), sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS 6**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** System 6 / early Mac OS → qemu-system-m68k + Quadra 800 (q800). Experimental; supply your own disk/ROM image.


## Mac OS 7

- **Profile to pick:** New VM Wizard → Apple → **Mac OS 7**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mac99` (alternatives: `g3beige`) · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `ide`, display `std`, network `sungem`, sound `screamer` (alternatives: `none`)
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS 7**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Classic Mac OS 7 → qemu-system-ppc + mac99. Supply your own boot CD/ISO or HDD image.


## Mac OS 8

- **Profile to pick:** New VM Wizard → Apple → **Mac OS 8**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mac99` (alternatives: `g3beige`) · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `ide`, display `std`, network `sungem`, sound `screamer` (alternatives: `none`)
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS 8**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Classic Mac OS 8 → qemu-system-ppc + mac99. Supply your own boot CD/ISO or HDD image.


## Mac OS 9

- **Profile to pick:** New VM Wizard → Apple → **Mac OS 9**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mac99` (alternatives: `g3beige`) · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `ide`, display `std`, network `sungem`, sound `screamer` (alternatives: `none`)
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS 9**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Classic Mac OS 9 → qemu-system-ppc + mac99. Supply your own boot CD/ISO or HDD image.


## Mac OS X Intel

- **Profile to pick:** New VM Wizard → Apple → **Mac OS X Intel**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `e1000-82545em` (alternatives: `e1000e`, `virtio-net-pci`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `intel_macos`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS X Intel**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Intel Mac OS X (experimental): qemu-system-x86_64 + q35 (PC-class hardware for OpenCore). Supply OpenCore, OVMF, OSK, install media.


## Mac OS X PPC

- **Profile to pick:** New VM Wizard → Apple → **Mac OS X PPC**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mac99` (alternatives: `g3beige`) · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 10 GB, disk bus `ide`, display `std`, network `sungem`, sound `screamer` (alternatives: `none`)
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Mac OS X PPC**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Mac OS X PPC → qemu-system-ppc + mac99. Ensure qemu-system-ppc is installed.


## macOS

- **Profile to pick:** New VM Wizard → Apple → **macOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`), display `virtio-vga` (alternatives: `qxl`, `std`), network `e1000-82545em` (alternatives: `e1000e`, `virtio-net-pci`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `intel_macos`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **macOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Intel macOS (experimental): qemu-system-x86_64 + q35 (PC-class hardware for OpenCore — not Apple Silicon). On an x86_64 host AQEMU selects KVM/WHPX by default. Supply OpenCore, OVMF, OSK, install media. AQEMU does not ship Apple files.


## macOS Apple Silicon (ARM64)

- **Wizard path:** Apple → macOS Apple Silicon (ARM64)
- **Arch / machine:** aarch64 (Inferno applesoc) / per qemu-system-applesoc -machine help
- This profile has its own guide: [[iOS (Inferno)]].

## macOS x86_64 vGPU (Reims)

- **Wizard path:** Apple → macOS x86_64 vGPU (Reims)
- **Arch / machine:** x86-64 (Reims, WSL) / q35
- This profile has its own guide: [[Reims]].

## NeXTSTEP

- **Profile to pick:** New VM Wizard → Apple → **NeXTSTEP**
- **Arch:** m68k (`qemu-system-m68k`) · **Machine:** `next-cube` · **CPU:** `m68040`
- **Defaults:** RAM 128 MB, disk 4 GB, network `dp8393x`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NeXTSTEP**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NeXTSTEP → qemu-system-m68k + next-cube. Supply NeXT install media; experimental.


## OPENSTEP

- **Profile to pick:** New VM Wizard → Apple → **OPENSTEP**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, network `ne2k_pci`, sound `sb16`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OPENSTEP**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OPENSTEP / NeXTSTEP for Intel → i386 PC. Use period install media; drivers are picky.

