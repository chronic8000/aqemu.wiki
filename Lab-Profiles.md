# Lab profiles (experimental)

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Lab profiles expect you to bring your own open firmware, kernels and disks (see each profile tip).

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## PowerNV

- **Profile to pick:** New VM Wizard → Lab → **PowerNV**
- **Arch:** PowerPC 64 (`qemu-system-ppc64`) · **Machine:** `powernv`
- **Defaults:** RAM 2048 MB
- **Accelerator:** TCG
- **Firmware:** Firmware/ROM you supply
- **Boot files the wizard asks for:** Firmware (required), Kernel (optional)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **PowerNV**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** PowerNV uses the bundled qemu-system-ppc64. Bring your own firmware and disk.


## s390x Debian

- **Profile to pick:** New VM Wizard → Lab → **s390x Debian**
- **Arch:** s390x (`qemu-system-s390x`) · **Machine:** `s390-ccw-virtio`
- **Defaults:** RAM 1024 MB
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Boot files the wizard asks for:** Kernel (required), Initrd (optional), Kernel arguments (optional)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **s390x Debian**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** s390x uses the bundled qemu-system-s390x. Open firmware and kernels only.


## RISC-V virt lab

- **Profile to pick:** New VM Wizard → Lab → **RISC-V virt lab**
- **Arch:** RISC-V 64 (`qemu-system-riscv64`) · **Machine:** `virt`
- **Defaults:** RAM 2048 MB
- **Accelerator:** TCG
- **Firmware:** Firmware/ROM you supply
- **Boot files the wizard asks for:** OpenSBI / firmware (required), Kernel (required), Initrd (optional)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RISC-V virt lab**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RISC-V virt. Open firmware and kernels only.


## LoongArch virt lab

- **Profile to pick:** New VM Wizard → Lab → **LoongArch virt lab**
- **Arch:** LoongArch (`qemu-system-loongarch64`) · **Machine:** `virt`
- **Defaults:** RAM 2048 MB
- **Accelerator:** TCG
- **Firmware:** Firmware/ROM you supply
- **Boot files the wizard asks for:** Firmware (required), Kernel (required)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **LoongArch virt lab**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** LoongArch virt. Open firmware and kernels only.


## WoA native Linux

- **Profile to pick:** New VM Wizard → Lab → **WoA native Linux**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt`
- **Defaults:** RAM 4096 MB
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **WoA native Linux**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows on ARM: a native aarch64 guest. This is not WHPX for an x86 guest.


## WoA x86 via TCG

- **Profile to pick:** New VM Wizard → Lab → **WoA x86 via TCG**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35`
- **Defaults:** RAM 2048 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **WoA x86 via TCG**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows on ARM runs this x86 guest with TCG. WHPX is not offered.


## Original Xbox

- **Profile to pick:** New VM Wizard → Lab → **Original Xbox**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc`
- **Defaults:** RAM 64 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Firmware/ROM you supply
- **Boot files the wizard asks for:** Flash BIOS (required), MCPX (required)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Original Xbox**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Bring your own xemu binary, MCPX, flash BIOS, HDD, DVD, and EEPROM. AQEMU does not ship Microsoft ROMs.


## Android (AOSP Emulator)

- **Profile to pick:** New VM Wizard → Lab → **Android (AOSP Emulator)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35`
- **Defaults:** RAM 2048 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Android (AOSP Emulator)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Uses an Android SDK already installed on this computer. AQEMU does not vendor Google's emulator.


## macOS (OpenCore)

- **Profile to pick:** New VM Wizard → Lab → **macOS (OpenCore)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35`
- **Defaults:** RAM 4096 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **macOS (OpenCore)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenCore and Apple media stay on your disk. AQEMU does not include macOS.


## Nitro Enclave

- **Profile to pick:** New VM Wizard → Lab → **Nitro Enclave**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `nitro-enclave`
- **Defaults:** RAM 2048 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Boot files the wizard asks for:** Enclave image (.eif) (required)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Nitro Enclave**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Linux or WSL. Bring your own .eif and vhost-user-vsock helper.


## SEV-SNP Guest

- **Profile to pick:** New VM Wizard → Lab → **SEV-SNP Guest**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35`
- **Defaults:** RAM 4096 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SEV-SNP Guest**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Shown when this Linux host has SEV. Hidden on Windows Store builds.


## TDX Guest

- **Profile to pick:** New VM Wizard → Lab → **TDX Guest**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35`
- **Defaults:** RAM 4096 MB
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **TDX Guest**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Linux host with TDX firmware. Hidden on Windows Store builds.


## Darwin research shell

- **Profile to pick:** New VM Wizard → Lab → **Darwin research shell**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt`
- **Defaults:** RAM 2048 MB
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Boot files the wizard asks for:** Firmware directory (required)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Darwin research shell**.
3. Fill in the boot files listed above.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Import a firmware directory prepared on a Mac. This is not Inferno and it does not boot SpringBoard.

