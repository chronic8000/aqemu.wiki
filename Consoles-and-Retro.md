# Consoles and retro machines

*Generated from AQEMU 1.6.0 `resources/wizard_trees.json`. Community edits welcome; please keep facts tied to the code or tested results.*

**Where to get media:** Use firmware/ROM dumps from hardware you own, or freely licensed homebrew. No ROM/BIOS download links are provided here.

Every profile is picked in **New VM Wizard**; the wizard path is shown per profile. Values below are the wizard defaults — you can change them before creating the VM.

See also: [[Getting Started]] · [[Supported Operating Systems]] · [[Troubleshooting]]

## 440 Bamboo

- **Profile to pick:** New VM Wizard → Consoles & Retro → **440 Bamboo**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `bamboo` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **440 Bamboo**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** 440 Bamboo → qemu-system-ppc -M bamboo. PowerPC 440 Bamboo board.


## ARM Integrator/CP

- **Profile to pick:** New VM Wizard → Consoles & Retro → **ARM Integrator/CP**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ARM Integrator/CP**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ARM Integrator/CP → qemu-system-arm -M integratorcp. ARM Integrator/CP development board.


## ARM Versatile AB

- **Profile to pick:** New VM Wizard → Consoles & Retro → **ARM Versatile AB**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ARM Versatile AB**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ARM Versatile AB → qemu-system-arm -M versatileab. ARM Versatile Application Baseboard.


## ARM Versatile PB

- **Profile to pick:** New VM Wizard → Consoles & Retro → **ARM Versatile PB**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ARM Versatile PB**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ARM Versatile PB → qemu-system-arm -M versatilepb. Classic ARM Versatile Platform Baseboard.


## ARM Virt (generic)

- **Profile to pick:** New VM Wizard → Consoles & Retro → **ARM Virt (generic)**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **ARM Virt (generic)**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** ARM Virt (generic) → qemu-system-aarch64 -M virt. Generic ARM virt machine — best for Linux/Android-on-ARM VMs.


## AmigaOne

- **Profile to pick:** New VM Wizard → Consoles & Retro → **AmigaOne**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `amigaone` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **AmigaOne**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** AmigaOne → qemu-system-ppc -M amigaone. AmigaOne PowerPC board.


## Arduino Duemilanove

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Arduino Duemilanove**
- **Arch:** AVR (`qemu-system-avr`) · **Machine:** `arduino-duemilanove` · **CPU:** `avr5`
- **Defaults:** RAM 2 MB, disk 1 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arduino Duemilanove**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arduino Duemilanove → qemu-system-avr -M arduino-duemilanove. ATmega168 Arduino; load firmware ELF.


## Arduino Mega

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Arduino Mega**
- **Arch:** AVR (`qemu-system-avr`) · **Machine:** `arduino-mega` · **CPU:** `avr5`
- **Defaults:** RAM 8 MB, disk 1 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arduino Mega**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arduino Mega → qemu-system-avr -M arduino-mega. ATmega2560 Arduino; load firmware ELF.


## Arduino Uno

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Arduino Uno**
- **Arch:** AVR (`qemu-system-avr`) · **Machine:** `arduino-uno` · **CPU:** `avr5`
- **Defaults:** RAM 2 MB, disk 1 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Arduino Uno**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Arduino Uno → qemu-system-avr -M arduino-uno. ATmega328P Arduino Uno; load firmware ELF.


## B-L475E-IOT01A

- **Profile to pick:** New VM Wizard → Consoles & Retro → **B-L475E-IOT01A**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **B-L475E-IOT01A**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** B-L475E-IOT01A → qemu-system-arm -M b-l475e-iot01a. STM32L4 Discovery IoT node.


## BBC micro:bit

- **Profile to pick:** New VM Wizard → Consoles & Retro → **BBC micro:bit**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **BBC micro:bit**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** BBC micro:bit → qemu-system-arm -M microbit. Load .hex/.elf firmware; not a desktop OS.


