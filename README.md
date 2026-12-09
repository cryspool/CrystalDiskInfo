# CrystalDiskInfo 9.9.5 Download for Windows 11 (x64)

![version](https://img.shields.io/badge/version-9.9.5-00C853) ![platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D4) ![installer](https://img.shields.io/badge/installer-6.2_MB-informational) ![SHA-256](https://img.shields.io/badge/SHA--256-published-00a86b)

## Overview

CrystalDiskInfo reads S.M.A.R.T. data from hard drives and SSDs and shows drive health, temperature and the attributes behind a warning.

<p align="center">
  <a href="https://crystalmark.info/en/software/crystaldiskinfo/" rel="nofollow">
    <img src="https://img.shields.io/badge/DOWNLOAD-CrystalDiskInfo_9.9.5_%C2%B7_6.2_MB-00C853?style=for-the-badge&logo=windows&logoColor=white" alt="Download CrystalDiskInfo">
  </a>
</p>

| | |
|---|---|
| **Version** | 9.9.5 |
| **OS** | Windows 11, Windows 10, Windows 8.1, Windows 7 |
| **License** | MIT |
| **Size** | 6.2 MB |
| **SHA-256** | published in the release assets (`SHA256SUMS.txt`) |

## Key Features

The program queries the drive controller for S.M.A.R.T. attributes and turns them into a status line: Good, Caution or Bad. Each drive gets a card with temperature, health percentage, interface, firmware and the raw attribute table.

Attributes that matter most are 05 (reallocated sectors), C5 (pending sectors) and C6 (uncorrectable sectors). A non-zero raw value there means the drive has already remapped or lost data. CrystalDiskInfo flags those drives in yellow or red and can raise a desktop alert or send mail when a threshold is crossed.

Beyond the summary, the app graphs temperature and health over time, controls AAM/APM settings, and shows NVMe wear indicators where the drive exposes them. USB enclosures work when the bridge passes S.M.A.R.T. through; many cheap ones do not.

The standard build carries no ads and no voice module. The project also ships themed variants with extra components; the plain `CrystalDiskInfo9_9_5.exe` is the one to use on a work machine. A portable ZIP is available for machines where nothing should be installed.

The health percentage is a summary, not a measurement. It is derived from manufacturer thresholds and the current attribute set, so two drives with the same number can behave differently. A drive that reports 90% and has zero pending sectors is in better shape than one at 98% with a growing reallocated count. Read the attributes first, the percentage second.

Alerts are the part worth configuring on a fleet. Function → Alert Settings sets a temperature limit and a health threshold, and the app can write to the Windows event log, show a tray balloon or send mail through SMTP. That turns the utility from something a user opens once into a background monitor.

## Works with

| | |
|---|---|
| OS | Windows 11, Windows 10, Windows 8.1, Windows 7 (32- and 64-bit) |
| Drives | SATA, NVMe, USB-attached HDD/SSD, Intel RAID members |
| Disk | ~30 MB installed |
| Rights | Administrator for NVMe and RAID attributes |
| Network | None; the app works offline |
| Extras | Mail alert needs .NET Framework 4.8 or newer |

## Install

1. Run `CrystalDiskInfo9_9_5.exe`.
2. Accept the licence and choose the install folder.
3. Select whether to start with Windows and whether to create a desktop shortcut.
4. Finish the wizard; the main window opens with every detected drive listed.

The first screen may show a warning about an unsupported USB bridge. That is not an error in the app: the enclosure does not forward the SMART command set.

## Silent install

The installer is Inno Setup, so the standard switches work:

```cmd
CrystalDiskInfo9_9_5.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART
```

For a portable rollout, unpack `CrystalDiskInfo9_9_5.zip` and run `DiskInfo64.exe` from the target folder. The portable build stores settings in `DiskInfo.ini` next to the executable, which makes it easy to preconfigure alerts and copy the folder to a fleet share.

Uninstall silently with `unins000.exe /VERYSILENT`.

## Verify the download

Compare the installer against the published checksum:

```powershell
Get-FileHash .\CrystalDiskInfo9_9_5.exe -Algorithm SHA256
Get-Content .\SHA256SUMS.txt
```

The values must match. SmartScreen may warn about low download reputation on a fresh release; the hash and the file name are the reliable checks, not the warning.

## Troubleshooting

**A USB drive shows no temperature or health.** The bridge chip does not pass S.M.A.R.T. Try the drive on a direct SATA port or in a different enclosure.

**NVMe attributes are missing.** Run the app as administrator. Some drives expose wear data only through manufacturer-specific commands that the app cannot read.

**Status turned yellow after a reboot.** Check attributes 05, C5 and C6. A single pending sector can clear after a rewrite; a growing reallocated count does not.

**Alerts never appear.** Open Function → Alert Settings and confirm the threshold and the notification method. Mail alerts need a working SMTP profile.

**The wrong drive is monitored.** Use Function → Advanced Features to hide unused drives, or set per-drive alert rules.

## FAQ

**Is CrystalDiskInfo free?** Yes. The source is MIT-licensed and the installer is free for personal and commercial use.

**Does it run without installation?** Yes, the ZIP build is portable and keeps its settings in an INI file.

**Can it predict a drive failure?** No. It reports current S.M.A.R.T. values and warns on known failure indicators; it does not forecast remaining life.

**Which file should I download?** The plain `CrystalDiskInfo9_9_5.exe`, not the themed variants that bundle extra components.

Run the installer, open the drive list, and the status line answers whether the disk is worth keeping.
