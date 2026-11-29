# ROM List

All ROMs are repacked for the Samsung Galaxy A50 (`a505f`). Dates use `YYYY-MM-DD`.

| ROM | Version | Android | Built | Published | Project |
| --- | --- | --- | --- | --- | --- |
| LineageOS | 23.2 | 16 | 2026-11-01 | 2026-11-08 | #1 |
| RisingOS | 6.3 | 15 | 2026-11-06 | 2026-11-10 | #2 |
| RestlessOS | 16.0 | 16 | 2026-11-11 | 2026-11-12 | #3 |
| AxionOS | 2.9 | 16 | 2026-11-12 | 2026-11-12 | #4 |
| InfinityX | 3.12 | 16 | 2026-11-13 | 2026-11-13 | #5 |
| crDroid | 12.12 | 16 | 2026-11-13 | 2026-11-14 | #6 |
| PixelOS | 16.2 | 16 | 2026-11-14 | 2026-11-15 | #7 |
| DerpfestOS | 16.2 | 16 | 2026-11-15 | 2026-11-15 | #8 |
| Project Sakura | 16.3 | 16 | 2026-11-16 | 2026-11-16 | #9 |
| EvolutionX | 11.4 | 16 | 2026-11-17 | 2026-11-18 | #10 |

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

- **Android:** 16 · **Project:** #1 · **Built:** `2026-11-01` · **Published:** `2026-11-08`
- **Variants:** EROFS & EXT4
- **Downloads:** ROM · TWRP 3.7.0 · KernelSU Manager
- **Features:**
  - GSI-based, Gapps build
  - KernelSU Manager copied to `/data/app`
  - Google TTS crash fix (experimental)
- **Notes:**
  - First project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KernelSU Manager, MultiDisabler — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## RisingOS 6.3

![Banner](banners/image%20%281%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 15 · **Project:** #2 · **Built:** `2026-11-06` · **Published:** `2026-11-10`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - RisingOS Settings
  - Gapps build (BiTGApps ROAR, A15)
  - KSU Manager copied to `/data/app`
- **Notes:**
  - Second project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## RestlessOS 16.0

![Banner](banners/image%20%282%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #3 · **Built:** `2026-11-11` · **Published:** `2026-11-12`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - GrapheneOS-based GSI
- **Extra issues:**
  - No verified boot, no Auditor, USB protection does not work
  - `hardened_malloc` is replaced by Scudo, and more
- **Notes:**
  - Third project
  - Not better for daily use; not as secure as real GrapheneOS
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## AxionOS 2.9

![Banner](banners/image%20%283%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #4 · **Built:** `2026-11-12` · **Published:** `2026-11-12`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Gapps build (BiTGApps Core, A16)
  - KSU Manager copied to `/data/app`
- **Notes:**
  - Fourth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## InfinityX 3.12

![Banner](banners/image%20%284%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #5 · **Built:** `2026-11-13` · **Published:** `2026-11-13`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Infinity Suite & Gapps build (BiTGApps Core, A16)
  - Setup wizard already skipped
- **Notes:**
  - Fifth project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## crDroid 12.12

![Banner](banners/image%20%285%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #6 · **Built:** `2026-11-13` · **Published:** `2026-11-14`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - crDroid Settings & Gapps build (BiTGApps Core, A16)
- **Notes:**
  - Sixth project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## PixelOS 16.2

![Banner](banners/image%20%286%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #7 · **Built:** `2026-11-14` · **Published:** `2026-11-15`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - PixelOS build
- **Notes:**
  - Seventh project
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## DerpfestOS 16.2

![Banner](banners/image%20%287%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #8 · **Built:** `2026-11-15` · **Published:** `2026-11-15`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - DerpfestOS Settings, Gapps build
- **Notes:**
  - Eighth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## Project Sakura 16.3

![Banner](banners/image%20%288%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #9 · **Built:** `2026-11-16` · **Published:** `2026-11-16`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Sakura Settings, Gapps build (BiTGApps Core)
- **Notes:**
  - Ninth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)

---

## EvolutionX 11.4

![Banner](banners/image%20%289%29.jpg)

<details>
<summary>Screenshots</summary>

![Screenshot](<screenshot-url>)

</details>

- **Android:** 16 · **Project:** #10 · **Built:** `2026-11-17` · **Published:** `2026-11-18`
- **Downloads:** ROM · TWRP 3.7.0 · KSU Manager
- **Features:**
  - Evolver, Gapps build
- **Notes:**
  - Tenth project, so please report bugs kindly
- **SHA-256:** `<paste hash here>`
- **Source:** Vendor, GSI, Kernel, KSU Manager, MultiDisabler, System Resizer — see [SOURCES.md](https://github.com/ibralyam/A50-ROM/blob/main/SOURCES.md) · [↑ Top](#rom-list)
