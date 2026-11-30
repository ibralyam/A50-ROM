# ROM List

All ROMs are repacked for the Samsung Galaxy A50 (`a505f`). Dates use `YYYY-MM-DD`.

| ROM | Version | Android | Built | Published | Project |
| --- | --- | --- | --- | --- | --- |
| LineageOS | 23.2 | 16 (QPR2) | 2026-11-01 | 2026-11-08 | #1 |
| RisingOS | 6.3 | 15 (QPR2) | 2026-11-06 | 2026-11-10 | #2 |
| RestlessOS | 16.0 | 16 (QPR2) | 2026-11-11 | 2026-11-12 | #3 |
| AxionOS | 2.9 | 16 (QPR2) | 2026-11-12 | 2026-11-12 | #4 |
| InfinityX | 3.12 | 16 (QPR2) | 2026-11-13 | 2026-11-13 | #5 |
| crDroid | 12.12 | 16 (QPR2) | 2026-11-13 | 2026-11-14 | #6 |
| PixelOS | 16.2 | 16 (QPR2) | 2026-11-14 | 2026-11-15 | #7 |
| DerpfestOS | 16.2 | 16 (QPR2) | 2026-11-15 | 2026-11-15 | #8 |
| Project Sakura | 16.3 | 16 (QPR2) | 2026-11-16 | 2026-11-16 | #9 |
| EvolutionX | 11.4 | 16 (QPR0) | 2026-11-17 | 2026-11-18 | #10 |

## Common to All ROMs

- **Repacker:** `@Ibralyam`
- **Base & Core:** Mint Kernel Beta (build 1413) with KernelSU (legacy), MultiDisabler v3.1 by Ian Macdonald (disables FBE/encryption, vaultkeeperd, stock recovery restore), auto security patch shim, System Resizer
- **Write fallback (newer builds):** `dd` → busybox `dd` → `cat`
- **Common bugs:** Fingerprint (FOD), vibration, ultrawide camera, macro camera
- **General notes:** Better to use TWRP v3 (3.7.0); first boot takes a few minutes

### Flashing Guide

1. Boot to TWRP.
2. Wipe Dalvik, System, Vendor, Cache, and Data. Do not wipe internal storage.
3. Flash the zip from storage (do not use ADB sideload).
4. Wait until it says "All done".
5. No manager icon? Install `KernelSU.apk` or check `/storage/emulated/0/Download/`.

---

## LineageOS 23.2

