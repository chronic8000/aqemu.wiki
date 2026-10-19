# iOS (Inferno)

AQEMU runs **iOS 14** in a window on Windows 11, using the ChefKiss **Inferno** QEMU fork (`qemu-system-applesoc`). AQEMU supplies the GUI, the restore flow, filesystem patches, hardware buttons and guest internet.

## What works (from the README)
- **Tested: iOS 14**, through Setup ("Welcome to iPhone") and SpringBoard, on machine **`t8030`** (A13 / iPhone 11). There is also a **`s8000`** preset.
- It runs under **TCG on x86 Windows via WSL**. It works, but it's nowhere near iPhone speed.
- The session toolbar has Home, Side, Vol and SOS buttons.
- Guest internet works through reverse-tether from the companion, not the Network NIC tab.

## What doesn't (yet)
- **Newer iOS versions are on the roadmap**, and depend on Inferno's SoC support. Only iOS 14 has been tested.
- Don't swipe up from the bottom. Inferno's touch input ignores Home and App Switcher swipes ([ChefKiss #53](https://github.com/ChefKissInc/Inferno/issues/53)). Use the toolbar's Home button.
- If you skip the filesystem patches after restore, the screen stays black.
- **macOS Apple Silicon (ARM64)** uses the same Inferno binary. Don't expect M1/`t8101` unless your `qemu-system-applesoc -machine help` lists it.

## You supply
AQEMU does **not** ship IPSW files, kernels, DeviceTrees, SHSH/`ticket.shsh2`, or any Apple OS image. Get the IPSW yourself, from Apple's own update servers, for a device you own.

## Steps
1. **New VM Wizard → Apple → iOS (ARM64)**. That sets up Inferno `t8030`, 4 vCPUs and at least 4 GB RAM.
2. Fill in the kernel, DeviceTree, trustcache, ticket, SEP and restore ramdisk. **File → iOS Firmware Tool** unpacks the IPSW, forges tickets and packs the SEP (`img4`) and DeviceTree (`pyimg4`).
3. Set the USB remote to `127.0.0.1:8030`. Then **File → Apple SoC Restore**: start the companion, Power On iOS, and restore the IPSW.
4. **File → Apply iOS filesystem patches…** on the guest `root` disk (not the companion). Then Power On.
5. Toolbar **Net** → **Enable guest internet**.

The full walkthrough is in the repo at [`extras/Inferno/iOS_Installation.md`](https://github.com/chronic8000/aqemu/blob/master/extras/Inferno/iOS_Installation.md).
