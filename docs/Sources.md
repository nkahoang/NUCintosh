# Pinned downloads

[Build guide](../README.md) · [Configuration](Configuration.md) · [SHA-256 manifest](SHA256SUMS)

These are the exact upstream files used for the build. Choose only the components required by the current stage. No firmware, Apple software, kexts or private EFI backups are stored in this repository.

| Component | Direct upstream download |
|---|---|
| OpenCorePkg | [OpenCore-1.0.8-RELEASE.zip](https://github.com/acidanthera/OpenCorePkg/releases/download/1.0.8/OpenCore-1.0.8-RELEASE.zip) |
| Lilu | [Lilu-1.7.2-RELEASE.zip](https://github.com/acidanthera/Lilu/releases/download/1.7.2/Lilu-1.7.2-RELEASE.zip) |
| VirtualSMC | [VirtualSMC-1.3.8-RELEASE.zip](https://github.com/acidanthera/VirtualSMC/releases/download/1.3.8/VirtualSMC-1.3.8-RELEASE.zip) |
| RestrictEvents | [RestrictEvents-1.1.6-RELEASE.zip](https://github.com/acidanthera/RestrictEvents/releases/download/1.1.6/RestrictEvents-1.1.6-RELEASE.zip) |
| AppleALC | [AppleALC-1.9.8-RELEASE.zip](https://github.com/acidanthera/AppleALC/releases/download/1.9.8/AppleALC-1.9.8-RELEASE.zip) |
| USBToolBox | [USBToolBox-1.2.0-RELEASE.zip](https://github.com/USBToolBox/kext/releases/download/1.2.0/USBToolBox-1.2.0-RELEASE.zip) |
| AppleIGC | [AppleIGC.kext.zip](https://github.com/SongXiaoXi/AppleIGC/releases/download/v1.9/AppleIGC.kext.zip) |
| AMFIAnchor | [AMFIAnchor-0.1.2-Release.zip](https://github.com/b00t0x/AMFIAnchor/releases/download/0.1.2/AMFIAnchor-0.1.2-Release.zip) |
| WhateverXe | [WhateverXe-0.9.0-RELEASE.zip](https://github.com/b00t0x/WhateverXe/releases/download/0.9.0/WhateverXe-0.9.0-RELEASE.zip) |
| WhateverXe-Graphics | [WhateverXe-Graphics-0.4.6.pkg](https://github.com/b00t0x/WhateverXe-Graphics/releases/download/v0.4.6/WhateverXe-Graphics-0.4.6.pkg) |
| IntelBluetoothFirmware | [IntelBluetoothFirmware-2.5.0-RELEASE.zip](https://github.com/dortania/build-repo/releases/download/IntelBluetoothFirmware-a414375/IntelBluetoothFirmware-2.5.0-RELEASE.zip) |
| BrcmPatchRAM | [BrcmPatchRAM-2.7.3-RELEASE.zip](https://github.com/dortania/build-repo/releases/download/BrcmPatchRAM-eea2846/BrcmPatchRAM-2.7.3-RELEASE.zip) |
| BTLEAdvFixup | [BTLEAdvFixup-0.9.15-Tahoe.zip](https://github.com/retropineaple/ForbiddenItlwm/releases/download/v0.8.0-alpha.2/BTLEAdvFixup-0.9.15-Tahoe.zip) |
| ForbiddenItlwm | [ForbiddenItlwm-0.8.0-alpha.2-Tahoe.zip](https://github.com/retropineaple/ForbiddenItlwm/releases/download/v0.8.0-alpha.2/ForbiddenItlwm-0.8.0-alpha.2-Tahoe.zip) |
| SBUS | [SSDT-SBUS.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-SBUS.aml) |
| EC | [SSDT-EC.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-EC.aml) |
| PLUG | [SSDT-PLUG.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-PLUG.aml) |
| RTCAWAC | [SSDT-RTCAWAC.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-RTCAWAC.aml) |
| USB-Reset | [SSDT-USB-Reset.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-USB-Reset.aml) |
| USBX | [SSDT-USBX.aml](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/ACPI/SSDT-USBX.aml) |
| UTBMap | [UTBMap.kext/Contents/Info.plist](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/Kexts/UTBMap.kext/Contents/Info.plist) |
| XHCI-unsupported | [XHCI-unsupported.kext/Contents/Info.plist](https://raw.githubusercontent.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/045878657e7a7a70310db3957e0a475cb7082294/EFI/OC/Kexts/XHCI-unsupported.kext/Contents/Info.plist) |
| AMFIAnchorInjector | [AMFIAnchorInjector.kext/Contents/Info.plist](https://raw.githubusercontent.com/b00t0x/AMFIAnchor/a53eb2f4187ea7c83163ef68c21288d8fa1781f1/Injectors/AMFIAnchorInjector.kext/Contents/Info.plist) |

## How to use these files

Keep the downloads outside your public checkout. The ZIPs above are the original archives. For each codeless kext link, save the linked file as `Contents/Info.plist` under a directory named exactly as shown. Do not let the browser rename the three different files to `Info (1).plist`, etc.

In the download directory, run the following with the actual path to [SHA256SUMS](SHA256SUMS). The manifest covers 14 packages, six ACPI tables and three codeless plists. If you only downloaded a subset, check that subset individually.

```sh
shasum -a 256 -c /path/to/docs/SHA256SUMS
shasum -a 256 WhateverXe-Graphics-0.4.6.pkg
```

A matching hash confirms the bytes match this build. Review the upstream source and trust implications independently. Only use the X64 EFI components. The referenced packages remain subject to their upstream licences.

## Credits and references

- [Acidanthera OpenCore 1.0.8](https://github.com/acidanthera/OpenCorePkg/releases/tag/1.0.8) and [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) for the bootloader, utilities and setup guidance.
- [XM-LEES NUC11PAHi7](https://github.com/XM-LEES/Intel-NUC11PAHi7-Hackintosh/tree/045878657e7a7a70310db3957e0a475cb7082294) for the Panther Canyon reference, six SSDTs, XHCI injector and UTBMap. This is a sibling board. We used the upstream files listed above, a fresh i5 configuration and a different EC search pattern.
- [USBToolBox](https://github.com/USBToolBox/tool) for port mapping. Check your own USB topology.
- [WhateverXe](https://github.com/b00t0x/WhateverXe), [WhateverXe Graphics](https://github.com/b00t0x/WhateverXe-Graphics) and [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) for Xe graphics support. The graphics PKG is separate from the EFI.
- [OpenIntelWireless](https://github.com/OpenIntelWireless/IntelBluetoothFirmware/tree/a414375505fa3b014be32f8fca31b5bbfdf9f10f) and [BrcmPatchRAM](https://github.com/acidanthera/BrcmPatchRAM/tree/eea28464a08d92789e1d7d691a259b9f1816d489) for Bluetooth. The listed builds come from Dortania’s build repository.
- [ForbiddenItlwm release notes](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.8.0-alpha.2) for the experimental Tahoe Wi-Fi and AirDrop stack. [AppleIGC](https://github.com/SongXiaoXi/AppleIGC) for the onboard I225-V.
- [Apple installer instructions](https://support.apple.com/101578), [NUC11PA technical specification](https://dlcdnets.asus.com/pub/ASUS/NUC/NUC_11_Performance_Kit/NUC_11_Performance_Kit_NUC11PA_TechProdSpec.pdf) and [official firmware for this model](https://www.asus.com/us/supportonly/nuc11pahi5/helpdesk_bios/).
