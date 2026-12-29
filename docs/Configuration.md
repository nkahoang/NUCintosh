# Building the i5 EFI

[Overview](../README.md) · [Downloads](Sources.md) · [Driver stages](Drivers.md)

Use a private working folder on a Mac. Start from **OpenCore 1.0.8 RELEASE**, copy `Docs/Sample.plist` to `EFI/OC/config.plist` and edit it with a plist-aware editor such as [ProperTree](https://github.com/corpnewt/ProperTree). Use the `Configuration.pdf` and `ocvalidate` shipped with that same version. The values below are specific to this machine.

## USB layout

Copy only the required X64 files from OpenCore and the [pinned components](Sources.md). The EFI partition contains one `EFI` directory.

```text
EFI/
├── BOOT/
│   └── BOOTX64.EFI
└── OC/
    ├── OpenCore.efi
    ├── config.plist
    ├── ACPI/
    │   ├── SSDT-SBUS.aml
    │   ├── SSDT-EC.aml
    │   ├── SSDT-PLUG.aml
    │   ├── SSDT-RTCAWAC.aml
    │   ├── SSDT-USB-Reset.aml
    │   └── SSDT-USBX.aml
    ├── Drivers/
    │   ├── OpenRuntime.efi
    │   └── OpenHfsPlus.efi
    └── Kexts/
        └── (see the load order below)
```

Remove sample comments beginning with `#` and sample array entries. Rebuild `ACPI → Add`, `ACPI → Patch`, `Kernel → Add` and `UEFI → Drivers` as described below. Leave `ACPI → Delete`, Booter patches and MMIO whitelist, Kernel Block/Force/Patch, Misc Entries/Tools and UEFI ReservedMemory empty. Keep existing NVRAM dictionaries and update only the indicated keys. If using a snapshot tool, review each Enabled flag and the order after every snapshot.

## The embedded controller fix

The pivotal failure occurred on BIOS 0037. OpenCore’s DEBUG log showed:

```text
OCA: Patching DSDT of 370247 bytes failed to find base \_SB.PC00.LPCB.H_EC
```

The path exists. In the captured DSDT, OpenCore 1.0.8’s [AML parser](https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Library/OcAcpiLib/AcpiParser.c#L801-L938) lost its place while parsing an earlier ICLK operation region at offset `0x89B1`. Its address was computed as `LPCB + ((ICKP << 0x10) + 0x8000)`. OpenCore [skips the replacement](https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Library/OcAcpiLib/OcAcpiLib.c#L1270-L1319) when the base lookup fails.

The supplied SSDT-EC defines a new `H_EC._STA` wrapper. Without the rename the firmware already owns that name, giving `AE_ALREADY_EXISTS` in ACPICA. This is why we changed the search to match the bytes immediately following the return of the controller’s resource buffer. The only altered byte is the underscore in `_STA`.

Add the six enabled tables in the tree order and **one** patch under `ACPI → Patch`. Remove any previous H_EC rename first. Data here is hex, without a `0x` prefix. Enter it as plist Data, never as text.

| Key | Type | Value |
|---|---|---|
| Comment | String | H_EC _STA to XSTA Rename |
| Enabled | Boolean | true |
| TableSignature | Data | `44534454` (DSDT) |
| OemTableId | Data | `4E55433131504142` (NUC11PAB) |
| Base | String | empty |
| Find | Data | `A442464652141A5F53544100A40A0B` |
| Replace | Data | `A442464652141A5853544100A40A0B` |
| Count | Integer | 1 |
| BaseSkip, Limit, Skip, TableLength | Integer | 0 for each |
| Mask, ReplaceMask | Data | empty for each |

### Verify your own firmware

Use a temporary **DEBUG** OpenCore USB with `Misc → Debug → SysReport = true` to capture the original table. For this check, boot only as far as the picker. If the SSDT and rename are unverified, leave both disabled during capture. Copy `SysReport/ACPI/DSDT.aml` from the USB EFI to a private directory. Run the following there. It only reads the file.

```sh
python3 - <<'PY'
from pathlib import Path
d = Path("DSDT.aml").read_bytes()
needle = bytes.fromhex("A442464652141A5F53544100A40A0B")
if d[:4] != b"DSDT" or d[16:24] != b"NUC11PAB":
    raise SystemExit("Wrong table or board")
if int.from_bytes(d[4:8], "little") != len(d) or sum(d) % 256:
    raise SystemExit("Invalid table length or checksum")
if d.count(needle) != 1:
    raise SystemExit("Do not use this patch. Inspect the firmware method first.")
print("One candidate. Check H_EC._STA at", hex(d.index(needle) + 7))
PY
```

Disassemble with `iasl -d DSDT.aml` and check `Device (H_EC)` in `Scope (_SB.PC00.LPCB)`. Confirm that the candidate belongs to the status method for the PNP0C09 device. On 0037, the name started at `0x4F2E5`. Never hardcode that offset. Firmware 0059 changed the DSDT length.

For full verification, load the original DSDT and accompanying SSDTs plus the injected tables in ACPICA, then repeat with a **temporary copy** containing the rename and corrected checksum. We observed:

| Status method | Before | After |
|---|---|---|
| Firmware H_EC on Darwin | `0x0B` | `0x00` |
| Replacement EC on Darwin | `0x0F` | `0x0F` |
| Firmware H_EC outside Darwin | `0x0B` | `0x0B` |

The duplicate method error disappeared. Other USB namespace warnings remained in the offline simulation. The NUC then reached Disk Utility, and the next DEBUG boot log reported **replaced 1 of 1**. Firmware 0059 subsequently booted with the same EFI and exposed the replacement EC with status 15. Recheck the signature on every different firmware build.

## Base configuration

These settings are relative to the unmodified 1.0.8 sample. Leave unlisted scalar settings at their sample values.

| Section | Setting | Value |
|---|---|---|
| Booter → Quirks | DevirtualiseMmio, ProtectUefiServices, RebuildAppleMemoryMap, SyncRuntimePermissions | true |
| Booter → Quirks | SetupVirtualMap, EnableWriteUnprotector | false |
| Kernel → Emulate | Cpuid1Data | Data `E5060700000000000000000000000000` |
| Kernel → Emulate | Cpuid1Mask | Data `FFFFFFFF000000000000000000000000` |
| Kernel → Quirks | AppleXcpmCfgLock, AppleXcpmExtraMsrs, CustomSMBIOSGuid | true |
| Kernel → Quirks | DisableIoMapper, DisableLinkeditJettison, PanicNoKextDump, PowerTimeoutKernelPanic | true |
| Kernel → Quirks | XhciPortLimit | false |
| Misc → Boot | ShowPicker, PollAppleHotKeys | true |
| Misc → Boot | HideAuxiliary, Timeout, LauncherOption | false, 0, Disabled |
| Misc → Debug | AppleDebug, ApplePanic, DisableWatchDog, Target, SysReport | false, true, true, 0, false |
| Misc → Security | ScanPolicy, Vault, SecureBootModel, DmgLoading | 0, Optional, Disabled, Signed |
| PlatformInfo | Automatic, UpdateSMBIOSMode | true, Custom |
| PlatformInfo → Generic | SystemProductName | MacPro7,1 |
| UEFI → APFS | EnableJumpstart | true |
| UEFI → Quirks | ReleaseUsbOwnership, RequestBootVarRouting | true |

The hardware reports CPUID `0x806C1`. The mask replaces only EAX with `0x706E5`. The real GPU ID remains unchanged. The USB uses broad discovery and a manual picker. Desktop installation on NVMe uses [different picker settings](Recovery.md).

**DeviceProperties.** Remove the example audio entry. Set `PciRoot(0x0)/Pci(0x1f,0x3)` → `layout-id` to integer 13. Audio output has not been verified. Leave the iGPU properties empty until graphics setup.

**UEFI drivers.** Add OpenRuntime.efi followed by OpenHfsPlus.efi. Enable both, leave LoadEarly and HideVerbose false, Arguments empty. Use the built-in text picker.

**NVRAM.** Under Add → `7C436110-AB2A-4BBB-A880-FE41995C9F82`, set `boot-args` to the string `revpatch=sbvmm`, `prev-lang:kbd` to Data `656E3A323532` and `csr-active-config` to Data `00000000`. Include `boot-args`, `ForceDisplayRotationInEFI` and `csr-active-config` in Delete under the same GUID, so a stale value does not win. This GUID is the standard Apple variable namespace shared by all machines.

**Private identity.** From the extracted OpenCore folder run `./Utilities/macserial/macserial -m MacPro7,1 -n 1` and `uuidgen`. Use the generated serial and board serial as `SystemSerialNumber` and `MLB`, and the UUID as `SystemUUID`. Set `ROM` to six bytes of unique, stable Data. Keep all four the same across every profile. Back them up privately. Avoid using someone else’s identifiers or signing into a primary Apple Account during testing.

## Kernel load order

Use `Arch = x86_64`, `PlistPath = Contents/Info.plist` and `BundlePath = <name>.kext`. Set `ExecutablePath` to `Contents/MacOS/<CFBundleExecutable>` from that bundle, or an empty string for a codeless injector. Include only present files. Enable the **Base** rows on the first boot. Add the optional rows in their indicated positions as you progress through [the driver stages](Drivers.md).

| Order | Bundle | When enabled | Darwin range |
|---:|---|---|---|
| 1 | Lilu | Base | 20.0.0–25.99.99 |
| 2 | AMFIAnchor | Graphics | 20.0.0–25.99.99 |
| 3 | AMFIAnchorInjector (codeless) | Graphics | 20.0.0–25.99.99 |
| 4 | VirtualSMC | Base | 20.0.0–25.99.99 |
| 5 | SMCProcessor | Base | 20.0.0–25.99.99 |
| 6 | WhateverXe | Graphics | 20.0.0–25.99.99 |
| 7 | RestrictEvents | Base | 20.0.0–25.99.99 |
| 8 | AppleIGC | Ethernet trial | 20.0.0–25.99.99 |
| 9 | AppleALC | Base | 20.0.0–25.99.99 |
| 10 | XHCI-unsupported (codeless) | Base | 20.0.0–25.99.99 |
| 11 | USBToolBox | Base | 20.0.0–25.99.99 |
| 12 | UTBMap (codeless) | Base | 20.0.0–25.99.99 |
| 13 | IntelBluetoothFirmware | Bluetooth | 25.0.0–25.99.99 |
| 14 | IntelBTPatcher | Bluetooth without AirDrop | 25.0.0–25.99.99 |
| 15 | BlueToolFixup | Bluetooth | 25.0.0–25.99.99 |
| 16 | BTLEAdvFixup | AirDrop only, disable row 14 | 25.0.0–25.99.99 |
| 17 | ForbiddenItlwm | Wi-Fi | 25.0.0–25.99.99 |

## Validation and copying

From the OpenCore directory, substitute the actual private work path.

```sh
plutil -lint /path/to/EFI/OC/config.plist
./Utilities/ocvalidate/ocvalidate /path/to/EFI/OC/config.plist
diskutil list external physical
```

Verify every enabled file, architecture, plist and executable. Check the ACPI table checksums. Mount the external EFI with `sudo diskutil mount diskNs1` after replacing the identifier with the one confirmed on **your** Mac. Run `diskutil info diskNs1` to see its mount point. Back up any existing files. Copy the prepared EFI folder to the partition root. Confirm the path is `EFI/BOOT/BOOTX64.EFI`, with no extra nested EFI folder.

Compare the source and destination with `diff -rq` and validate the destination plist. Unmount the EFI and eject the whole external disk before moving it to the NUC. A successful validator run checks the schema. It cannot confirm that a firmware-specific patch matched or that a kext will initialize.
