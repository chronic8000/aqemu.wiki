# Supported Operating Systems

AQEMU 1.6.0 ships **233 wizard entries** (230 profiles in `resources/wizard_trees.json` plus 3 special-engine entries: iOS (ARM64), macOS Apple Silicon (ARM64), macOS x86_64 vGPU (Reims)). If QEMU can boot something not listed, the generic "Other" profile is a starting point.

Accelerator column: WHPX = Windows Hypervisor Platform, KVM = Linux, TCG = software emulation (always available).

| OS / profile | Version / variant | Arch | Guide | Accelerator |
|---|---|---|---|---|
| PowerNV | — | PowerPC 64 | [Lab profiles](Lab-Profiles#powernv) | TCG |
| s390x Debian | — | s390x | [Lab profiles](Lab-Profiles#s390x-debian) | TCG |
| RISC-V virt lab | — | RISC-V 64 | [Lab profiles](Lab-Profiles#risc-v-virt-lab) | TCG |
| LoongArch virt lab | — | LoongArch | [Lab profiles](Lab-Profiles#loongarch-virt-lab) | TCG |
| WoA native Linux | — | ARM64 | [Lab profiles](Lab-Profiles#woa-native-linux) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| WoA x86 via TCG | — | x86-64 | [Lab profiles](Lab-Profiles#woa-x86-via-tcg) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Original Xbox | — | x86 | [Lab profiles](Lab-Profiles#original-xbox) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Android (AOSP Emulator) | AOSP Emulator | x86-64 | [Lab profiles](Lab-Profiles#android-aosp-emulator) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| macOS (OpenCore) | OpenCore | x86-64 | [Lab profiles](Lab-Profiles#macos-opencore) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Nitro Enclave | — | x86-64 | [Lab profiles](Lab-Profiles#nitro-enclave) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| SEV-SNP Guest | — | x86-64 | [Lab profiles](Lab-Profiles#sev-snp-guest) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| TDX Guest | — | x86-64 | [Lab profiles](Lab-Profiles#tdx-guest) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Darwin research shell | — | ARM64 | [Lab profiles](Lab-Profiles#darwin-research-shell) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Darwin | — | x86-64 | [Apple](Apple-and-NeXT#darwin) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| iOS (ARM64) | ARM64 | aarch64 (Inferno applesoc) | [Apple](Apple-and-NeXT#ios-arm64) | TCG (WSL) |
| iPhone IPSW Restore Companion | — | x86-64 | [Apple](Apple-and-NeXT#iphone-ipsw-restore-companion) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Mac OS 6 | — | m68k | [Apple](Apple-and-NeXT#mac-os-6) | TCG |
| Mac OS 7 | — | PowerPC 32 | [Apple](Apple-and-NeXT#mac-os-7) | TCG |
| Mac OS 8 | — | PowerPC 32 | [Apple](Apple-and-NeXT#mac-os-8) | TCG |
| Mac OS 9 | — | PowerPC 32 | [Apple](Apple-and-NeXT#mac-os-9) | TCG |
| Mac OS X Intel | — | x86-64 | [Apple](Apple-and-NeXT#mac-os-x-intel) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Mac OS X PPC | — | PowerPC 32 | [Apple](Apple-and-NeXT#mac-os-x-ppc) | TCG |
| macOS | — | x86-64 | [Apple](Apple-and-NeXT#macos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| macOS Apple Silicon (ARM64) | ARM64 | aarch64 (Inferno applesoc) | [Apple](Apple-and-NeXT#macos-apple-silicon-arm64) | TCG (WSL) |
| macOS x86_64 vGPU (Reims) | Reims | x86-64 (Reims, WSL) | [Apple](Apple-and-NeXT#macos-x8664-vgpu-reims) | KVM via WSL |
| NeXTSTEP | — | m68k | [Apple](Apple-and-NeXT#nextstep) | TCG |
| OPENSTEP | — | x86 | [Apple](Apple-and-NeXT#openstep) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| DragonFly BSD | — | x86-64 | [BSD](BSD#dragonfly-bsd) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| FreeBSD (32-bit) | 32-bit | x86 | [BSD](BSD#freebsd-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| FreeBSD (64-bit) | 64-bit | x86-64 | [BSD](BSD#freebsd-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| GhostBSD | — | x86-64 | [BSD](BSD#ghostbsd) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| NetBSD (32-bit) | 32-bit | x86 | [BSD](BSD#netbsd-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| NetBSD (64-bit) | 64-bit | x86-64 | [BSD](BSD#netbsd-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OpenBSD (32-bit) | 32-bit | x86 | [BSD](BSD#openbsd-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OpenBSD (64-bit) | 64-bit | x86-64 | [BSD](BSD#openbsd-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| TrueNAS CORE | — | x86-64 | [BSD](BSD#truenas-core) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OpenVMS | — | Alpha | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#openvms) | TCG |
| Tru64 UNIX | — | Alpha | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#tru64-unix) | TCG |
| HP-UX | — | PA-RISC | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#hp-ux) | TCG |
| AIX | — | PowerPC 64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#aix) | TCG |
| ArcaOS | — | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#arcaos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| eComStation | — | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#ecomstation) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Linux on IBM Z | — | s390x | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#linux-on-ibm-z) | TCG |
| OS/2 | — | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#os2) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OpenServer | — | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#openserver) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| UnixWare | — | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#unixware) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| IRIX 5.x | — | MIPS64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#irix-5x) | TCG |
| IRIX 6.x | — | MIPS64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#irix-6x) | TCG |
| illumos | — | x86-64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#illumos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OmniOS | — | x86-64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#omnios) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| OpenSolaris | — | x86-64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#opensolaris) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Solaris SPARC | — | SPARC64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#solaris-sparc) | TCG |
| Solaris x86 | — | x86-64 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#solaris-x86) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Solaris x86 (32-bit) | 32-bit | x86 | [Commercial UNIX, VMS and IBM](Commercial-UNIX-and-Mainframe#solaris-x86-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| AlmaLinux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#almalinux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Alpine Linux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#alpine-linux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Arch Linux ARM (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#arch-linux-arm-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| CentOS Stream (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#centos-stream-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Debian (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#debian-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Fedora (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#fedora-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Generic Linux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#generic-linux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Gentoo (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#gentoo-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Kali Linux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#kali-linux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| NixOS (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#nixos-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| openSUSE (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#opensuse-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Pop!_OS (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#popos-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Raspberry Pi OS (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#raspberry-pi-os-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Rocky Linux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#rocky-linux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| TrueNAS SCALE (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#truenas-scale-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Ubuntu (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#ubuntu-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Void Linux (ARM64) | ARM64 | ARM64 | [Linux on ARM64](Linux-ARM64#void-linux-arm64) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| AlmaLinux | — | x86-64 | [Linux on x86-64](Linux-x86-64#almalinux) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Alpine Linux (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#alpine-linux-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Arch Linux (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#arch-linux-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| CentOS Stream | — | x86-64 | [Linux on x86-64](Linux-x86-64#centos-stream) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Debian (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#debian-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| elementary OS | — | x86-64 | [Linux on x86-64](Linux-x86-64#elementary-os) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Fedora (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#fedora-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Generic Linux (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#generic-linux-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Gentoo | — | x86-64 | [Linux on x86-64](Linux-x86-64#gentoo) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Kali Linux | — | x86-64 | [Linux on x86-64](Linux-x86-64#kali-linux) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Linux Mint (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#linux-mint-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| NixOS | — | x86-64 | [Linux on x86-64](Linux-x86-64#nixos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| openSUSE (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#opensuse-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Pop!_OS | — | x86-64 | [Linux on x86-64](Linux-x86-64#popos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| RHEL | — | x86-64 | [Linux on x86-64](Linux-x86-64#rhel) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Rocky Linux | — | x86-64 | [Linux on x86-64](Linux-x86-64#rocky-linux) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Slackware | — | x86-64 | [Linux on x86-64](Linux-x86-64#slackware) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| SUSE Linux | — | x86-64 | [Linux on x86-64](Linux-x86-64#suse-linux) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Tiny Core Linux (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#tiny-core-linux-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| TrueNAS SCALE | — | x86-64 | [Linux on x86-64](Linux-x86-64#truenas-scale) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Ubuntu (64-bit) | 64-bit | x86-64 | [Linux on x86-64](Linux-x86-64#ubuntu-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| IPSW Restore Companion (Ubuntu) | Ubuntu | x86-64 | [Linux on x86-64](Linux-x86-64#ipsw-restore-companion-ubuntu) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Void Linux | — | x86-64 | [Linux on x86-64](Linux-x86-64#void-linux) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Alpine Linux (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#alpine-linux-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Arch Linux (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#arch-linux-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Debian (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#debian-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Fedora (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#fedora-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Generic Linux (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#generic-linux-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Linux Mint (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#linux-mint-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| openSUSE (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#opensuse-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Tiny Core Linux (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#tiny-core-linux-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Ubuntu (32-bit) | 32-bit | x86 | [Linux on 32-bit x86](Linux-x86-32#ubuntu-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| DR-DOS | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#dr-dos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| FreeDOS | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#freedos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| MS-DOS | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#ms-dos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| PC DOS | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#pc-dos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 1.x | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-1x) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 2.x | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-2x) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 3.x | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-3x) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 95 | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-95) | TCG (forced; WHPX hangs Win9x) |
| Windows 98 | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-98) | TCG (forced; WHPX hangs Win9x) |
| Windows ME | — | x86 | [DOS, Windows 1.x–3.x and Windows 9x](DOS-and-Early-Windows#windows-me) | TCG (forced; WHPX hangs Win9x) |
| Windows NT 3.x | — | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-nt-3x) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows NT 4.0 | — | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-nt-40) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 2000 | — | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-2000) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows XP (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-xp-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows XP (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-xp-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Vista (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-vista-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Vista (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-vista-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 7 (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-7-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 7 (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-7-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 8 (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-8-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 8 (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-8-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 8.1 (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-81-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 8.1 (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-81-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 10 (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-10-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 10 (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-10-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows 11 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-11) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2000 | — | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2000) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2003 | — | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2003) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2008 (32-bit) | 32-bit | x86 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2008-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2008 (64-bit) | 64-bit | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2008-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2012 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2012) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2016 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2016) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2019 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2019) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2022 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2022) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Windows Server 2025 | — | x86-64 | [Windows NT, 2000, XP and later](Windows-NT-and-Later#windows-server-2025) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| 9front | — | x86-64 | [Other operating systems](Other-Operating-Systems#9front) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| AmigaOS | — | PowerPC 32 | [Other operating systems](Other-Operating-Systems#amigaos) | TCG |
| Android | — | ARM64 | [Other operating systems](Other-Operating-Systems#android) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| BeOS | — | x86 | [Other operating systems](Other-Operating-Systems#beos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Chrome OS Flex | — | x86-64 | [Other operating systems](Other-Operating-Systems#chrome-os-flex) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| ChromeOS | — | x86-64 | [Other operating systems](Other-Operating-Systems#chromeos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Fuchsia | — | x86-64 | [Other operating systems](Other-Operating-Systems#fuchsia) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Haiku (32-bit) | 32-bit | x86 | [Other operating systems](Other-Operating-Systems#haiku-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Haiku (64-bit) | 64-bit | x86-64 | [Other operating systems](Other-Operating-Systems#haiku-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| KolibriOS | — | x86 | [Other operating systems](Other-Operating-Systems#kolibrios) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| MenuetOS | — | x86-64 | [Other operating systems](Other-Operating-Systems#menuetos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Minix | — | x86 | [Other operating systems](Other-Operating-Systems#minix) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| MorphOS | — | PowerPC 32 | [Other operating systems](Other-Operating-Systems#morphos) | TCG |
| Other | — | Host arch | [Other operating systems](Other-Operating-Systems#other) | Native accelerator for host arch |
| Plan 9 | — | x86-64 | [Other operating systems](Other-Operating-Systems#plan-9) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| QNX | — | x86-64 | [Other operating systems](Other-Operating-Systems#qnx) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| ReactOS (32-bit) | 32-bit | x86 | [Other operating systems](Other-Operating-Systems#reactos-32-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| ReactOS (64-bit) | 64-bit | x86-64 | [Other operating systems](Other-Operating-Systems#reactos-64-bit) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Redox OS | — | x86-64 | [Other operating systems](Other-Operating-Systems#redox-os) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| RISC OS | — | ARM (32-bit) | [Other operating systems](Other-Operating-Systems#risc-os) | TCG |
| SerenityOS | — | x86-64 | [Other operating systems](Other-Operating-Systems#serenityos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| SteamOS | — | x86-64 | [Other operating systems](Other-Operating-Systems#steamos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| TempleOS | — | x86 | [Other operating systems](Other-Operating-Systems#templeos) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| TrueNAS lab | — | x86-64 | [TrueNAS and storage appliances](TrueNAS-and-Storage#truenas-lab) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Folder-backed disks | — | x86-64 | [TrueNAS and storage appliances](TrueNAS-and-Storage#folder-backed-disks) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| Storage network | — | x86-64 | [TrueNAS and storage appliances](TrueNAS-and-Storage#storage-network) | WHPX (Windows x64) / KVM (Linux x86); TCG otherwise |
| 440 Bamboo | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#440-bamboo) | TCG |
| ARM Integrator/CP | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#arm-integratorcp) | TCG |
| ARM Versatile AB | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#arm-versatile-ab) | TCG |
| ARM Versatile PB | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#arm-versatile-pb) | TCG |
| ARM Virt (generic) | generic | ARM64 | [Consoles and retro machines](Consoles-and-Retro#arm-virt-generic) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| AmigaOne | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#amigaone) | TCG |
| Arduino Duemilanove | — | AVR | [Consoles and retro machines](Consoles-and-Retro#arduino-duemilanove) | TCG |
| Arduino Mega | — | AVR | [Consoles and retro machines](Consoles-and-Retro#arduino-mega) | TCG |
| Arduino Uno | — | AVR | [Consoles and retro machines](Consoles-and-Retro#arduino-uno) | TCG |
| B-L475E-IOT01A | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#b-l475e-iot01a) | TCG |
| BBC micro:bit | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#bbc-microbit) | TCG |
| Cubieboard | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#cubieboard) | TCG |
| Freescale Sabre Lite | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#freescale-sabre-lite) | TCG |
| IBM Power Series 6050/6070 | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#ibm-power-series-60506070) | TCG |
| Kyoto Microcomputer KZM-ARM11 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#kyoto-microcomputer-kzm-arm11) | TCG |
| Loongson-3 Virt | — | MIPS64EL | [Consoles and retro machines](Consoles-and-Retro#loongson-3-virt) | TCG |
| MIPS Boston | — | MIPS64EL | [Consoles and retro machines](Consoles-and-Retro#mips-boston) | TCG |
| MIPS Magnum | — | MIPS64 | [Consoles and retro machines](Consoles-and-Retro#mips-magnum) | TCG |
| MIPS Malta | — | MIPS64EL | [Consoles and retro machines](Consoles-and-Retro#mips-malta) | TCG |
| MIPS Pica 61 | — | MIPS64 | [Consoles and retro machines](Consoles-and-Retro#mips-pica-61) | TCG |
| MPC8544DS | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#mpc8544ds) | TCG |
| MPS2 AN385 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#mps2-an385) | TCG |
| MPS2 AN505 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#mps2-an505) | TCG |
| MPS2 AN521 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#mps2-an521) | TCG |
| MPS3 AN524 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#mps3-an524) | TCG |
| MPS3 AN547 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#mps3-an547) | TCG |
| Macintosh Quadra 800 | — | m68k | [Consoles and retro machines](Consoles-and-Retro#macintosh-quadra-800) | TCG |
| NeXT Cube | — | m68k | [Consoles and retro machines](Consoles-and-Retro#next-cube) | TCG |
| Netduino 2 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#netduino-2) | TCG |
| Netduino Plus 2 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#netduino-plus-2) | TCG |
| Olimex STM32-H405 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#olimex-stm32-h405) | TCG |
| OpenTitan | — | RISC-V 32 | [Consoles and retro machines](Consoles-and-Retro#opentitan) | TCG |
| Orange Pi PC | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#orange-pi-pc) | TCG |
| Pegasos I | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#pegasos-i) | TCG |
| Pegasos II | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#pegasos-ii) | TCG |
| Petalogix ML605 | — | MicroBlaze | [Consoles and retro machines](Consoles-and-Retro#petalogix-ml605) | TCG |
| PowerMac G3 Beige | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#powermac-g3-beige) | TCG |
| PowerMac Mac99 | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#powermac-mac99) | TCG |
| PowerPC e500 | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#powerpc-e500) | TCG |
| RISC-V Spike | — | RISC-V 64 | [Consoles and retro machines](Consoles-and-Retro#risc-v-spike) | TCG |
| Raspberry Pi 1 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-1) | TCG |
| Raspberry Pi 2 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-2) | TCG |
| Raspberry Pi 3 | — | ARM64 | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-3) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Raspberry Pi 3A+ | — | ARM64 | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-3a) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Raspberry Pi 4 | — | ARM64 | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-4) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Raspberry Pi Zero | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#raspberry-pi-zero) | TCG |
| RealView EB | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#realview-eb) | TCG |
| RealView EB MPCore | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#realview-eb-mpcore) | TCG |
| RealView PB-A8 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#realview-pb-a8) | TCG |
| RealView PBX-A9 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#realview-pbx-a9) | TCG |
| Renesas R2D | — | SH4 | [Consoles and retro machines](Consoles-and-Retro#renesas-r2d) | TCG |
| SBSA Reference | — | ARM64 | [Consoles and retro machines](Consoles-and-Retro#sbsa-reference) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| STM32VLDISCOVERY | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#stm32vldiscovery) | TCG |
| Sam460ex | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#sam460ex) | TCG |
| Sharp Zaurus SL-5500 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#sharp-zaurus-sl-5500) | TCG |
| SiFive E31 | — | RISC-V 32 | [Consoles and retro machines](Consoles-and-Retro#sifive-e31) | TCG |
| SiFive HiFive Unleashed | — | RISC-V 64 | [Consoles and retro machines](Consoles-and-Retro#sifive-hifive-unleashed) | TCG |
| Siemens SX1 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#siemens-sx1) | TCG |
| Siemens SX1 v1 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#siemens-sx1-v1) | TCG |
| Stellaris LM3S6965 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#stellaris-lm3s6965) | TCG |
| Stellaris LM3S811 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#stellaris-lm3s811) | TCG |
| Versatile Express A15 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#versatile-express-a15) | TCG |
| Versatile Express A9 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#versatile-express-a9) | TCG |
| Xilinx Virtex ML507 | — | PowerPC 32 | [Consoles and retro machines](Consoles-and-Retro#xilinx-virtex-ml507) | TCG |
| Xilinx ZCU102 | — | ARM64 | [Consoles and retro machines](Consoles-and-Retro#xilinx-zcu102) | WHPX on Windows ARM64 (24H2 26100.3915+) / KVM on ARM64 Linux; TCG otherwise |
| Xilinx Zynq A9 | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#xilinx-zynq-a9) | TCG |
| i.MX25 PDK | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#imx25-pdk) | TCG |
| i.MX6UL EVK | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#imx6ul-evk) | TCG |
| i.MX7D Sabre | — | ARM (32-bit) | [Consoles and retro machines](Consoles-and-Retro#imx7d-sabre) | TCG |

**Total rows: 233**