## Cubieboard

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Cubieboard**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Cubieboard**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Cubieboard → qemu-system-arm -M cubieboard. Allwinner A10 board.


## Freescale Sabre Lite

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Freescale Sabre Lite**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Freescale Sabre Lite**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Freescale Sabre Lite → qemu-system-arm -M sabrelite. i.MX6 Sabre Lite.


## IBM Power Series 6050/6070

- **Profile to pick:** New VM Wizard → Consoles & Retro → **IBM Power Series 6050/6070**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `40p` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **IBM Power Series 6050/6070**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** IBM Power Series 6050/6070 → qemu-system-ppc -M 40p. IBM RS/6000 40p (PREP).


## Kyoto Microcomputer KZM-ARM11

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Kyoto Microcomputer KZM-ARM11**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Kyoto Microcomputer KZM-ARM11**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Kyoto Microcomputer KZM-ARM11 → qemu-system-arm -M kzm. KZM-ARM11-01 board.


## Loongson-3 Virt

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Loongson-3 Virt**
- **Arch:** MIPS64EL (`qemu-system-mips64el`) · **Machine:** `loongson3-virt` · **CPU:** `20Kc`
- **Defaults:** RAM 1024 MB, disk 16 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Loongson-3 Virt**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Loongson-3 Virt → qemu-system-mips64el -M loongson3-virt. Loongson-3 virtual platform.


## MIPS Boston

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MIPS Boston**
- **Arch:** MIPS64EL (`qemu-system-mips64el`) · **Machine:** `boston` · **CPU:** `20Kc`
- **Defaults:** RAM 1024 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MIPS Boston**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MIPS Boston → qemu-system-mips64el -M boston. MIPS Boston board.


## MIPS Magnum

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MIPS Magnum**
- **Arch:** MIPS64 (`qemu-system-mips64`) · **Machine:** `magnum` · **CPU:** `20Kc`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MIPS Magnum**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MIPS Magnum → qemu-system-mips64 -M magnum. MIPS Magnum R4000.


## MIPS Malta

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MIPS Malta**
- **Arch:** MIPS64EL (`qemu-system-mips64el`) · **Machine:** `malta` · **CPU:** `20Kc`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MIPS Malta**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MIPS Malta → qemu-system-mips64el -M malta. MIPS Malta development board.


## MIPS Pica 61

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MIPS Pica 61**
- **Arch:** MIPS64 (`qemu-system-mips64`) · **Machine:** `pica61` · **CPU:** `20Kc`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MIPS Pica 61**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MIPS Pica 61 → qemu-system-mips64 -M pica61. MIPS Jazz Pica 61.


