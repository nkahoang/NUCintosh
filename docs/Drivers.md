# From first desktop to AirDrop

[Overview](../README.md) · [Load order](Configuration.md#kernel-load-order) · [Pinned downloads](Sources.md) · [Rollback](Recovery.md)

Keep the tested EFI on a separate boot device. Make each change in a working copy, validate it, then boot that copy. The USB and NVMe have separate configurations. Once booting internally, editing the USB has no effect on the internal boot.

| Stage | Add to the previous stage | Checkpoint |
|---|---|---|
| Basic | Base rows in the load-order table | Desktop with unaccelerated graphics |
| Graphics | AMFIAnchor, its injector, WhateverXe and the separate Graphics package | Metal 2, responsive UI |
| Wireless | IntelBluetoothFirmware, IntelBTPatcher, BlueToolFixup and ForbiddenItlwm | Wi-Fi DHCP and Bluetooth On |
| Internal boot | Same wireless drivers, [NVMe boot settings](Recovery.md#internal-picker) | Boot without the USB installer |
| Ethernet | AppleIGC only | Driver owns the I225-V, valid DHCP lease |
| AirDrop | Replace IntelBTPatcher with BTLEAdvFixup, change one boot flag | AWDL listener, then real transfers |

These are milestones. You can stop at any stage or skip Ethernet. Always retain your existing private PlatformInfo. All flags below belong in `boot-args` in [the Apple NVRAM namespace](Configuration.md#base-configuration).

## Graphics and trust

For a NUC11PAHi5 that boots with acceleration but loses its rear HDMI signal, follow the [HDMI recovery guide](HDMI.md) after completing this section. The stock setup remains the baseline for the steps below.

[WhateverXe 0.9.0](https://github.com/b00t0x/WhateverXe/releases/tag/0.9.0) adapts the Tiger Lake graphics stack. The matching [WhateverXe Graphics 0.4.6](https://github.com/b00t0x/WhateverXe-Graphics) package installs files under `/Library` and rebuilds the auxiliary kernel collection. The EFI kext alone did not deliver acceleration.

> **Security trade-off.** The tested setup uses `csr-active-config` Data `03080000` (0x803). On this NUC the OS reported kext signing and filesystem protections disabled. [AMFIAnchor](https://github.com/b00t0x/AMFIAnchor) leaves AMFI active but extends platform trust to the injected third-party signing hierarchy across the system. The installer is unsigned and unnotarized. Decide whether to accept that risk before proceeding. Keep sensitive accounts and private data off an experimental build.

1. Enable the Graphics rows in the load order. Use the codeless AMFIAnchorInjector from the upstream source tree. Leave WhateverGreen out. Keep AppleIGC off for now.
2. Set the SIP value above, retaining `csr-active-config` in NVRAM Delete. Set the complete boot arguments to:

   ```text
   revpatch=sbvmm -allow3d -disablegfxfirmware -wex-no-edp
   ```

3. For the tested HDMI wiring, under `DeviceProperties → Add → PciRoot(0x0)/Pci(0x2,0x0)` add `tgl-tc-wiring` as 16 bytes of Data, `01000000 60000000 00000000 00000000`. This is based on [the same NUC model](https://github.com/b00t0x/WhateverXe/issues/367). The setup has no internal eDP panel. Leave `device-id` alone.
4. With IGD minimum memory at **128 MB**, omit the stolen-memory patch and `-igfxdvmt`. The separate upstream workaround for a fixed **60 MB** allocation uses `-igfxdvmt`, `framebuffer-patch-enable` Data `01000000` and `framebuffer-stolenmem` Data `0000C003`. We did not need it.
5. Validate, reboot via OpenCore and choose the **installed NVMe system**. Confirm the OS, loaded kexts and active signing anchor before installing the package.

```sh
sw_vers
csrutil status
kmutil showloaded | grep -Ei 'Lilu|AMFIAnchor|WhateverXe'
ioreg -r -c AMFIAnchor -l | grep -E 'InstallStatus|LoadedAnchors'
```

Expect `InstallStatus` of 1 and the intended b00t0x anchor. A `kmutil` message about falling back to the release variant is informational. Stop if the actual kexts or anchor are missing.

On the NUC only, from the directory containing the package, verify its digest before running it. The target `/` means the currently running system.

```sh
echo '70d5045937c3d34dabf6c5b7faf001bec904f6c64b6c1d4d0d350bea62200933  WhateverXe-Graphics-0.4.6.pkg' | shasum -a 256 -c - &&
  sudo installer -pkg "$PWD/WhateverXe-Graphics-0.4.6.pkg" -target /
```

Resolve any installation error before restarting. After a successful install restart through OpenCore. Run `system_profiler SPDisplaysDataType` and check for Iris Xe and Metal. We saw Metal 2 at 3440 × 1440 and a large improvement in desktop responsiveness. [HDMI signal loss](Troubleshooting.md#hdmi-and-pikvm) can still occur.

Switching to the Basic EFI disables the extra boot components. It does not uninstall the graphics package. Follow the [matching uninstall procedure](https://github.com/b00t0x/WhateverXe-Graphics#uninstall) for removal.

## USB map

The [starting map](Sources.md) uses two controllers. The numbers are physical controller port numbers, which can differ from the HS/SS labels in the plist.

| Port | XHCI USB 2 | USB 3 controller and port |
|---|---:|---|
| Front USB-A | 1 | XHCI 13 |
| Rear upper USB-A | 3 | XHCI 15 |
| Rear lower USB-A | 2 | XHCI 16 |
| Front USB-C | 7 | TXHC 5 |
| Rear USB-C | 6 | TXHC 2 |
| Internal Bluetooth | 10 | USB 2 only, connector 255 |

The PCI report showed XHCI `8086:A0ED` and TXHC `8086:9A13`. Verify your own ports with `ioreg -p IOUSB -w0`, checking USB 2 and USB 3 separately. The internal Bluetooth device appeared on HS06, which the map assigns to port 10. Keep the map under the 15-enabled-port limit per controller.

## Wi-Fi and Bluetooth

The [Tahoe build](https://github.com/retropineaple/ForbiddenItlwm/blob/v0.8.0-alpha.2/docs/INSTALL.md) of ForbiddenItlwm 0.8.0-alpha.2 recognizes build 25G450 and the AX201-class PCI ID. This is experimental kernel software. Use its native Wi-Fi menu. Do not combine it with itlwm, AirportItlwm, legacy Skywalk replacements or OCLP wireless root patches.

1. Enable IntelBluetoothFirmware 2.5.0, IntelBTPatcher 2.5.0, BlueToolFixup 2.7.3 and ForbiddenItlwm in the order shown in the [configuration table](Configuration.md#kernel-load-order). Use only BlueToolFixup from BrcmPatchRAM. Leave IntelBluetoothInjector out.
2. Add these two variables as Data in the Apple NVRAM namespace. Also include both names in its Delete array. Keep the existing boot and SIP entries.

   | Key | Hex value |
   |---|---|
   | bluetoothExternalDongleFailed | `00` |
   | bluetoothInternalControllerInfo | `0000000000000000000000000000` (14 bytes) |

3. Append `-itlawdloff` to the graphics boot arguments. Leave BTLEAdvFixup disabled for this first wireless boot.
4. Shut down fully, wait a few seconds and power up. Turn Wi-Fi on and join the network in System Settings. Pair a Bluetooth accessory to test actual use.

```sh
networksetup -listallhardwareports
networksetup -getinfo Wi-Fi
system_profiler SPBluetoothDataType
kmutil showloaded | grep -Ei 'ForbiddenItlwm|IntelBluetoothFirmware|IntelBTPatcher|BlueToolFixup'
```

On this machine the USB adapter was en1 and Wi-Fi was en2. Identify yours before substituting interface names. After one join error the NUC still had a valid Wi-Fi lease. A connection to the Wi-Fi address and gateway pings bound to en2 both succeeded. Bluetooth changed from an inactive placeholder to an active USB controller.

## Onboard Ethernet

An ASIX AX88179A adapter provided a fallback while the built-in interface was unreliable. The native AppleEthernetE1000 driver showed link but a self-assigned `169.254.x.x` address. Connecting the cable also coincided with a freeze.

1. Keep a known-good Wi-Fi boot profile. Leave the onboard cable unplugged and enable AppleIGC v1.9, which identifies itself as 1.9d2. The tested config retained `DisableIoMapper = true`.
2. Reboot and confirm the actual interface is attached beneath AppleIGC.

   ```sh
   kmutil showloaded | grep -i AppleIGC
   ioreg -r -c AppleIGC -w0 -d 2 | grep -E 'CFBundleIdentifier|\+-o en'
   ```

3. Save work before inserting the cable. Check the link and DHCP, adapting the interface name.

   ```sh
   ifconfig en0 | grep -E 'inet |media:|status:'
   ipconfig getpacket en0 | grep -E 'lease_time|server_identifier|router '
   route -n get default | grep interface
   netstat -ibn -I en0
   ```

4. Verify SSH from a second machine to the wired address. Check the return route and keep Wi-Fi available. The link negotiated 2500Base-T full duplex. That is the negotiated rate, not a throughput benchmark.

The system also froze on a profile with AppleIGC disabled. We cannot assign all freezes to networking. See [Tahoe driver reports](https://github.com/SongXiaoXi/AppleIGC/issues/35) and the [proposed RX fix](https://github.com/SongXiaoXi/AppleIGC/pull/42). Revert to the Wi-Fi profile and disconnect the cable if the wired trial is unstable.

## AirDrop

**AirDrop worked on this NUC** with the AX201, Tahoe 26.7.5 (25G450), ForbiddenItlwm 0.8.0-alpha.2 and BTLEAdvFixup 0.9.15. We confirmed it in actual use after rebooting. We did not benchmark transfers or qualify every device and direction.

Start with working Wi-Fi and Bluetooth. The last profile kept AppleIGC enabled. To test AirDrop over Wi-Fi alone leave AppleIGC disabled.

1. Back up the working pre-AirDrop configuration.
2. **Disable IntelBTPatcher.** Enable the Tahoe build of BTLEAdvFixup 0.9.15 after BlueToolFixup and before ForbiddenItlwm. [Loading both patchers can panic the kernel](https://github.com/retropineaple/ForbiddenItlwm/blob/v0.8.0-alpha.2/docs/INSTALL.md).
3. Remove `-itlawdloff`. Add `-btleadv`. The complete boot arguments on the accelerated system were:

   ```text
   revpatch=sbvmm -allow3d -disablegfxfirmware -wex-no-edp -btleadv
   ```

   If using the [patched HDMI build](HDMI.md), keep `-wex-tgl-clean-dsc` when updating these arguments.

4. Validate, reboot and log in. Leave Bluetooth and Wi-Fi on, even if the default route is Ethernet. Give the driver a minute to start.

```sh
sysctl -n kern.bootargs
kmutil showloaded | grep -Ei 'IntelBTPatcher|BTLEAdvFixup|BlueToolFixup|ForbiddenItlwm'
ifconfig awdl0
ioreg -l -w0 | grep -E '"ItlwmAWDL(InterfaceBuild|BuildCheck)"|"ITLAWDLCoex(Added|Channel|CountryLearned|PeerSyncFrames|TxOK|TxSubmitErrors)"'
```

After reboot, we observed `awdl0` up, `ItlwmAWDLBuildCheck = verified`, `ITLAWDLCoexAdded = Yes`, and increasing peer sync frames. Our listener used channel 149. Channel choice varies by region. These checks only prove the interface and listener started.

Open Finder → AirDrop on both devices, temporarily allow Everyone where appropriate, send a small file each way and compare its contents. Restore your usual receiving policy afterward. Test the actual devices you intend to use. [Upstream troubleshooting](https://github.com/retropineaple/ForbiddenItlwm/blob/v0.8.0-alpha.2/docs/TROUBLESHOOTING.md) covers visibility and stalled transfers.

**Before macOS updates**, boot once with the pre-AirDrop profile, including IntelBTPatcher and `-itlawdloff`, with BTLEAdvFixup disabled and no `-btleadv` flags. Check the graphics and wireless projects for support for the new build first.
