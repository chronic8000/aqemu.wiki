# Commercial UNIX, VMS and IBM (DEC, HP, IBM, SCO, SGI, Sun)

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** These are commercial systems: use install media and licences you own (e.g. OpenVMS community licences from VMS Software, Solaris 11.4 from https://www.oracle.com/solaris/). Debian s390x/IBM Z Linux images are free from the distribution.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## OpenVMS

- **Profile to pick:** New VM Wizard → DEC → **OpenVMS**
- **Arch:** Alpha (`qemu-system-alpha`) · **Machine:** `clipper` · **CPU:** `ev4`
- **Defaults:** RAM 512 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenVMS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenVMS → Alpha Server / clipper (best QEMU fit). VAX is not available in mainline QEMU.


## Tru64 UNIX

- **Profile to pick:** New VM Wizard → DEC → **Tru64 UNIX**
- **Arch:** Alpha (`qemu-system-alpha`) · **Machine:** `clipper` · **CPU:** `ev4`
- **Defaults:** RAM 512 MB, disk 10 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Tru64 UNIX**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Tru64 UNIX → Alpha Server / clipper.


## HP-UX

- **Profile to pick:** New VM Wizard → HP → **HP-UX**
- **Arch:** PA-RISC (`qemu-system-hppa`) · **Machine:** `B160L` · **CPU:** `pa-8700`
- **Defaults:** RAM 512 MB, disk 10 GB, network `tulip`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `hppa_scsi`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **HP-UX**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** HP-UX → qemu-system-hppa + B160L. Use SCSI disk (lsi53c895a). Needs a PA-RISC QEMU build and HP-UX install media.


## AIX

- **Profile to pick:** New VM Wizard → IBM → **AIX**
- **Arch:** PowerPC 64 (`qemu-system-ppc64`) · **Machine:** `pseries` · **CPU:** `power8_v2.0`
- **Defaults:** RAM 2048 MB, disk 20 GB, network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **AIX**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** AIX → qemu-system-ppc64 -M pseries -cpu POWER8. WHPX cannot accelerate POWER (TCG only, very slow). Use virtio-scsi, ≥2 GB RAM. For a VGA window do not set prom-env input/output to /vdevice/vty (that is for -nographic serial). True host↔guest clipboard needs spice-vdagent in the guest — AIX/SLOF do not provide that; paste into the QEMU window is host-display only. Prebuilt VMware VMDKs often fail with SLOF E3403 Bad executable.


## ArcaOS

- **Profile to pick:** New VM Wizard → IBM → **ArcaOS**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 512 MB, disk 8 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `rtl8139` (alternatives: `pcnet`), sound `es1370` (alternatives: `sb16`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ArcaOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ArcaOS → i386 PC with IDE disk (not VirtIO), ACPI off.


## eComStation

- **Profile to pick:** New VM Wizard → IBM → **eComStation**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 512 MB, disk 8 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `rtl8139` (alternatives: `pcnet`), sound `es1370` (alternatives: `sb16`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **eComStation**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** eComStation → i386 PC with IDE disk (not VirtIO), ACPI off.


## Linux on IBM Z

- **Profile to pick:** New VM Wizard → IBM → **Linux on IBM Z**
- **Arch:** s390x (`qemu-system-s390x`) · **Machine:** `s390-ccw-virtio` · **CPU:** `max`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `virtio`, display `none`, network `virtio-net-ccw` (alternatives: `virtio-net-pci`), sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Linux on IBM Z**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Linux on IBM Z → qemu-system-s390x + s390-ccw-virtio. VirtIO CCW disk/net; typically headless (no VGA).


## OS/2

- **Profile to pick:** New VM Wizard → IBM → **OS/2**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`) · **CPU:** `pentium3`
- **Defaults:** RAM 512 MB, disk 4 GB, disk bus `ide`, display `cirrus` (alternatives: `std`), network `rtl8139` (alternatives: `pcnet`), sound `es1370` (alternatives: `sb16`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OS/2**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OS/2 Warp (proven AQEMU profile): i386 + pc, Force TCG / pentium3, cirrus, ACPI off, IDE (not VirtIO), rtl8139, ES1370, 512 MB, 1 CPU. LVM Error 9 usually means VirtIO/ACPI.


## OpenServer

- **Profile to pick:** New VM Wizard → SCO → **OpenServer**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 8 GB, network `rtl8139`, sound `sb16`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenServer**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SCO OpenServer → i386 PC, IDE, cirrus VGA. Classic retail/banking Unix; period media required.


## UnixWare

- **Profile to pick:** New VM Wizard → SCO → **UnixWare**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 8 GB, network `rtl8139`, sound `sb16`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **UnixWare**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SCO UnixWare → i386 PC, IDE, cirrus VGA.


## IRIX 5.x

- **Profile to pick:** New VM Wizard → SGI → **IRIX 5.x**
- **Arch:** MIPS64 (`qemu-system-mips64`) · **Machine:** `magnum` · **CPU:** `5Kf`
- **Defaults:** RAM 256 MB, disk 8 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **IRIX 5.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** IRIX 5.x → qemu-system-mips64 -M magnum. Experimental; needs a suitable IRIX image.


## IRIX 6.x

- **Profile to pick:** New VM Wizard → SGI → **IRIX 6.x**
- **Arch:** MIPS64 (`qemu-system-mips64`) · **Machine:** `magnum` · **CPU:** `5Kf`
- **Defaults:** RAM 256 MB, disk 8 GB, network `e1000`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **IRIX 6.x**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** IRIX 6.x → qemu-system-mips64 -M magnum. Experimental; needs a suitable IRIX image.


## illumos

- **Profile to pick:** New VM Wizard → Sun → **illumos**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-i440fx` (alternatives: `pc`, `q35`) · **CPU:** `qemu64`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `e1000` (alternatives: `rtl8139`), sound `sb16` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **illumos**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** illumos → x86_64 (PC) + Q35 with VirtIO.


## OmniOS

- **Profile to pick:** New VM Wizard → Sun → **OmniOS**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-q35` (alternatives: `q35`, `pc-i440fx`, `pc`) · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 20 GB, disk bus `ahci` (alternatives: `virtio-blk-pci`), display `std` (alternatives: `virtio`), network `e1000` (alternatives: `virtio-net-pci`), sound `intel-hda`
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OmniOS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OmniOS → x86_64 (PC) + Q35 with VirtIO.


## OpenSolaris

- **Profile to pick:** New VM Wizard → Sun → **OpenSolaris**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-i440fx` (alternatives: `pc`, `q35`) · **CPU:** `qemu64`
- **Defaults:** RAM 4096 MB, disk 20 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `e1000` (alternatives: `rtl8139`), sound `sb16` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenSolaris**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenSolaris → same family as Solaris x86: std VGA, IDE, e1000, AC97, WHPX/KVM preferred.


## Solaris SPARC

- **Profile to pick:** New VM Wizard → Sun → **Solaris SPARC**
- **Arch:** SPARC64 (`qemu-system-sparc64`) · **Machine:** `sun4u` (alternatives: `sun4v`, `niagara`) · **CPU:** `TI-UltraSparc-II`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `scsi` (alternatives: `ide`), display `std`, network `sunhme` (alternatives: `ne2k_pci`), sound `sb16` (alternatives: `none`)
- **Accelerator:** TCG
- **Firmware:** Machine default firmware

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Solaris SPARC**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Solaris SPARC → SPARC 64 / sun4u.


## Solaris x86

- **Profile to pick:** New VM Wizard → Sun → **Solaris x86**
- **Arch:** x86-64 (`qemu-system-x86_64`) · **Machine:** `pc-i440fx` (alternatives: `pc`, `q35`) · **CPU:** `qemu64`
- **Defaults:** RAM 8192 MB, disk 32 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `e1000` (alternatives: `rtl8139`), sound `sb16` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Solaris x86**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Solaris 11.4 x86 (r/qemu_kvm recipe): pc+usb=off, std VGA, e1000, sb16, IDE, 8 GB, WHPX/KVM, PIIX4 disable_s3/s4. Use sol-11_4-text-x86.iso. Install can sit on the SunOS banner / at 99% for 1–2 hours while the disk image keeps growing — not frozen. After install: create a normal user (root console login blocked); later pkg update + solaris-desktop; then VirtIO is optional.


## Solaris x86 (32-bit)

- **Profile to pick:** New VM Wizard → Sun → **Solaris x86 (32-bit)**
- **Arch:** x86 (`qemu-system-i386`) · **Machine:** `pc-i440fx` (alternatives: `pc`, `q35`) · **CPU:** `qemu32`
- **Defaults:** RAM 1024 MB, disk 20 GB, disk bus `ide` (alternatives: `ahci`), display `std`, network `e1000` (alternatives: `rtl8139`), sound `sb16` (alternatives: `ac97`)
- **Accelerator:** WHPX (Windows x64) / KVM (Linux x86); TCG otherwise
- **Firmware:** Default QEMU firmware (SeaBIOS on PC)

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Solaris x86 (32-bit)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Legacy Solaris 8/9/early 10 x86 (32-bit only) → IBM PC 32Bit. Modern ISOs will say “No long mode support” here — use Solaris x86 instead.

