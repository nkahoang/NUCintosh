# Troubleshooting the NUC11PAHi5

[Overview](../README.md) · [EFI configuration](Configuration.md) · [Driver stages](Drivers.md) · [Recovery](Recovery.md)

## A short history of the build

1. Started with BIOS 0037 and an i7 Panther Canyon reference. Built an X64 OpenCore 1.0.8 USB, selected MacPro7,1 and created fresh identifiers.
2. Hit a repeatable freeze before Disk Utility. Tried front and rear USB-A, a boot without USBToolBox and its map, then a boot with AppleIGC disabled. The freeze persisted.
3. Captured the board’s ACPI and PCI tables. Fixed the embedded controller rename. The next boot reached the installer.
4. Installed Tahoe on the internal NVMe and completed Setup Assistant using basic graphics. Used a USB Ethernet adapter for remote access.
5. Enabled WhateverXe, then Wi-Fi and Bluetooth. Tested the onboard NIC separately. Thermal warnings and freezes interrupted testing.
6. Moved the wireless configuration to NVMe with AppleIGC off. Verified automatic boot. Another freeze occurred with AppleIGC disabled.
7. Reduced the CPU power limits, switched cooling to Cool and updated BIOS to 0059 using F7. The system booted and exposed the replacement EC. Retested AppleIGC, then switched Bluetooth patchers and confirmed AirDrop worked.

## Boot freezes before Disk Utility

Use the last **successful operation** as well as the last visible line. On this board:

