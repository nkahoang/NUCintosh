# Boot from the internal NVMe and keep a rescue path

[Overview](../README.md) · [Configuration](Configuration.md) · [Troubleshooting](Troubleshooting.md)

## Before touching the internal EFI

Start with a proven USB boot and a stable NUC. Stop if there is another temperature warning, freeze, storage error or unexplained disconnect. Keep the USB unchanged until you can boot independently. A copy of the EFI does not back up the operating system or personal data.

```sh
diskutil list internal physical
diskutil list external physical
diskutil info /
diskutil apfs list
bless --getBoot
```

Trace the running APFS system through its physical store to the parent NVMe. Our 500 GB Crucial had a 100 MiB FAT32 EFI, a 16 MiB Microsoft Reserved partition and an APFS physical store. Windows Boot Manager was on the NVMe’s EFI. A separate 2.5-inch SATA disk held data only. Never infer a drive’s role from its disk number.

Use `diskutil info` on each candidate. Record the internal and external EFI **partition UUIDs** privately. Mount each read-only first, replacing the placeholders below.

```sh
sudo diskutil mount readOnly "<internal EFI partition UUID>"
sudo diskutil mount readOnly "<external EFI partition UUID>"
diskutil info "<internal EFI partition UUID>"
diskutil info "<external EFI partition UUID>"
```

Check the actual mount points. Both partitions can be named EFI. Use `df -h` and `du -sh` to compare free space with the proposed boot tree. Our tree was about 35 MiB. Back up both partitions outside the NUC and verify by extracting and comparing the files. Keep those backups private.

## Internal picker

Build a separate **internal** copy from the USB profile that works for you. Preserve ACPI, drivers, kexts, identity and NVRAM settings. We initially moved the Wi-Fi/Bluetooth profile with AppleIGC off. Change only the following picker and scan settings.

| OpenCore path | USB rescue | Internal NVMe |
|---|---|---|
| Misc → Boot → ShowPicker | true | true |
| Misc → Boot → Timeout | 0, wait indefinitely | 5 seconds |
| Misc → Boot → HideAuxiliary | false | true |
| Misc → Boot → LauncherOption | Disabled | Full |
| Misc → Boot → LauncherPath | Default | Default |
| Misc → Security → AllowSetDefault | false | true |
| Misc → Security → ScanPolicy | 0 | 17760515 (`0x010F0103`) |
| UEFI → Quirks → RequestBootVarRouting | true | true |

`Full` registers OpenCore as a firmware boot option on startup. The scan policy allows APFS on internal device classes including NVMe. It excludes the usual external installer and Windows EFI entries from this picker. For the installer or Windows, use the appropriate firmware boot entry or rescue USB. Space shows allowed auxiliary entries. It cannot override the scan policy.

