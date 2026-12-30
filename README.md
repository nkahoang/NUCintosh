# NUCintosh

Intel NUC11PAHi5 · OpenCore + WhateverXe

**macOS Tahoe 26.7.5 (25G450) on Panther Canyon** · OpenCore 1.0.8 RELEASE · Iris Xe 80 EU · BIOS PATGL357.0059

This guide follows one Intel gen 11 i5 NUC from an empty installer drive to an automatic boot from its internal NVMe. It includes the ACPI change that got the installer past an early freeze, the graphics and network profiles, and the recovery path if an experiment prevents booting.

![About This Mac and System Settings on the Intel NUC11PAHi5 showing macOS Tahoe 26.7.5, Intel Iris Xe Graphics and 32 GB of DDR4 memory](docs/images/nucintosh-tahoe.png)

*The NUC appears as a Mac Pro because OpenCore uses the `MacPro7,1` SMBIOS. [Tahoe supports the 2019 Mac Pro](https://support.apple.com/en-us/122867), while the [last Intel Mac mini](https://support.apple.com/en-us/102852) tops out at Sequoia.*

If you have a coding agent just clone this repo, and give it to them so it can help guide you through the process.

| Guide | What it covers |
|---|---|
| [Parts and downloads](docs/Sources.md) | Versioned archives, exact SSDTs, USB map, upstream credits and checksums |
| [Building the EFI](docs/Configuration.md) | USB layout, OpenCore settings, ACPI verification and driver order |
| [Installing Tahoe](#install-tahoe) | BIOS, USB creation, installer reboots and Setup Assistant |
| [Graphics and networking](docs/Drivers.md) | WhateverXe, Wi-Fi, Bluetooth, Ethernet, AirDrop and checks after reboot |
| [Internal boot and recovery](docs/Recovery.md) | NVMe migration, Windows leftovers, automatic startup, backups and PiKVM |
| [HDMI recovery](docs/HDMI.md) | Tested DDI5 fix, build instructions and verification at the receiver |
| [Troubleshooting](#troubleshooting) | Actual failures, thermal history, HDMI signal loss and remaining unknowns |

## What worked

| Component | Result on this machine |
|---|---|
| CPU and memory | Core i5-1135G7, 4 cores / 8 threads, 2 × 16 GB DDR4-2667 |
| Storage | Crucial P1 500 GB CT500P1SSD8, PCIe 3.0 ×4, APFS and TRIM. |
| Boot | Automatic NVMe boot verified with the installer unplugged. Five-second picker. |
| Graphics | Iris Xe `8086:9A49`, Metal 2 and 3440 × 1440 observed. [HDMI recovered at 1080p60](docs/HDMI.md) with a patched WhateverXe build. |
| Wi-Fi | Intel AX201-class CNVi `8086:A0F0`, subsystem `8086:0074`. DHCP and SSH verified. |
| Bluetooth | Intel `8087:0026` on internal USB port 10. Controller powered on. Accessory pairing still needs testing. |
| Ethernet | Intel I225-V rev 3 `8086:15F3`. AppleIGC negotiated 2.5 Gb/s full duplex. DHCP, ping and SSH worked. Long-term stability unresolved. |
| AirDrop | **Working on this NUC** with ForbiddenItlwm 0.8.0-alpha.2 and BTLEAdvFixup 0.9.15. Experimental drivers. [Setup and checks](docs/Drivers.md#airdrop). |
| Remote access | Wi-Fi SSH reachable before desktop login. Screen Sharing worked. Recommending a tool like PiKVM was useful for firmware access. |
| Display sleep | [Overnight test](docs/Troubleshooting.md#display-sleep-and-background-media-analysis) on AC power with automatic system sleep disabled. No GPU resets observed in 18 h 28 min across 34 display-on events. |
| Signing in with iCloud | Works |
| Downloading from App Store | Works |
| iMessage | Works |
| Not established | Reliable unattended operation, full system sleep and resume, FileVault boot, audio, Thunderbolt (even though USB-C dongle confirmed to work properly), every USB port and Apple services. |

The machine experienced freezes, kernel panics and thermal warnings. See [what changed and what remains uncertain](docs/Troubleshooting.md) before relying on it as a server.

## Before you start

- Back up the intended SSD and any data drives. Identify them by model and capacity. Disconnect non-target storage with the NUC powered off if practical.
- Use a second Mac, a spare USB drive of at least 32 GB, a wired keyboard and one display. A USB Ethernet adapter with native macOS support is useful. An ASIX AX88179A worked here.
- This is a community configuration for unsupported hardware. Check [Apple’s software licence agreements](https://www.apple.com/legal/sla/) before proceeding. The guide contains no Apple installer, firmware image, machine identity or prebuilt EFI.
- Keep the initial installation on the basic graphics profile. Accelerated graphics requires reduced SIP and additional system-wide trust. [Read the implications first](docs/Drivers.md#graphics-and-trust).
- Keep a private copy of each working EFI. Never publish your serial, MLB, ROM, system UUID, raw hardware reports, network details or crash logs.

## Firmware setup

Use **F2** for Setup, **F7** for firmware update and **F10 during POST** for the one-time boot menu. F10 inside BIOS Setup saves and exits.

| Setting | Value or action |
|---|---|
| UEFI boot | Enabled |
| Secure Boot | Disabled for this unsigned OpenCore configuration. Preserve the keys. Have any Windows recovery key available before changing firmware. |
| Fast Boot | Disabled |
| Video | IGD Minimum Memory 128 MB, aperture 1024 MB, primary video Auto |
| Cooling | Cool preset, fan-off capability disabled |
| CPU power | We tested 20 W sustained, 28 W burst, 28 s Tau after thermal warnings. Record your defaults first. These are diagnostic values, not universal requirements. |
| Storage | Confirm the NVMe model. Leave RAID/VMD settings alone if another OS relies on them. |
| Boot order | USB for the first install, internal OpenCore after migration |

The original firmware was 0037. Intel documented a fan-control fix in 0040. Review the [BIOS update and cooling notes](docs/Troubleshooting.md#firmware-and-cooling) before installing on an older NUC. Photograph the settings and check them again after any update.

## Install Tahoe

### 1. Create the full installer

On the helper Mac, use Disk Utility → View → Show All Devices. Prepare a **spare external drive** with GUID Partition Map and a Mac OS Extended (Journaled) volume named `TahoeUSB`. Preparing the drive erases its contents. The large test drive used a 40 GB installer volume and a separate spare APFS volume. The spare volume is optional.

Run in Terminal on the helper Mac. Confirm that `TahoeUSB` belongs to the intended external disk before the final command, which erases that volume.

```sh
softwareupdate --list-full-installers
softwareupdate --fetch-full-installer --full-installer-version 26.7.5
diskutil list external physical
diskutil info /Volumes/TahoeUSB
sudo "/Applications/Install macOS Tahoe.app/Contents/Resources/createinstallmedia" --volume /Volumes/TahoeUSB
```

If the build is no longer listed, recheck the graphics and Wi-Fi release notes before substituting another build. Use [Apple’s installer instructions](https://support.apple.com/101578). macOS 27 Golden Gate requires [Apple silicon](https://support.apple.com/127255).

Allow Terminal removable-volume access if prompted. Wait for `Install media now available`. Check the payload itself. The installer app’s SDK version can differ from the OS it installs.

```sh
plutil -p "/Volumes/Install macOS Tahoe/.IAPhysicalMedia"
file "/Volumes/Install macOS Tahoe/System/Library/CoreServices/boot.efi"
```

Expect `26.7.5`, `25G450` and an x86-64 EFI application.

### 2. Add the USB bootloader

[Build the basic EFI](docs/Configuration.md), validate it, and copy it to the external disk’s **FAT32 EFI system partition**. The finished drive has two independent pieces. UEFI loads OpenCore from the EFI partition, and OpenCore loads Apple’s installer from the HFS+ partition.

### 3. Install onto the internal SSD

1. Boot the NUC with the installer in a direct USB-A port. Keep onboard Ethernet disconnected for the first attempt.
2. Press F10, choose the UEFI USB drive, then select **Install macOS Tahoe**.
3. In Disk Utility, select View → Show All Devices. Identify the internal **Crucial NVMe**, never the SATA data disk or USB installer. If starting from scratch and the entire NVMe can be erased, use GUID Partition Map and APFS. We named the volume `NucintoshHD`. A whole-disk erase destroys other operating systems. For dual boot use a dedicated, prepared target instead.
4. Quit Disk Utility and install onto that APFS volume. Keep the boot USB connected until the internal migration is complete.

| What the picker shows | Choose |
|---|---|
| Starting the installation | **Install macOS Tahoe (external)** |
| Installation has restarted and a temporary entry exists | **macOS Installer** on the destination, including subsequent restarts |
| Temporary entry has gone and the OS is installed | **NucintoshHD** or your chosen volume name |

### 4. Bring up one subsystem at a time

Reach the desktop first. Follow [the driver stages](docs/Drivers.md), test each reboot and keep the prior configuration. Move to the [internal NVMe](docs/Recovery.md) once a profile boots reliably. We migrated using Wi-Fi and Bluetooth with AppleIGC off, then tested onboard Ethernet and AirDrop separately.

## Troubleshooting

These are the issues we hit on this NUC. Change one thing per boot and keep a [working rescue EFI](docs/Recovery.md#backup-and-rollback). The [full troubleshooting notes](docs/Troubleshooting.md) include the DEBUG settings, firmware history and logs to check.

### Installer and first boot

- **`createinstallmedia` rejects the installer or fails to write `.IAPhysicalMedia`.** Eject any mounted Shared Support image, verify the target volume again, then run the command in Terminal with removable-volume access. This worked on the helper Mac.
- **Boot stops at `AppleAHCI…::start took 1712 ms`.** That timing appears after the driver returns. The earlier NVMe assertions were followed by successful initialization, and changing USB ports or disabling USBToolBox made no difference. The decisive clue was `failed to find base` for `H_EC` in the OpenCore DEBUG log. [Verify the EC rename against your own DSDT](docs/Configuration.md#the-embedded-controller-fix). Ours reported `replaced 1 of 1` after the fix.
- **The installer sits at “25 minutes remaining”.** Ours eventually restarted by itself. Keep the USB connected and select **macOS Installer** on the NVMe while that entry exists, then the installed volume. Selecting the external installer again takes you back to the beginning.
- **Setup Assistant spins after “Update Mac Automatically”.** After account creation had finished, a normal restart into the installed volume brought up the desktop. Avoid interrupting account creation, an update or a disk write. [Setup Assistant notes](docs/Troubleshooting.md#setup-assistant)

### Display and desktop

- **OpenCore takes minutes to appear.** Full DEBUG logging took about 146 seconds on our USB drive. After collecting logs, switch back to matching RELEASE binaries, disable SysReport and set `Misc → Debug → Target` to `0`.
- **The desktop is painfully slow.** Check `system_profiler SPDisplaysDataType` for Metal support. Installing the [matching WhateverXe Graphics package](docs/Drivers.md#graphics-and-trust) and restarting made the desktop responsive. The `kmutil` message about falling back to the release variant was harmless.
- **The Apple logo disappears and HDMI loses signal.** Give the display time to resynchronize. With the [opt-in DSC fix](docs/HDMI.md), the receiver lost video for about 9.5 seconds and recovered without a cable replug. On stock 0.9.0 it could stay dark even when SSH worked. [Troubleshooting and recovery](docs/Troubleshooting.md#hdmi-and-pikvm)
- **HDMI and Screen Sharing both stop working after the desktop has been running.** If SSH and file sharing still work, check for an Intel GPU timeout. On this NUC, a GPU reset report named Apple's `mediaanalysisd`. See [display sleep, diagnosis and the reversible workaround](docs/Troubleshooting.md#display-sleep-and-background-media-analysis).

### Networking and AirDrop

- **Ethernet shows connected but gets `169.254.x.x`, or plugging in the cable freezes the NUC.** Leave the onboard port unplugged and use Wi-Fi or a USB Ethernet adapter. We verified [AppleIGC owned the onboard interface](docs/Drivers.md#onboard-ethernet) before reconnecting. It negotiated 2.5 Gb/s and obtained a DHCP lease. Freezes also occurred with AppleIGC disabled, so the cause remains open.
- **Wi-Fi says it couldn’t join.** Check `networksetup -getinfo Wi-Fi` before retrying. Ours had a valid lease and accepted SSH. Verify the interface with `networksetup -listallhardwareports` before relying on it remotely.
- **Bluetooth is missing or AirDrop can’t find peers.** Check the [internal USB mapping](docs/Drivers.md#usb-map) first. For [AirDrop](docs/Drivers.md#airdrop), use BTLEAdvFixup with `-btleadv`, remove `-itlawdloff` and disable IntelBTPatcher. Loading both patchers can cause a kernel panic. Test with a small file.

### Booting unattended and cooling

- **Windows still appears after erasing its OS volume.** OpenCore found a leftover Microsoft loader on the separate EFI partition. Back up the partition before changing it. [Our migration](docs/Recovery.md#migration-procedure) preserved the old loaders. Leave them in place on a working dual-boot machine.
- **The picker waits forever.** Timeout `0` waits for input. We used [a five-second timeout on the NVMe](docs/Recovery.md#internal-picker) and kept the USB picker manual. A firmware warning before OpenCore can still block unattended startup.
- **The BIOS reports an overtemperature condition.** Stop testing and check airflow, fan RPM and the firmware event log. We started on BIOS 0037. Intel documented a fan-control fix in 0040. We updated to 0059 and changed cooling and power limits, so we couldn’t isolate the effect of the update alone. [Thermal checks and firmware precautions](docs/Troubleshooting.md#firmware-and-cooling)
