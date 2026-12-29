# HDMI recovery on the NUC11PAHi5

[Overview](../README.md) · [Graphics setup](Drivers.md#graphics-and-trust) · [EFI backups](Recovery.md#backup-and-rollback)

If the firmware logo and OpenCore appear but the rear HDMI port loses signal when macOS starts graphics acceleration, check SSH or Screen Sharing first. A working desktop over the network can coexist with a monitor that reports no signal.

This experiment is for the Panther Canyon **NUC11PAHi5** with an i5-1135G7, Iris Xe 0x9A49, no internal eDP panel and one display on the rear HDMI socket. The [board diagram](https://dlcdnets.asus.com/pub/ASUS/NUC/NUC_11_Performance_Kit/NUC_11_Performance_Kit_NUC11PA_TechProdSpec.pdf#page=20) shows that DisplayPort feeds an onboard HDMI converter. In this configuration the GPU reaches that converter through DDI5.

## What changed

The firmware left the converter set to decompress a Display Stream Compression (DSC) stream. The incoming macOS link was uncompressed. Before the first link training request the experimental driver checks the shutdown sequence, converter capabilities, physical route and requested mode. It clears the receiver’s decompression bit only if the entire enable byte is 01, then reads it back. It leaves allocation, link width and power policy to the driver.

See [WhateverXe issue #367](https://github.com/b00t0x/WhateverXe/issues/367) and [the hardware results posted there](https://github.com/b00t0x/WhateverXe/issues/367#issuecomment-8178182531). [The patched source](https://github.com/nkahoang/WhateverXe/commit/66f64639ae0b2c9d9ce76fdcb016ee6a8defce45) is available on the fork. The original 0.9.0 release does not implement this option. The experimental executable still reports version 0.9.0, so verify the build UUID.

## Results on this NUC

The test system ran BIOS PATGL357.0059, Tahoe 26.7.5 (25G450), OpenCore 1.0.8, Lilu 1.7.2 and Graphics 0.4.6. A PiKVM V4 Plus measured input timing at roughly half-second intervals. The monitor stayed connected. A short black screen was normal on successful boots.

| Build | Boot path | HDMI result |
|---|---|---|
| Stock 0.9.0 | Internal NVMe | Repeated loss of signal at the graphics handoff |
| Diagnostic build that read 0x160 and left it enabled | USB | No recovery |
| Earlier prototype with DSC cleanup | USB, twice | Recovered after 9.44 s and 9.46 s |
| Linked revision | Read-only USB | Recovered after 9.45 s |
| Same linked revision | Automatic internal NVMe startup with virtual media disconnected | Recovered after 9.44 s |

The linked build read 01 at DPCD 0x160, wrote 00, read 00 back and returned success from native link training on both boots. The receiver locked at 1920 × 1080, 60 Hz and 148.5 MHz, and the desktop retained Metal 2. Recovery after removal of AC power was not tested. Other resolutions, other connectors and full system sleep remain unqualified. The [first-login wallpaper stripes](Troubleshooting.md#hdmi-and-pikvm) are a separate issue.

## Test on removable media first

1. Start with a bootable accelerated setup and keep a separate recovery EFI. Preserve your own machine identifiers. See [Graphics and trust](Drivers.md#graphics-and-trust) before changing drivers. This change requires no additional security settings.
2. Build the patched kext as described below. In your test EFI replace the existing **WhateverXe.kext** in `EFI/OC/Kexts`. Keep its existing enabled entry after Lilu. Keep the separately installed Graphics package in place. Do not add a second copy of the kext.
3. Check the IGPU property `tgl-tc-wiring` on `PciRoot(0x0)/Pci(0x2,0x0)`. Our board uses 16 bytes of Data `01000000 60000000 00000000 00000000`. The 0x60 mask declares DDI5 and DDI6 as legacy ports. Verify your own wiring before copying this setting.
4. Append `-wex-tgl-clean-dsc` to the existing OpenCore `boot-args`. Keep `-wex-no-edp` only on a machine with no connected internal panel. The fix does not need full display tracing. For the complete AirDrop configuration on this machine the arguments were

   ```text
   revpatch=sbvmm -allow3d -disablegfxfirmware -wex-no-edp -btleadv -wex-tgl-clean-dsc
   ```

5. Validate with the matching OpenCore `ocvalidate`, boot the USB using F10, and select your installed macOS volume. Keep HDMI connected. Allow the display to resynchronize while macOS finishes booting. Confirm that an actual picture appears, then log in and verify that the desktop remains responsive.
6. After successful testing, back up the internal EFI and apply the same kext and argument there. Preserve the internal picker and boot registration settings. Eject the test drive, reboot and verify the loaded driver again. To roll back, boot your recovery EFI, restore the backed-up kext and configuration, and reboot.

## Build the tested revision

Run on macOS with the Xcode command-line tools, Git and Python 3.12. These commands build an Intel kext even when run on Apple silicon. They pin the source and dependencies used for this test.

```sh
git clone https://github.com/nkahoang/WhateverXe.git WhateverXe-NUC
cd WhateverXe-NUC
git checkout --detach 66f64639ae0b2c9d9ce76fdcb016ee6a8defce45
git clone https://github.com/acidanthera/MacKernelSDK.git
git -C MacKernelSDK checkout --detach 05094e5e88cec7caedbfb35e8449ed0db94bf95b
git clone https://github.com/acidanthera/Lilu.git build/dependencies/Lilu
git -C build/dependencies/Lilu checkout --detach e4748cc081bf060302c7d3c44a643ce1d11b7e1d
mkdir -p Lilu.kext/Contents/Resources
for part in Headers Library; do
    ln -s "$PWD/build/dependencies/Lilu/Lilu/$part" "Lilu.kext/Contents/Resources/$part"
done
python3 tools/build.py --release --output build/RELEASE
dwarfdump --uuid build/RELEASE/WhateverXe.kext/Contents/MacOS/WhateverXe
```

Use `build/RELEASE/WhateverXe.kext`. The paired graphics package here is WhateverXe Graphics 0.4.6. Do not install the separate Compat build from the output directory. Record the UUID from your build. The linker may generate a different UUID for a clean build.

## Verify the result

```sh
sysctl -n kern.bootargs
kmutil showloaded | grep -i WhateverXe
ioreg -lw0 -d1 | grep WEXTGLBootDSC
system_profiler SPDisplaysDataType
```

Match the UUID in `kmutil` with the one from `dwarfdump`. In this revision the optional `WEXTGLBootDSC` property is a sequence of 12 little-endian 32-bit words. A successful clear reports stage 15, error 0, before 1, after 0 and training 0. Stage 11 means the control was already clear. A missing report does not establish success. Check the receiver separately, since macOS listed a display as online during several failed boots.

### Read the report

Run this on macOS with Python 3. It reads the report from IORegistry and makes no changes.

```sh
python3 - <<'PY'
import re, struct, subprocess
text = subprocess.check_output(["ioreg", "-lw0", "-d1"], text=True)
m = re.search(r'"WEXTGLBootDSC" = <([a-fA-F0-9]+)>', text)
if not m:
    raise SystemExit("No DSC handoff report. Check the loaded kext, wiring and boot argument.")
raw = bytes.fromhex(m.group(1))
if len(raw) != 48:
    raise SystemExit("Unexpected report version. Check the driver source.")
names = "stage error revision downstream sink power mst dscSupport fecSupport before after training"
print(dict(zip(names.split(), struct.unpack("<12I", raw))))
PY
```

The value 255 in the before or after field means that observation is unavailable in this build. If the stage stopped before the write, keep the guard in place. Save the observed stage and the actual display behavior for diagnosis.