## MPC8544DS

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPC8544DS**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mpc8544ds` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPC8544DS**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPC8544DS → qemu-system-ppc -M mpc8544ds. Freescale MPC8544DS.


## MPS2 AN385

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPS2 AN385**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPS2 AN385**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPS2 AN385 → qemu-system-arm -M mps2-an385. ARM MPS2 FPGA (AN385).


## MPS2 AN505

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPS2 AN505**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPS2 AN505**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPS2 AN505 → qemu-system-arm -M mps2-an505. ARM MPS2 FPGA (AN505).


## MPS2 AN521

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPS2 AN521**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPS2 AN521**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPS2 AN521 → qemu-system-arm -M mps2-an521. ARM MPS2 FPGA (AN521).


## MPS3 AN524

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPS3 AN524**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPS3 AN524**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPS3 AN524 → qemu-system-arm -M mps3-an524. ARM MPS3 FPGA (AN524).


## MPS3 AN547

- **Profile to pick:** New VM Wizard → Consoles & Retro → **MPS3 AN547**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **MPS3 AN547**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** MPS3 AN547 → qemu-system-arm -M mps3-an547. ARM MPS3 FPGA (AN547).


## Macintosh Quadra 800

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Macintosh Quadra 800**
- **Arch:** m68k (`qemu-system-m68k`) · **Machine:** `q800` · **CPU:** `any`
- **Defaults:** RAM 128 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Macintosh Quadra 800**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Macintosh Quadra 800 → qemu-system-m68k -M q800. Macintosh Quadra 800 (m68k).


## NeXT Cube

- **Profile to pick:** New VM Wizard → Consoles & Retro → **NeXT Cube**
- **Arch:** m68k (`qemu-system-m68k`) · **Machine:** `next-cube` · **CPU:** `m68040`
- **Defaults:** RAM 128 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **NeXT Cube**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** NeXT Cube → qemu-system-m68k -M next-cube. NeXT Cube hardware for NeXTSTEP.


## Netduino 2

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Netduino 2**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Netduino 2**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Netduino 2 → qemu-system-arm -M netduino2. Netduino 2 (STM32).


## Netduino Plus 2

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Netduino Plus 2**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Netduino Plus 2**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Netduino Plus 2 → qemu-system-arm -M netduinoplus2. Netduino Plus 2.


## Olimex STM32-H405

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Olimex STM32-H405**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Olimex STM32-H405**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Olimex STM32-H405 → qemu-system-arm -M olimex-stm32-h405. Olimex STM32-H405 board.


## OpenTitan

- **Profile to pick:** New VM Wizard → Consoles & Retro → **OpenTitan**
- **Arch:** RISC-V 32 (`qemu-system-riscv32`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 1 GB, disk bus `virtio-blk-pci`, network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **OpenTitan**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** OpenTitan → qemu-system-riscv32 -M opentitan. OpenTitan Earl Grey.


## Orange Pi PC

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Orange Pi PC**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Orange Pi PC**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Orange Pi PC → qemu-system-arm -M orangepi-pc. Allwinner H3 board.


## Pegasos I

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Pegasos I**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `pegasos1` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Pegasos I**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Pegasos I → qemu-system-ppc -M pegasos1. Genesi/bPlan Pegasos I.


## Pegasos II

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Pegasos II**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `pegasos2` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Pegasos II**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Pegasos II → qemu-system-ppc -M pegasos2. Genesi/bPlan Pegasos II.


## Petalogix ML605

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Petalogix ML605**
- **Arch:** MicroBlaze (`qemu-system-microblaze`) · **Machine:** `petalogix-ml605` · **CPU:** `microblaze-cpu`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Petalogix ML605**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Petalogix ML605 → qemu-system-microblaze -M petalogix-ml605. Petalogix ML605.


## PowerMac G3 Beige

- **Profile to pick:** New VM Wizard → Consoles & Retro → **PowerMac G3 Beige**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `g3beige` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **PowerMac G3 Beige**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** PowerMac G3 Beige → qemu-system-ppc -M g3beige. OldWorld Power Macintosh G3 (Beige).


## PowerMac Mac99

- **Profile to pick:** New VM Wizard → Consoles & Retro → **PowerMac Mac99**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `mac99` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **PowerMac Mac99**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** PowerMac Mac99 → qemu-system-ppc -M mac99. PowerMac G4-ish mac99 machine.


## PowerPC e500

- **Profile to pick:** New VM Wizard → Consoles & Retro → **PowerPC e500**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `ppce500` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **PowerPC e500**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** PowerPC e500 → qemu-system-ppc -M ppce500. Freescale e500 platform.


## RISC-V Spike

- **Profile to pick:** New VM Wizard → Consoles & Retro → **RISC-V Spike**
- **Arch:** RISC-V 64 (`qemu-system-riscv64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci`, network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RISC-V Spike**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RISC-V Spike → qemu-system-riscv64 -M spike. RISC-V Spike ISA simulator machine.


## Raspberry Pi 1

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi 1**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi 1**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi 1 → qemu-system-arm -M raspi1ap. SD image required.


## Raspberry Pi 2

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi 2**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi 2**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi 2 → qemu-system-arm -M raspi2b. SD image required.


## Raspberry Pi 3

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi 3**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi 3**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi 3 → qemu-system-aarch64 -M raspi3b. SD image; experimental in many builds.


## Raspberry Pi 3A+

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi 3A+**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi 3A+**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi 3A+ → qemu-system-aarch64 -M raspi3ap. SD image; experimental in many builds.


## Raspberry Pi 4

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi 4**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi 4**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi 4 → qemu-system-aarch64 -M raspi4b. SD image; experimental in many builds.


## Raspberry Pi Zero

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Raspberry Pi Zero**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Raspberry Pi Zero**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Raspberry Pi Zero → qemu-system-arm -M raspi0. SD image required; machine support varies by QEMU build.


## RealView EB

- **Profile to pick:** New VM Wizard → Consoles & Retro → **RealView EB**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RealView EB**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RealView EB → qemu-system-arm -M realview-eb. ARM RealView Emulation Baseboard.


## RealView EB MPCore

- **Profile to pick:** New VM Wizard → Consoles & Retro → **RealView EB MPCore**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RealView EB MPCore**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RealView EB MPCore → qemu-system-arm -M realview-eb-mpcore. RealView EB with MPCore.


## RealView PB-A8

- **Profile to pick:** New VM Wizard → Consoles & Retro → **RealView PB-A8**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RealView PB-A8**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RealView PB-A8 → qemu-system-arm -M realview-pb-a8. RealView Platform Baseboard for Cortex-A8.


## RealView PBX-A9

- **Profile to pick:** New VM Wizard → Consoles & Retro → **RealView PBX-A9**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **RealView PBX-A9**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** RealView PBX-A9 → qemu-system-arm -M realview-pbx-a9. RealView PBX for Cortex-A9.


## Renesas R2D

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Renesas R2D**
- **Arch:** SH4 (`qemu-system-sh4`) · **Machine:** `r2d` · **CPU:** `sh7750r`
- **Defaults:** RAM 128 MB, disk 2 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Renesas R2D**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Renesas R2D → qemu-system-sh4 -M r2d. Renesas SH4 R2D-PLUS.


## SBSA Reference

- **Profile to pick:** New VM Wizard → Consoles & Retro → **SBSA Reference**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SBSA Reference**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SBSA Reference → qemu-system-aarch64 -M sbsa-ref. ARM SBSA Reference Platform.


## STM32VLDISCOVERY

- **Profile to pick:** New VM Wizard → Consoles & Retro → **STM32VLDISCOVERY**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **STM32VLDISCOVERY**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** STM32VLDISCOVERY → qemu-system-arm -M stm32vldiscovery. ST STM32VLDISCOVERY board.


## Sam460ex

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Sam460ex**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `sam460ex` · **CPU:** `g4`
- **Defaults:** RAM 512 MB, disk 8 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Sam460ex**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Sam460ex → qemu-system-ppc -M sam460ex. ACube Sam460ex Amiga-compatible.


## Sharp Zaurus SL-5500

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Sharp Zaurus SL-5500**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 64 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Sharp Zaurus SL-5500**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Sharp Zaurus SL-5500 → qemu-system-arm -M collie. Sharp Zaurus Collie PDA.


## SiFive E31

- **Profile to pick:** New VM Wizard → Consoles & Retro → **SiFive E31**
- **Arch:** RISC-V 32 (`qemu-system-riscv32`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci`, network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SiFive E31**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SiFive E31 → qemu-system-riscv32 -M sifive_e. SiFive E31 / HiFive1-class.