| Message or symptom | How we interpreted it |
|---|---|
| OpenCore log ends at `EXITBS:START` | Photos showed a running macOS kernel beyond this point. The bootloader log alone did not prove a firmware handoff failure. |
| `AppleNVMe Assert failed` | The driver subsequently reported successful NVMe initialization and APFS loaded. Investigate a reproducible NVMe panic separately. This installation did not require NVMeFix. |
| USBToolBox `waitForMatchingService` timeout | The driver has [fallback matching methods](https://github.com/USBToolBox/kext/issues/7). The same freeze persisted without the map and driver. |
| SATA port 1 COMRESET warning | The SATA drive on port 0 and the AHCI controller reported success. Leave the data disk alone. |
| `AppleAHCI…::start took 1712 ms` | [XNU emits this timing after the call returns](https://github.com/apple-oss-distributions/xnu/blob/main/iokit/Kernel/IOService.cpp#L5094-L5104). It does not identify the component that stalled. |
| `failed to find base` for H_EC | Confirmed configuration error. Follow [the rename procedure](Configuration.md#the-embedded-controller-fix). |

For diagnostics use X64 **DEBUG** binaries and matching drivers from [OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) on a separate USB. The following settings captured the failure:

```text
Misc / Boot / PollAppleHotKeys = true
Misc / Debug / AppleDebug = true
Misc / Debug / ApplePanic = true
Misc / Debug / DisableWatchDog = true
Misc / Debug / DisplayLevel = 0x80000042 (2147483714)
Misc / Debug / LogModules = *
Misc / Debug / SysReport = true
Misc / Debug / Target = 67
boot-args = -v keepsyms=1 debug=0x100 revpatch=sbvmm io=0x4
```

These are the basic install debug arguments. Preserve necessary hardware-specific arguments when debugging a later profile. OpenCore writes its log and SysReport to the EFI partition. Keep the originals private. A debug USB took about 146 seconds to reach the picker with full logging here. Return to RELEASE and the base debug settings after capturing the evidence.

Shift+Enter at the picker requests safe mode. Check for `-x` in the boot arguments before assuming it took effect. The saved log from our attempt lacked that flag. Lilu 1.7.2 already supports Tahoe without [`-lilubetaall`](https://github.com/acidanthera/Lilu/blob/1.7.2/Changelog.md). We did not need a fixed slide or `SetupVirtualMap = true`.

## Setup Assistant

The unaccelerated desktop was extremely sluggish on an ultrawide screen. A pause at the country or network screen accompanied by a reboot deserves investigation. Start offline if Setup Assistant offers the option. Use a known-working USB Ethernet adapter if necessary.

After account creation we saw a prolonged spinner following **Update Mac Automatically**. A shutdown and normal boot to the installed volume reached the desktop. [Quickemu reports a similar symptom without Metal](https://github.com/quickemu-project/quickemu/wiki/03-Create-macOS-virtual-machines#tahoe-setup-assistant-stops-on-a-spinner) in a VM. That similarity does not prove the cause on this NUC. Never interrupt account creation, a disk write or an active OS update based on elapsed time alone.

## HDMI and PiKVM

**Try the [DDI5 handoff fix](HDMI.md) for this exact model and wiring.** The original driver left the converter expecting compressed video. The patched build cleared the receiver’s DSC setting and recovered automatically after a brief blank screen. The observations below describe the stock driver.

Video worked at POST and in OpenCore. With acceleration, the monitor sometimes lost signal at the transition to macOS. SSH remained available and the graphics log included a DDI5 link loss. PiKVM could report no signal even while macOS listed a 1080p display as online.

- Use one direct HDMI connection. If SSH works, wait until macOS finishes booting before reconnecting HDMI at the NUC. Timing mattered. A physical replug sometimes restored video. It was not reliable.
- Green bars at the first login screen persisted even with a stable HDMI signal. The default 4:4:4 HEIC wallpaper reproduced the central green band when rendered offscreen with Metal. The software render was clean. The desktop looked normal after login. See [the matching Tiger Lake report](https://github.com/b00t0x/WhateverXe/issues/376).
- [The same-model HDMI issue](https://github.com/b00t0x/WhateverXe/issues/367) also describes DisplayPort problems. We did not validate a Mini DisplayPort workaround.
- Reapplying PiKVM’s EDID with `kvmd-edidconf --clear --apply`, including a separate ten-second clear/reapply trial, did not restore the signal here. Do not rely on it for unattended recovery.
- Check `system_profiler SPDisplaysDataType`, `ioreg -r -c AppleDisplay -l`, and the kernel messages below. Use Screen Sharing once macOS is up.

```sh
/usr/bin/log show --last boot --style compact --predicate 'process == "kernel" AND eventMessage CONTAINS "[IGFB]"'
```

## Firmware and cooling

Intel transferred [NUC 7–13 firmware support to ASUS](https://www.intel.com/content/www/us/en/support/articles/000097279/intel-nuc.html). The [NUC11PAHi5 support page](https://www.asus.com/us/supportonly/nuc11pahi5/helpdesk_bios/) lists the PATGL357 family. Verify the board and BIOS family on the actual machine. Other NUC 11 variants may use different images.

[Intel’s historical notes, page 3](https://downloadmirror.intel.com/726361/PA_0043_ReleaseNotes.pdf#page=3) record a fix in 0040 for fan speed failing to track CPU temperature. The starting version was 0037. We saw firmware overtemperature warnings and measured CPU package peaks of 100°C, the [i5-1135G7 junction limit](https://www.intel.com/content/www/us/en/products/sku/208658/intel-core-i51135g7-processor-8m-cache-up-to-4-20-ghz/specifications.html). A normal reading minutes earlier cannot rule out a short spike.

**Stop and investigate recurring thermal warnings.** Check F2 → Cooling, CPU and PCH readings, fan RPM and the fan curve. On 0037, event history was under Advanced → Event Log → View SMBIOS Event Log. The only visible record was an old log reset. Leave the log intact until documented. Follow [ASUS thermal guidance](https://www.asus.com/us/support/faq/1052612/). Power off and unplug before servicing. Inspect vents and heatsink fins, then reassemble the chassis. An external fan is a temporary diagnostic aid.

We changed Custom to Cool, sustained power from 28 to 20 W, burst from 40 to 28 W and Tau from 64 to 28 seconds. After the firmware update and with external cooling, one login sample peaked at 77°C. Workload and cooling varied. We cannot attribute the result solely to firmware, and post-update power settings still need checking.

### F7 update path used here

Only flash when cooling and power are stable. Record all settings first. [The vendor instructions](https://dlcdnets.asus.com/pub/ASUS/NUC/Others/NUC-AptioV-UEFI-Firmware-BIOS-Update-Readme_01232024.pdf) warn against interrupting power. The 0059 release notes block downgrades to 0042 and earlier, including 0037.

1. Get the BIOS archive for the exact model from ASUS. We used `PATGL357.0059.zip` with SHA-256 `7ae896df5da8030cf7cd41e89b07116ef3a57bc9cda467440ee4591092b7fae5`. Verify against the vendor’s published digest.
2. Extract `PATGL357.0059.CAP` from **Capsule File for BIOS Flash through F7**. Copy it to the root of a FAT32 flash drive. For PiKVM use the [FAT32 image procedure](Recovery.md#backup-and-rollback) with a source folder containing only the CAP file and a different output name. Mount as a read-only flash drive.
3. Press F7 during POST, before OpenCore. Verify the target and capsule at confirmation. Leave power and media connected throughout the BIOS, embedded controller and management engine stages, including automatic restarts.
4. Review F2 settings and OpenCore boot priority. Recheck the ACPI rename. This NUC booted macOS and reported NUC11PAB ACPI revision `0x3B` and CPU microcode `0xBE` afterward.

## Remaining stability checks

Check `pmset -g therm` for thermal warnings and CPU limits. On Intel systems try `sudo powermetrics --samplers smc -i 2000 -n 5` if the SMC exposes readings. The firmware monitor showed fan RPM when macOS did not. Save any panic details privately from `/Library/Logs/DiagnosticReports`.

There were lock timeouts, memory-corruption symptoms, a general protection fault and a separate graphics driver panic during probing. We also saw freezes with both the onboard LAN active and the driver disabled. Do not call this a single confirmed failure mode. Before putting the NUC into unattended service, verify cooling under sustained use, memory stability, multiple cold starts, remote login and recovery with HDMI disconnected.
