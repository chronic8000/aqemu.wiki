> **Docs v1** · last updated 31 October 2026 · [Read this page on the website](https://chronic8000.github.io/aqemu/docs/host-windows-arm64.html) · [Get AQEMU on the Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) (£12.99, 7-day trial)

This page is for ARM64 Windows PCs, such as Snapdragon laptops. AQEMU has a native ARM64 build, so it doesn't run under x64 emulation.

---

## Get AQEMU

**Recommended:** [AQEMU on the Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=docs) (£12.99, 7-day trial). See [Install from the Microsoft Store](Install-from-the-Microsoft-Store).

**From source:** `scripts/build_aqemu_woa.ps1` builds native ARM64 AQEMU in the **MSYS2 CLANGARM64** environment (same switches as the x64 script: `-InstallDeps`, `-SkipSpice`, `-BuildMsix`). QEMU for ARM64 Windows is built with `scripts/build_qemu_win_arm64.ps1`.

## Turn on WHPX

Same as on x64: enable **Hyper-V**, **Virtual Machine Platform** and **Windows Hypervisor Platform** in Windows Features, restart, then check **Help → Diagnostics → WHPX health…**.

## Which guests are fast?

| Guest | Accelerator |
| --- | --- |
| **ARM64** guests (Windows 11 ARM, Ubuntu ARM64, Debian ARM64…) | **WHPX** (fast) |
| 32-bit ARM guests (`qemu-system-arm`) | **TCG**. AQEMU treats the `arm` binary as TCG only. |
| **x86 / x86_64** guests (normal Windows, DOS, x86 Linux…) | **TCG** only (emulated, slow) |

- For ARM64 guests under WHPX, AQEMU uses the CPU model `max`. Under TCG it uses `max,pauth-impdef=on`.
- AQEMU's "WoA x86 via TCG" lab profile says it plainly: "Windows on ARM runs this x86 guest with TCG. WHPX is not offered."

**Tip:** on an ARM laptop, pick the **ARM64** version of your guest OS whenever one exists.

## Windows 11 ARM

The **Machine** tab has a **Windows 11 ARM** panel with three modes:

| Mode | What it does |
| --- | --- |
| **Install Windows** | ramfb only, USB installer ISO, CD boots first |
| **First boot** | virtio-gpu only, no installer ISO, boots from disk, `cache=none` |
| **Normal** | daily use: virtio-gpu only, no installer ISO, boots from disk |

There's also an **OOBE / UCPD…** helper. The full walkthrough is in [Windows 11 and Legacy Windows](Windows-11-and-Legacy-Windows#1-windows-11-on-arm).

## Things that differ on Windows on ARM

- **Audio:** AQEMU's tooltip says: "Windows ARM has no safe speaker driver in this QEMU, so the card stays quiet instead of failing the launch." Expect no guest sound.
- **Shared folders** need a Linux host; use **Paste files** instead ([File transfer](File-Transfer-and-Shared-Folders)).
- **KVM through WSL** works the same way as on x64 if your WSL setup provides `/dev/kvm`. See [Windows x64](Host-Windows-x64#optional-kvm-through-wsl).

---

Other hosts: [Windows x64](Host-Windows-x64) · [Linux x64](Host-Linux-x64) · [Linux ARM64](Host-Linux-ARM64) · [Documentation Hub](Documentation)


---

*This page mirrors [`docs/guides/hosts/windows-arm64.md`](https://github.com/chronic8000/aqemu/blob/master/docs/guides/hosts/windows-arm64.md) and is re-synced from the repo, so edits made here can be overwritten. To change it for good, open a pull request or an [issue](https://github.com/chronic8000/aqemu/issues).*  
[Website version](https://chronic8000.github.io/aqemu/docs/host-windows-arm64.html) · [Microsoft Store](https://apps.microsoft.com/detail/9P0HGKHQ9W19?cid=ghwiki) · [Source on GitHub](https://github.com/chronic8000/aqemu)