## SiFive HiFive Unleashed

- **Profile to pick:** New VM Wizard → Consoles & Retro → **SiFive HiFive Unleashed**
- **Arch:** RISC-V 64 (`qemu-system-riscv64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci`, network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **SiFive HiFive Unleashed**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** SiFive HiFive Unleashed → qemu-system-riscv64 -M sifive_u. SiFive U54 / HiFive Unleashed.


## Siemens SX1

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Siemens SX1**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Siemens SX1**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Siemens SX1 → qemu-system-arm -M sx1. Siemens SX1 smartphone.


## Siemens SX1 v1

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Siemens SX1 v1**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 128 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Siemens SX1 v1**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Siemens SX1 v1 → qemu-system-arm -M sx1-v1. Siemens SX1 (v1).


## Stellaris LM3S6965

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Stellaris LM3S6965**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 64 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Stellaris LM3S6965**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Stellaris LM3S6965 → qemu-system-arm -M lm3s6965evb. TI Stellaris LM3S6965EVB.


## Stellaris LM3S811

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Stellaris LM3S811**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 64 MB, disk 1 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Stellaris LM3S811**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Stellaris LM3S811 → qemu-system-arm -M lm3s811evb. TI Stellaris LM3S811EVB.


## Versatile Express A15

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Versatile Express A15**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Versatile Express A15**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Versatile Express A15 → qemu-system-arm -M vexpress-a15. ARM Versatile Express with Cortex-A15.


## Versatile Express A9

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Versatile Express A9**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Versatile Express A9**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Versatile Express A9 → qemu-system-arm -M vexpress-a9. ARM Versatile Express with Cortex-A9.


## Xilinx Virtex ML507

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Xilinx Virtex ML507**
- **Arch:** PowerPC 32 (`qemu-system-ppc`) · **Machine:** `virtex-ml507` · **CPU:** `g4`
- **Defaults:** RAM 256 MB, disk 4 GB, network `none`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Xilinx Virtex ML507**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Xilinx Virtex ML507 → qemu-system-ppc -M virtex-ml507. Xilinx Virtex ML507.


## Xilinx ZCU102

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Xilinx ZCU102**
- **Arch:** ARM64 (`qemu-system-aarch64`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 2048 MB, disk 16 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Xilinx ZCU102**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Xilinx ZCU102 → qemu-system-aarch64 -M xlnx-zcu102. ZynqMP ZCU102 evaluation kit.


## Xilinx Zynq A9

- **Profile to pick:** New VM Wizard → Consoles & Retro → **Xilinx Zynq A9**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **Xilinx Zynq A9**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** Xilinx Zynq A9 → qemu-system-arm -M xilinx-zynq-a9. Xilinx Zynq Platform Baseboard for Cortex-A9.


## i.MX25 PDK

- **Profile to pick:** New VM Wizard → Consoles & Retro → **i.MX25 PDK**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 256 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **i.MX25 PDK**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** i.MX25 PDK → qemu-system-arm -M imx25-pdk. Freescale i.MX25 Product Development Kit.


## i.MX6UL EVK

- **Profile to pick:** New VM Wizard → Consoles & Retro → **i.MX6UL EVK**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 512 MB, disk 4 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **i.MX6UL EVK**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** i.MX6UL EVK → qemu-system-arm -M mcimx6ul-evk. NXP i.MX6UL evaluation kit.


## i.MX7D Sabre

- **Profile to pick:** New VM Wizard → Consoles & Retro → **i.MX7D Sabre**
- **Arch:** ARM (32-bit) (`qemu-system-arm`) · **Machine:** `virt` · **CPU:** `max`
- **Defaults:** RAM 1024 MB, disk 8 GB, disk bus `virtio-blk-pci` (alternatives: `nvme`), network `virtio-net-pci`, sound `none`
- **Accelerator:** TCG
- **Firmware:** Machine default firmware
- **Profile flags:** `console_retro`

**Steps**

1. Get the install media (see top of page).
2. New VM Wizard → pick **i.MX7D Sabre**.
3. Attach the ISO / disk image as the CD-ROM or boot disk.
4. Check RAM/disk, then create the VM and Power On. Install as on real hardware.

**Known issues / notes:** i.MX7D Sabre → qemu-system-arm -M mcimx7d-sabre. NXP i.MX7D Sabre board.

