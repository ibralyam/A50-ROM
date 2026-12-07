# A50-ROM

Android 15 and 16 custom ROMs for the Samsung Galaxy A50.
Every ROM is one zip. You flash it once in TWRP.

- Device: Samsung Galaxy A50 (SM-A505F, codename a50dd, Exynos 9610)
- Maintainer: @Ibralyam
- Contact: https://t.me/ibralyam

These are repacks. The ROM teams made the ROMs. I repack them to the A50, build the installer, and test the zip.

## Downloads

Go to the Releases page. Each ROM version has its own release.

<table>
  <tr>
    <td align="center"><a href="ROMS.md#lineageos-232"><img src="banners/image.jpg" alt="LineageOS 23.2" width="360" /></a></td>
    <td align="center"><a href="ROMS.md#risingos-63"><img src="banners/image%20%281%29.jpg" alt="RisingOS 6.3" width="360" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="ROMS.md#restlessos-160"><img src="banners/image%20%282%29.jpg" alt="RestlessOS 16.0" width="360" /></a></td>
    <td align="center"><a href="ROMS.md#axionos-29"><img src="banners/image%20%283%29.jpg" alt="AxionOS 2.9" width="360" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="ROMS.md#infinityx-312"><img src="banners/image%20%284%29.jpg" alt="InfinityX 3.12" width="360" /></a></td>
    <td align="center"><a href="ROMS.md#crdroid-1212"><img src="banners/image%20%285%29.jpg" alt="crDroid 12.12" width="360" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="ROMS.md#pixelos-162"><img src="banners/image%20%286%29.jpg" alt="PixelOS 16.2" width="360" /></a></td>
    <td align="center"><a href="ROMS.md#derpfestos-162"><img src="banners/image%20%287%29.jpg" alt="DerpfestOS 16.2" width="360" /></a></td>
  </tr>
  <tr>
    <td align="center"><a href="ROMS.md#project-sakura-163"><img src="banners/image%20%288%29.jpg" alt="Project Sakura 16.3" width="360" /></a></td>
    <td align="center"><a href="ROMS.md#evolutionx-114"><img src="banners/image%20%289%29.jpg" alt="EvolutionX 11.4" width="360" /></a></td>
  </tr>
</table>

| ROM | Version | Android | Google apps | Details |
| --- | --- | --- | --- | --- |
| LineageOS | 23.2 | 16 | Built in | [ROMS.md](ROMS.md#lineageos-232) |
| RisingOS | 6.3 | 15 | BiTGApps Core | [ROMS.md](ROMS.md#risingos-63) |
| RestlessOS | 16.0 | 16 | None | [ROMS.md](ROMS.md#restlessos-160) |
| AxionOS | 2.9 | 16 | BiTGApps Core | [ROMS.md](ROMS.md#axionos-29) |
| InfinityX | 3.12 | 16 | BiTGApps Core | [ROMS.md](ROMS.md#infinityx-312) |
| crDroid | 12.12 | 16 | BiTGApps Core | [ROMS.md](ROMS.md#crdroid-1212) |
| PixelOS | 16.2 | 16 | Built in | [ROMS.md](ROMS.md#pixelos-162) |
| DerpfestOS | 16.2 | 16 | Built in | [ROMS.md](ROMS.md#derpfestos-162) |
| Project Sakura | 16.3 | 16 | BiTGApps Core | [ROMS.md](ROMS.md#project-sakura-163) |
| EvolutionX | 11.4 | 16 | Built in | [ROMS.md](ROMS.md#evolutionx-114) |

## What every zip does

The installer runs these steps in order:

1. Checks the payload and every image. Nothing is written yet.
2. Writes the vendor.
3. Runs MultiDisabler.
4. Writes the system (GSI).
5. Installs the Mint KernelSU kernel.
6. Copies the KernelSU Manager APK.
7. Runs the System Resizer.
8. Installs BiTGApps (only on zips that include it).

Newer installers also add:

- A kernel choice with the volume keys, when the zip holds both kernels. Volume Up is enforcing (default). Volume Down is permissive.
- A BiTGApps choice on zips that include it. Volume Up installs it (default). Volume Down keeps the ROM vanilla.
- No key for 30 seconds picks the default.
- Live progress while images are read and written, for example `352 MB / 5.2 GB (6%)`, and a time summary for each step.
- A retry for a failed write. If `dd` fails, the installer tries busybox `dd`, then `cat`.
- A copy of `SwiftBackup.apk` in `Download`, next to `KernelSU.apk`, if the zip carries it.

## Common features

- Mint Kernel Beta (build 1413) with KernelSU (legacy)
- MultiDisabler v3.1 by Ian Macdonald. It disables FBE and encryption, vaultkeeperd, and stock recovery restore.
- Auto security patch shim for kernel compatibility
- System Resizer included
- KernelSU Manager APK included

## Quick install

1. Boot to TWRP.
2. Wipe Dalvik, System, Vendor, Cache and Data. Do not wipe internal storage.
3. Flash the zip from storage. Do not use ADB sideload.
4. Wait until you see "All done".
5. Reboot to system. The first boot takes a few minutes.

TWRP v3 is the recommended recovery. Full steps are in [INSTALL.md](INSTALL.md).

## Known issues

These do not work on these ROMs for this phone:

- Fingerprint (FOD)
- Vibration
- Ultrawide camera
- Macro camera

Each ROM has its own extra notes or issues in [ROMS.md](ROMS.md).
The fingerprint research is in its own repository: [A50-UDFPS-AOSP](https://github.com/ibralyam/A50-UDFPS-AOSP).

## Documents

| File | What it covers |
| --- | --- |
| [INSTALL.md](INSTALL.md) | Step by step install, update and checks |
| [ROMS.md](ROMS.md) | Every ROM: version, dates, features, issues |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Errors and fixes |
| [SOURCES.md](SOURCES.md) | Where each part comes from, and credits |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [RELEASE_TEMPLATE.md](RELEASE_TEMPLATE.md) | Text for each GitHub release |
| [.github/ISSUE_TEMPLATE/bug-report.md](.github/ISSUE_TEMPLATE/bug-report.md) | What to send when you report a bug |

## Related

- My own TWRP for the A50: https://github.com/ibralyam/TWRP-A50
- Fingerprint (FOD) research: https://github.com/ibralyam/A50-UDFPS-AOSP
- Profile and all projects: https://github.com/ibralyam

## Notice

You flash at your own risk. Back up your data first.
Do not redistribute these zips without credit.