![Banner](banners/image.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #1 · **Built:** `2026-11-01` · **Published:** `2026-11-08`
- **Upstream GSI:** `2026-09-15` · **GSI Maintainer:** `Ohotnik.88` (Unofficial) · **Security Patch:** August 2026
- **Variants:** EROFS & EXT4
- **Downloads:** ROM · TWRP 3.7.0 · KernelSU Manager
- **Features:**
  - GSI-based, Gapps build
  - KernelSU Manager copied to `/data/app`
  - Google TTS crash fix (experimental)
- **Notes:**
  - First project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KernelSU Manager, MultiDisabler see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## RisingOS 6.3

![Banner](banners/image%20%281%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 15 (QPR2) · **Project:** #2 · **Built:** `2026-11-06` · **Published:** `2026-11-10`
- **Upstream GSI:** `6.3-Celestia` (March 2025 AOSP sync, TrebleDroid / ponces patches) · **GSI Maintainer:** `Unknown`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - RisingOS Settings
  - Quick Settings widgets (media, Wi-Fi/Bluetooth, personalization shortcuts, Gemini), light mode QS by default, notification corner radius customization
  - Gapps build (BiTGApps ROAR, A15)
  - KSU Manager copied to `/data/app`
- **Notes:**
  - Second project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## RestlessOS 16.0

![Banner](banners/image%20%282%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #3 · **Built:** `2026-11-11` · **Published:** `2026-11-12`
- **Upstream GSI:** `2026-06-22` (`202606221712`, based on GrapheneOS `2026061600`) · **GSI Maintainer:** `Cawilliamson` (Official)
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - GrapheneOS-based GSI
  - Includes bootanimation install and `EntryService` foreground service crash-loop fixes
- **Extra issues:**
  - No verified boot, no Auditor, USB protection does not work
  - `hardened_malloc` is replaced by Scudo, and more
- **Notes:**
  - Third project
  - Not better for daily use; not as secure as real GrapheneOS
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## AxionOS 2.9

![Banner](banners/image%20%283%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #4 · **Built:** `2026-11-12` · **Published:** `2026-11-12`
- **Upstream GSI:** `2026-11-09` (`20261109`) · **GSI Maintainer:** `itisFarzin` (Unofficial)
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Gapps build (BiTGApps Core, A16)
  - KSU Manager copied to `/data/app`
- **Notes:**
  - Fourth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## InfinityX 3.12

![Banner](banners/image%20%284%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #5 · **Built:** `2026-11-13` · **Published:** `2026-11-13`
- **Upstream GSI:** `2026-09-18` (`tdgsi_arm64_ab`) · **GSI Maintainer:** `Doze-off`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Infinity Suite & Gapps build (BiTGApps Core, A16)
  - Setup wizard already skipped
- **Notes:**
  - Fifth project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## crDroid 12.12

![Banner](banners/image%20%285%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #6 · **Built:** `2026-11-13` · **Published:** `2026-11-14`
- **Upstream GSI:** `2026-09-22` (signed Treble GSI) · **GSI Maintainer:** `Doze-off` (Unofficial)
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - crDroid Settings & Gapps build (BiTGApps Core, A16)
  - Compressed APEX enabled, Vulkan disabled / trimmed features for better legacy vendor compatibility, jemalloc display allocator revert (fixes boot hang), default 120Hz game frame rate cap, and LMK tweaks
  - Treble App handlers for scroll-boost, Axion props, A2DP identity address toggle, and safe media volume bypass
- **Notes:**
  - Sixth project
  - Optional Treble App tweaks (`Treble app -> Misc`): enable `axion props` and reboot; if Wi-Fi/internet firewall issues occur on legacy kernels, toggle `Universal legacy-kernel BPF fallback`; for hotspot or Private DNS issues, set APN protocol to IPv4 only
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## PixelOS 16.2

![Banner](banners/image%20%286%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #7 · **Built:** `2026-11-14` · **Published:** `2026-11-15`
- **Upstream GSI:** `2026-05-10` (`20260510`, synced with MisterZTR/Lineageos_gsi, PixelOS May Update) · **GSI Maintainer:** `Linx 3141` (Unofficial)
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - PixelOS build (built-in Gapps)
- **Notes:**
  - Seventh project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## DerpfestOS 16.2

![Banner](banners/image%20%287%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #8 · **Built:** `2026-11-15` · **Published:** `2026-11-15`
- **Upstream GSI:** `2026-07-19` · **GSI Maintainer:** `Doze-off`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - DerpfestOS Settings, Gapps build
  - Includes LMK tweaks, AIDL composer crash fix, `netbpfload` fix, and Treble App handlers for scroll-boost and Axion props
- **Notes:**
  - Eighth project, so please report bugs kindly
  - If hotspot or Private DNS does not work, set APN protocol to IPv4 only
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## Project Sakura 16.3

![Banner](banners/image%20%288%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR2) · **Project:** #9 · **Built:** `2026-11-16` · **Published:** `2026-11-16`
- **Upstream GSI:** `2026-08-12` · **GSI Maintainer:** `Doze-off` (Unofficial)
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Sakura Settings, Gapps build (BiTGApps Core)
  - Includes LMK tweaks, NetworkStats BPF fallback toggle, A2DP identity address toggle, safe media volume bypass, and Treble App handlers for traffic indicator fix, scroll-boost, and Axion props
- **Notes:**
  - Ninth project, so please report bugs kindly
  - Optional Treble App tweaks (`Treble app -> Misc`): enable `Traffic indicator fix` or `axion props` and reboot
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## EvolutionX 11.4

![Banner](banners/image%20%289%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 (QPR0) · **Project:** #10 · **Built:** `2026-11-17` · **Published:** `2026-11-18`
- **Upstream GSI:** `2025-11-09` (Unofficial) · **GSI Maintainer:** `Unknown` · **Security Patch:** November 2025
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Evolver, Gapps build
- **Notes:**
  - Tenth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)
