# DOS, Windows 1.x–3.x and Windows 9x

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** FreeDOS is free from https://www.freedos.org/download/. MS-DOS, PC DOS, DR-DOS and Windows 1.x–ME are not sold any more: use your own original disks/CDs and licence key.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## DR-DOS

- **Profile to pick:** New VM Wizard → Microsoft → **DR-DOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 32 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **DR-DOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** DR-DOS → x86 (i386 PC) + Legacy ISA.


## FreeDOS

- **Profile to pick:** New VM Wizard → Microsoft → **FreeDOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `max`
- **Defaults:** RAM 64 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **FreeDOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** FreeDOS → i386 PC (IDE). Supports FAT32/LFN/CD-ROM better than MS-DOS. Prefer IBM PC 32Bit.


## MS-DOS

- **Profile to pick:** New VM Wizard → Microsoft → **MS-DOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 32 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MS-DOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** DOS → x86 (i386 PC) + Legacy ISA. 64-bit guests cannot run DOS.


## PC DOS

- **Profile to pick:** New VM Wizard → Microsoft → **PC DOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 32 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **PC DOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** PC DOS → x86 (i386 PC) + Legacy ISA.


## Windows 1.x

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 1.x**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 16 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 1.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 1.x needs x86 (i386 PC) / ISA PC. Cannot run as an x86_64 guest.


## Windows 2.x

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 2.x**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 16 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 2.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 2.x needs x86 (i386 PC) / ISA PC. Cannot run as an x86_64 guest.


## Windows 3.x

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 3.x**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `486`
- **Defaults:** RAM 16 MB, disk 2 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 3.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 3.x needs x86 (i386 PC) / ISA PC. Cannot run as an x86_64 guest.


## Windows 95

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 95**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium2`
- **Defaults:** RAM 128 MB, disk 8 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** TCG (forced; WHPX hangs Win9x)
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `win95_98`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 95**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 95 → x86 (i386 PC) + pc (i440FX). Force TCG on Windows hosts; CPU pentium2; cirrus; ACPI off.


## Windows 98

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 98**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium2`
- **Defaults:** RAM 128 MB, disk 8 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** TCG (forced; WHPX hangs Win9x)
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `win95_98`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 98**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 98 (proven AQEMU profile): i386 + pc, Force TCG / pentium2, cirrus, ACPI off, IDE disk, ne2k_pci, sb16, 128 MB, 1 CPU.


## Windows ME

- **Profile to pick:** New VM Wizard → Microsoft → **Windows ME**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium2`
- **Defaults:** RAM 256 MB, disk 8 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `ne2k_pci` (alternatives: `pcnet`, `rtl8139`), sound `sb16` (alternatives: `es1370`, `none`)
- **Accelerator:** TCG (forced; WHPX hangs Win9x)
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows ME**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows ME → x86 (i386 PC) + pc (i440FX). Not forced to pure TCG (unlike 95/98).

