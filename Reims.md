# Reims (macOS vGPU acceleration)

> **Status: experimental, not a supported Store feature.** Reims is tracked in [issue #42](https://github.com/chronic8000/aqemu/issues/42) (open). Until that issue closes, don't count on Reims working in the Microsoft Store build.

## What it is
AQEMU integrates steelbrain's `qemu-reims-vgpu`. With it, Intel macOS guests can use macOS's built-in `AppleParavirtGPU.kext`, and the host translates Metal to Vulkan. No kexts in the guest need modifying.

## Requirements and limits (from the README)
- Real acceleration needs the **Linux** binary `qemu-system-reims3d` running **under WSL**, with KVM and a working Vulkan/GL stack. You build or install it inside your WSL distro, usually at `/usr/local/bin/qemu-system-reims3d`.
- The Windows `qemu-system-reimsvgpu.exe` helper is **not** a complete Reims build, because it lacks `reims-vgpu-pci`. So AQEMU always launches Reims VMs through WSL.
- Early boot (OpenCore and text) shows in the embedded VNC view. The separate QEMU SDL/GTK window is **not supported** for Reims on WSL.
- The WSLg host window (`REIMS_VGPU_WINDOW=1`) is off by default, because Mesa Dozen on WSLg with NVIDIA can segfault.
- The GPU path through WSLg Vulkan is aimed at AMD and NVIDIA.

## Profile
**New VM Wizard → Apple → macOS x86_64 vGPU (Reims)** sets q35, OpenCore and the OVMF_CODE_4M Intel macOS fields, `reims-vgpu-pci`, and Launch via WSL.

macOS media: use an installer you got from Apple on Apple hardware you own. See the "Mac OS X Intel" and "macOS" sections in [[Apple and NeXT|Apple-and-NeXT]].

If you test it, post your results on issue #42.
