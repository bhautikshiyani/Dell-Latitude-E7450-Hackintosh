# Dell Latitude E7450 Hackintosh

[![OpenCore Version](https://img.shields.io/badge/OpenCore-1.0.5-green.svg)](https://github.com/acidanthera/OpenCorePkg)
[![GitHub release](https://img.shields.io/github/tag/YourUserName/Dell-E7450-Hackintosh.svg)](https://github.com/YourUserName/Dell-E7450-Hackintosh/releases/)
[![GitHub issues](https://img.shields.io/github/issues/YourUserName/Dell-E7450-Hackintosh.svg)](https://github.com/YourUserName/Dell-E7450-Hackintosh/issues/)

### EFI and fixes for Dell Latitude E7450 on macOS Sequoia (and older versions)

This repository contains an **OpenCore EFI** configuration for the Dell Latitude **E7450** with Broadwell CPU.
It has been tested and confirmed working on macOS **15.0 Sequoia**, with support back to Monterey and Ventura using the appropriate patches.

---

## Tested Hardware

| Model    | Latitude E7450                                                                       |
| -------- | ------------------------------------------------------------------------------------ |
| CPU      | Intel Core i7-5500U (Broadwell, 2C/4T)                                               |
| GPU      | Intel HD Graphics 5500                                                               |
| RAM      | 16GB DDR3L 1600MHz                                                                   |
| Storage  | Compatible SATA / mSATA SSD                                                          |
| WiFi     | Intel Dual Band Wireless-AC 7265 (replace with Broadcom for full Continuity support) |
| Display  | 14" FHD (1920×1080) non-touch                                                        |
| Software | macOS Sequoia 15.0 (tested)                                                          |

---

## What Works

* CPU power management
* Battery status
* Audio (AppleALC)
* Sleep / Wake
* USB ports (with custom mapping)
* Trackpad & keyboard (VoodooPS2 / ALPS support)
* Ethernet
* Bluetooth (with IntelBluetoothFirmware; limited on sleep)
* HDMI out

---

## Known Issues / Notes

* **GPU acceleration**:
  Broadwell iGPU support was dropped in Ventura and newer. Use **OpenCore Legacy Patcher** for root patches to restore graphics acceleration.

* **Intel WiFi / Bluetooth**:
  Included EFI ships with *AirportItlwm* disabled by default for stability. Enable manually in `config.plist` if needed. For full macOS Continuity (AirDrop, Handoff, Sidecar), replace with a Broadcom card.

* **Display glitches**:
  On some units, enabling **Legacy Option ROMs** in BIOS fixes horizontal screen tearing. Alternatively, patch EDID or enable HIDPI.

---

## Installation

1. Download the latest release from the [Releases page](https://github.com/YourUserName/Dell-E7450-Hackintosh/releases).
2. Mount your EFI partition.
3. Copy the `EFI` folder from the release into the EFI partition.
4. Boot macOS installer or system with OpenCore.

For fresh installs:

* On macOS: use `createinstallmedia` to make a USB installer.
* On Windows: use `macrecovery.py` from [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg/releases/).

After installation, copy the EFI folder to the system drive’s EFI partition.

---

## GPU Acceleration on Ventura and Newer

Since Apple dropped support for Broadwell GPUs, you need to apply root patches:

1. Download the latest [OpenCore Legacy Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher/releases).
2. Install the `.pkg`, run the app, and choose **Post-Install Root Patch**.
3. Reboot and enjoy full graphics acceleration.

---

## OTA Updates

* Updating from Monterey → Sequoia works using this EFI.
* After update, re-apply GPU root patches via OCLP.
* Ensure WiFi kext version matches your macOS version before upgrading.

---

## BIOS Settings

Before installation, adjust BIOS as follows:

* Boot Mode: **UEFI**
* Secure Boot: **Disabled**
* SATA Mode: **AHCI**
* Enable **Legacy Option ROMs** (for display stability)
* Disable: Wake on LAN, USB Wake Support, Serial/Parallel ports

---

## Credits

Big thanks to:

* [acidanthera](https://github.com/acidanthera) — OpenCore, Lilu, WhateverGreen, AppleALC
* [dortania](https://dortania.github.io) — OpenCore Install Guide & troubleshooting
* [OpenIntelWireless](https://github.com/OpenIntelWireless) — Intel WiFi & Bluetooth kexts
* [VoodooI2C](https://github.com/VoodooI2C) & [VoodooPS2](https://github.com/acidanthera/VoodooPS2) — Trackpad / keyboard drivers
* Community contributors for Dell E7x50 series Hackintosh guides

---

## Screenshot

*(Add your “About This Mac” screenshot here)*

---

Enjoy macOS on your **Dell Latitude E7450** 🎉
