# Troubleshooting

## Crash reporting (1.6.0)
- When AQEMU crashes, it writes a **local** report. Nothing is uploaded.
  - **Windows:** a minidump in `%LOCALAPPDATA%\AQEMU\CrashDumps\`
  - **Linux:** a backtrace in `~/.local/share/AQEMU/crash/`
- The next launch can open that folder for you. You can also go to **Help → Open crash dumps folder**. A normal start never shows a crash dialog.
- `aqemu --test-crash` writes a test report on purpose.
- **Help → Copy setup for a GitHub issue** copies your version, host and QEMU path. Paste it into your issue.
- Please attach the dump or backtrace to your issue. Partner Center doesn't give the developer crash dumps, so yours are the only way bugs get fixed.

## Full dumps with WER LocalDumps (Windows, admin PowerShell)
```powershell
New-Item -Force -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\aqemu.exe" | Out-Null
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\aqemu.exe" -Name DumpFolder -Value "$env:LOCALAPPDATA\CrashDumps"
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\aqemu.exe" -Name DumpType -Type DWord -Value 2
Set-ItemProperty -Path "HKLM:\SOFTWARE\Microsoft\Windows\Windows Error Reporting\LocalDumps\aqemu.exe" -Name DumpCount -Type DWord -Value 10
```
`DumpType 2` gives a full dump and `1` gives a minidump. This doesn't catch a crash inside `qemu-system-*.exe`. If the guest process is what died, add the same key for that executable's name.

## Known crash: Qt5Widgets.dll ACCESS_VIOLATION (#95)
Store crash reports show `c0000005` in `Qt5Widgets.dll`. It's tracked in [issue #95](https://github.com/chronic8000/aqemu/issues/95) (open). Frames inside Qt5Widgets stay unresolved, because the MSYS2 Qt build ships no PDB. A dump plus the steps you took helps a lot.

## Common guest problems
- **Windows 95/98/ME hangs at the splash screen:** these guests need TCG, which AQEMU forces.
- **Slow ARM guest on an Intel/AMD PC:** that's expected, since it runs under TCG. On Windows on Arm, check you have 24H2 build 26100.3915 or later so ARM64 WHPX can work.
- **WHPX not available:** turn on the *Windows Hypervisor Platform* Windows feature.
- **A UEFI VM won't start:** it needs both a CODE and a VARS firmware file.
- **Solaris 11.4 looks stuck at 99%:** it's usually still installing. Watch the disk image grow.
- **iOS screen is black:** apply the filesystem patches ([[iOS (Inferno)]]).

## Filing issues
Go to https://github.com/chronic8000/aqemu/issues. Include the host OS and CPU, the guest OS, the profile, the AQEMU version, logs, and any crash dump.
