# WinDbg Preview 1.2612.1001 Download for Windows (x64)

![version](https://img.shields.io/badge/version-1.2612.1001-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-1_KB_manifest%3B_the_MSIX_bundle_it_points_to_is_1.15_GB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

**WinDbg Preview** is the modern Windows debugger: it opens crash dumps, attaches to live processes and kernels, and runs Time Travel Debugging recordings, with the same engine that powers the command-line debugger wrapped in a windowed interface.

<p align="center">
  <a href="https://github.com/wincisel/WinDbgPreview/releases/tag/1.2612.1001" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-WinDbg_Preview_1.2612.1001_%C2%B7_1_KB_manifest;_the_MSIX_bundle_it_points_to_is_1.15_GB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download WinDbg Preview">
  </a>
</p>

| | |
|---|---|
| **Version** | 1.2612.1001 (December 2026 build) |
| **OS** | Windows 11, Windows 10 1809+ (64-bit) |
| **License** | Free (Microsoft) |
| **Size** | 1 KB manifest; the MSIX bundle it points to is 1.15 GB |
| **SHA-256** | published in the release assets |

## Description

The package installs one application, `WinDbgX`, and with it the debugging engine, the JavaScript scripting host and the TTD recorder. Opening a `.dmp` file shows the faulting thread, the call stack and the loaded modules; `!analyze -v` turns that into a bug check description with the probable culprit.

Live debugging covers user-mode processes and kernel targets. Attach to a process by name or PID, or start one under the debugger, and the same command window accepts the full WinDbg command set. Kernel debugging works over a network connection, a USB cable or a virtual machine pipe, which is how drivers are tested without a second physical machine.

Time Travel Debugging records a process and lets you step backwards through it. Recordings are written as `.run` files and can be replayed on another machine, so a bug reproduced once can be examined for hours. TTD needs virtualization support and does not work on every CPU or inside every VM.

Symbols are the difference between a useful stack and a wall of addresses. The standard path is:

```
srv*C:\symbols*https://msdl.microsoft.com/download/symbols
```

Set it once under **File → Settings → Debugging settings**, and public Microsoft symbols resolve automatically; private symbols for your own binaries come from a local cache or a symbol server inside the network.

The Preview name is historical. Microsoft now ships the same app as **WinDbg** in the Store, and the version number tracks monthly engine builds. 1.2612.1001 is the December 2026 build; the installer manifest below always points at the current MSIX, so the version in the file name and the version in the app can drift by one build.

This page documents installation and use of a Microsoft product. WinDbg is developed and licensed by Microsoft; the release here carries the manifest and checksums, not a modified build.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10 1809 and newer |
| Architecture | x64, ARM64 |
| RAM | 4 GB for dump analysis; 8 GB for TTD recordings |
| Disk | 1.2 GB for the app, plus space for symbols and recordings |
| Rights | Administrator to install and to attach to system processes |
| Prerequisite | App Installer (winget) present; it ships with Windows 11 |

## Install

1. Download `windbg.appinstaller` from the release.
2. Open an elevated PowerShell window in the folder that holds the file.
3. Run `Add-AppxPackage -AppInstallerFile .\windbg.appinstaller`.
4. Windows fetches the MSIX bundle from Microsoft and installs it; the download is about 1.15 GB.
5. Start **WinDbg** from the Start menu. The first launch may ask to enable telemetry and update settings.

If the machine has winget, the same result comes from the package manager:

```powershell
winget install --id Microsoft.WinDbg --accept-package-agreements --accept-source-agreements
```

## Silent install

`Add-AppxPackage` runs without a wizard, so the command above is already unattended. For a fleet, wrap it in a script that downloads the manifest first:

```powershell
Invoke-WebRequest https://aka.ms/windbg/download -OutFile C:\Temp\windbg.appinstaller
Add-AppxPackage -AppInstallerFile C:\Temp\windbg.appinstaller
Get-AppxPackage Microsoft.WinDbg | Select-Object Name, Version
```

The last line confirms the install. There is no MSI and no `/quiet` switch to remember; the app installer handles updates when the app starts.

## Verify the download

```powershell
Get-FileHash .\windbg.appinstaller -Algorithm SHA256
Get-AppxPackage Microsoft.WinDbg | Select-Object Version, SignatureKind
```

The manifest is a few hundred bytes of XML; its hash must match `SHA256SUMS.txt`. The package itself is signed by Microsoft, and `SignatureKind` should read `Store`. A manifest that points at a host other than `windbg.download.prss.microsoft.com` has been altered and must not be used.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `Add-AppxPackage` fails with 0x80073CF3 | App Installer is outdated | Update **App Installer** from the Store or via winget |
| Install stops at 0x80073D02 | Another package operation is running | Close the Store, wait, retry |
| Stack shows only addresses | Symbols not configured | Set the `srv*` path and run `.reload /f` |
| Cannot attach to a process | Target runs elevated, debugger does not | Start WinDbg as administrator |
| TTD recording fails to start | Virtualization disabled or unsupported CPU | Enable VT-x/AMD-V, avoid nested VMs |
| Kernel connection drops | Wrong port or firewall | Check the netport set with `bcdedit /dbgsettings` |

## FAQ

**Is WinDbg Preview still supported?** The app is now published as WinDbg and updated monthly; the old Preview name survives in search and in some documentation.

**Does it need the Windows SDK?** No. The Store package is self-contained; the SDK adds command-line tools such as `cdb` and `kd`.

**Can I install it without the Store?** Yes. The app installer manifest pulls the signed MSIX directly from Microsoft, which is the usual route on managed machines.

**Where do recordings go?** TTD writes `.run` files to the folder you choose, and they can be large: a minute of a busy process can exceed a gigabyte.

Download the manifest, install it from an elevated PowerShell window, set the symbol path, and open the first dump.
