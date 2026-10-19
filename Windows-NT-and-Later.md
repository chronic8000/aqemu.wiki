# Windows NT, 2000, XP and later (incl. Server)

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Use Microsoft media you are licensed for: current releases from https://www.microsoft.com/software-download/ (Windows 10/11, Windows 11 ARM64 ISO via https://www.microsoft.com/software-download/windows11arm64), evaluation images of Windows Server from https://www.microsoft.com/evalcenter, or your own original discs for older versions. VirtIO drivers: https://github.com/virtio-win/virtio-win-pkg-scripts.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## Windows NT 3.x

- **Profile to pick:** New VM Wizard → Microsoft → **Windows NT 3.x**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `pentium2`
- **Defaults:** RAM 128 MB, disk 8 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows NT 3.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows NT 3.x → x86 (i386 PC). Avoid x86_64.


## Windows NT 4.0

- **Profile to pick:** New VM Wizard → Microsoft → **Windows NT 4.0**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `pentium2`
- **Defaults:** RAM 128 MB, disk 8 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows NT 4.0**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows NT 4.0 → x86 (i386 PC). Avoid x86_64.


## Windows 2000

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 2000**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 512 MB, disk 16 GB, disk bus `ide` (alternatives: `lsi53c895a`, `ahci`), display `vmware-svga` (alternatives: `std`), network `rtl8139` (alternatives: `e1000`, `pcnet`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `win2k_hack`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 2000**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 2000 → x86 (i386 PC) + pc. Win2K disk hack can help.


## Windows XP (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows XP (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `ide` (alternatives: `lsi53c895a`, `ahci`), display `vmware-svga` (alternatives: `std`), network `rtl8139` (alternatives: `e1000`, `pcnet`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows XP (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows XP 32-bit (proven AQEMU profile): i386 + pc, Force TCG / pentium3, std VGA, ACPI off, IDE, rtl8139, AC97, 1 GB, 1 CPU. Avoid WHPX (black text-mode setup).


## Windows XP (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows XP (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `qemu64`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ide` (alternatives: `lsi53c895a`, `ahci`), display `vmware-svga` (alternatives: `std`), network `rtl8139` (alternatives: `e1000`, `pcnet`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows XP (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows XP x64 Edition → qemu-system-x86_64 + pc (i440FX).


## Windows Vista (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Vista (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Vista (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Vista 32-bit → i386 PC.


## Windows Vista (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Vista (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Vista (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Vista 64-bit → x86_64 + Q35.


## Windows 7 (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 7 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 7 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 7 32-bit → i386 PC.


## Windows 7 (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 7 (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 7 (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 7 64-bit → x86_64 + Q35.


## Windows 8 (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 8 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 8 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 8 32-bit → i386 PC.


## Windows 8 (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 8 (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 8 (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 8 64-bit → x86_64 + Q35.


## Windows 8.1 (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 8.1 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 8.1 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 8.1 32-bit → i386 PC.


## Windows 8.1 (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 8.1 (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 8.1 (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 8.1 64-bit → x86_64 + Q35.


## Windows 10 (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 10 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 10 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 10 32-bit → i386 PC (legacy; prefer 64-bit).


## Windows 10 (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 10 (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 10 (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows 10 64-bit → x86_64 + Q35.


## Windows 11

- **Profile to pick:** New VM Wizard → Microsoft → **Windows 11**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `nvme` (alternatives: `virtio-scsi-pci`, `ahci`), display `virtio-vga` (alternatives: `bochs-display`, `std`), network `virtio-net-pci` (alternatives: `e1000e`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)
- **Profile flags:** `win11_host_arm`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows 11**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.
5. For Windows 11 add the VirtIO drivers ISO if the installer cannot see the disk.

**Known issues / notes:** Windows 11 → x86_64 (PC) + Q35. On ARM hosts AQEMU switches to AArch64 + virt.


## Windows Server 2000

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2000**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `ide` (alternatives: `lsi53c895a`, `ahci`), display `vmware-svga` (alternatives: `std`), network `rtl8139` (alternatives: `e1000`, `pcnet`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2000**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2000 → x86 (i386 PC).


## Windows Server 2003

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2003**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `ide` (alternatives: `lsi53c895a`, `ahci`), display `vmware-svga` (alternatives: `std`), network `rtl8139` (alternatives: `e1000`, `pcnet`), sound `ac97` (alternatives: `es1370`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2003**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2003 → x86 (i386 PC).


## Windows Server 2008 (32-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2008 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `qemu32`
- **Defaults:** RAM 2048 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2008 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2008 32-bit → i386 PC.


## Windows Server 2008 (64-bit)

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2008 (64-bit)**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2008 (64-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2008 64-bit → x86_64 + Q35.


## Windows Server 2012

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2012**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2012**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2012 → x86_64 (PC) + Q35.


## Windows Server 2016

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2016**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2016**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2016 → x86_64 (PC) + Q35.


## Windows Server 2019

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2019**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`, `pc-i440fx`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `ahci` (alternatives: `nvme`, `virtio-blk-pci`), display `qxl` (alternatives: `virtio-vga`, `std`), network `e1000e` (alternatives: `virtio-net-pci`, `e1000`), sound `intel-hda` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2019**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2019 → x86_64 (PC) + Q35.


## Windows Server 2022

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2022**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `nvme` (alternatives: `virtio-scsi-pci`, `ahci`), display `virtio-vga` (alternatives: `bochs-display`, `std`), network `virtio-net-pci` (alternatives: `e1000e`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2022**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2022 → x86_64 (PC) + Q35.


## Windows Server 2025

- **Profile to pick:** New VM Wizard → Microsoft → **Windows Server 2025**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `q35` (alternatives: `pc-q35`) · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 40 GB, disk bus `nvme` (alternatives: `virtio-scsi-pci`, `ahci`), display `virtio-vga` (alternatives: `bochs-display`, `std`), network `virtio-net-pci` (alternatives: `e1000e`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Windows Server 2025**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Windows Server 2025 → x86_64 (PC) + Q35.