Keep `LauncherOption` disabled on removable media. The [OpenCore manual](https://github.com/acidanthera/OpenCorePkg/blob/1.0.8/Docs/Configuration.tex) describes Intel NUC firmware issues with persistent USB launcher entries.

## Migration procedure

1. Validate the internal configuration with the matching `ocvalidate`. Remove stray old profile files from the staged copy. Verify every enabled kext, driver and SSDT.
2. Unmount the internal EFI, then use `sudo diskutil mount "<internal EFI partition UUID>"` and verify its mount point and parent disk again. Keep the source USB read-only.
3. Stage the new `EFI/BOOT` and `EFI/OC` under a temporary folder on the internal EFI. Check their hashes before switching. Stop if there is insufficient room or if an existing OC folder belongs to another installation.
4. Preserve `EFI/APPLE`. On this retired Windows install the existing fallback `EFI/Boot/bootx64.efi` was byte-identical to `EFI/Microsoft/Boot/bootmgfw.efi`. Both the old Boot directory and Microsoft directory were preserved under `/PreviousBoot` at the partition root. **Do not move Microsoft’s directory on a working dual-boot machine.** Plan a separate boot strategy for it.
5. Move the staged folders into the active locations below. Do not merge old driver trees, reformat the EFI, repartition the drive or copy personal data from the USB. Retain the old loaders for rollback.

   ```text
   <internal EFI partition>/
   ├── EFI/
   │   ├── APPLE/                 existing files untouched
   │   ├── BOOT/BOOTX64.EFI       OpenCore fallback loader
   │   └── OC/
   │       ├── OpenCore.efi
   │       ├── config.plist
   │       ├── ACPI/
   │       ├── Drivers/
   │       └── Kexts/
   └── PreviousBoot/              only on the retired Windows setup
   ```

6. Sync, unmount, remount read-only and compare all files with the staged tree. Verify the preserved files too. Run `ocvalidate` against the installed config. Unmount both EFI partitions.
7. Shut down normally and remove the boot USB. Power on. If necessary use F10 to choose the NVMe’s UEFI fallback. Pick the installed APFS volume. If the wrong OS is highlighted, hold **Ctrl** while pressing **Enter** on the intended volume to set the default.
8. After the first successful boot check F2 → Boot → Boot Priority. Our first entry was OpenCore on the Crucial SSD. Reboot again without any picker input. Verify the OS came up without the USB using the disk commands above.

A firmware warning requiring Enter occurs **before** OpenCore. The five-second timer cannot dismiss it. Diagnose the warning instead of suppressing it.

## Backup and rollback

Keep at least three labelled snapshots: basic installer, working accelerated system before AirDrop, and current experimental profile. Save the full EFI and a short record of BIOS settings, versions and the last successful test. Keep an off-machine copy. Protect your serial, UUID, MLB and ROM.

On the helper Mac, run these commands **inside a private staging directory** containing the EFI tree you want to back up. Use new filenames for each snapshot.

```sh
ditto -c -k --norsrc --keepParent EFI NUC-EFI.zip
shasum -a 256 NUC-EFI.zip > NUC-EFI.zip.sha256
shasum -a 256 -c NUC-EFI.zip.sha256
checkdir=$(mktemp -d)
ditto -x -k NUC-EFI.zip "$checkdir"
diff -rq EFI "$checkdir/EFI"
```

A ZIP made from an internal EFI still has internal boot options. In a **separate copy** for rescue, use the USB column above and revalidate. For PiKVM, create a FAT32 disk image on macOS from a directory called `rescue` containing only that `EFI` folder:

```sh
hdiutil create -size 128m -layout MBRSPUD -fs 'MS-DOS FAT32' -volname NUCRESCUE -format UDRW -srcfolder "$PWD/rescue" NUCRESCUE.dmg
hdiutil convert NUCRESCUE.dmg -format UDTO -o NUCRESCUE
mv NUCRESCUE.cdr NUCRESCUE.img
```

Inspect the image for `EFI/BOOT/BOOTX64.EFI`. Mount through PiKVM as a read-only **USB drive**, choose it with F10, then choose the installed APFS system. A rescue boot image is separate from a BIOS update image. Test a physical fallback before relying on remote recovery.

If an added driver prevents booting, use the rescue USB to start the installed OS, mount the correct internal EFI and restore the prior configuration. If the prior kexts are missing, restore the complete matched BOOT and OC pair. Do not remove unrelated Apple or Windows files. Keep the broken config for comparison. Replacing an EFI alone cannot remove an already installed macOS graphics package.

## Headless checks

For a server on AC power, see [display sleep and background media analysis](Troubleshooting.md#display-sleep-and-background-media-analysis). We kept automatic system sleep off. Verify both SSH and the desktop after the display wakes, since SSH continued working during a GPU hang.

Enable [Remote Login](https://support.apple.com/en-au/guide/mac-help/mchlp1066/mac) only for the intended local account on a trusted LAN. Use SSH keys and confirm the host identity. Use Screen Sharing for desktop access. Do not expose those services directly to the public internet.

On this NUC the NVMe booted automatically without an installer and SSH worked before desktop login. FileVault was off. Encrypted startup can require local unlock. Before deploying unattended, check system sleep with `pmset -g custom`, power-loss recovery, SSH from another device after a cold boot, and actual startup without a display. The presence of a PiKVM display is different from booting with HDMI physically disconnected.
