# GFX100RF `1.14` Custom Firmware — Easy Install Guide

This guide walks you through installing **CNSd**, **CNSn**, **Kodak Portra 400** (on the `SEPIA` slot), **102MP NEON Halation** (`HALATION / SKIN`), and the **35mm-cassette Camera Reel icons** on a Fujifilm **GFX100RF running firmware `1.14`**.

No copyrighted Fujifilm firmware files are included in this repository — the installer builds everything locally from Fujifilm's own official `GXUP0008.DAT` (`1.14`) file.

---

## What You Need
1. A **Fujifilm GFX100RF** already on official firmware **`1.14`** (hold `DISP/BACK` while turning the camera ON to check).
2. A **good USB-C data cable** (not a charge-only cable) and a Mac (or Linux/Windows PC with Python + `uv`).
3. Fujifilm's official **GFX100RF `1.14` firmware file (`GXUP0008.DAT`)** downloaded into your `Downloads` folder (needed for permanent install or stock restore; *not* needed for `[1] Try in RAM`).

---

## Step 1: Prepare Your Camera
Set these two options in your GFX100RF menu before plugging in USB-C:
1. **WRENCH → POWER MANAGEMENT → AUTO POWER OFF → `OFF`**
2. **WRENCH → CONNECTION SETTING → USB MODE → `USB RAW CONV./BACKUP RESTORE`**
3. Charge the battery to **50%+** and leave the camera **ON** on the **live shooting screen** (not Playback or Menu).

---

## Step 2: Open the Mac App (No Terminal or GitHub Required)
1. Download **`GFX100RF-Modder-v2-arm64.dmg`** from **[GitHub Releases](https://github.com/dustyFski/gfx100rf-modder/releases/latest)** and double-click it.
2. Drag **`GFX100RF Modder.app`** into your **Applications** folder (or Desktop) and double-click it.
3. **First-time macOS security notice:** Because this free open-source app is not signed with a paid Apple Developer certificate, macOS may show *"Apple could not verify GFX100RF Modder.app"*. Click **Done**, open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway** once.

*(Prefer Terminal? You can also double-click `install_gfx100rf.command` from a repo checkout.)*

---

## Step 3: Choose an Option
The installer walks you through everything in plain English:

- **`[1] Try safely in RAM first` (~3 seconds, 0 permanent changes):**
  Loads `PORTRA 400`, `CNSd`/`CNSn`, and `< 80 ms` 102MP Halation into temporary memory only. Unplug USB-C (keep the camera ON) and test-shoot! Turning the camera OFF resets everything back to stock.
- **`[2] Install permanently` (~10 minutes):**
  - Automatically finds and verifies your `GXUP0008.DAT` (`1.14`).
  - Automatically backs up all 16 original sectors from your camera before writing a single byte.
  - Flashes all 16 sectors and verifies a full 128 KiB readback checksum on every single sector.
  - **Do not unplug or power off the camera while writing.**
- **`[3] Restore to 100% stock` (~10 minutes):**
  Restores all 16 sectors straight back to original Fujifilm `1.14` at any time.

---

## Step 4: Power-Cycle & Shoot
Once the installer says **SUCCESS**, unplug USB-C and turn your GFX100RF **OFF → ON**:
- **`PRO Neg. Std`** → **`CNSd`** (CineStill 800T Day)
- **`PRO Neg. Hi`** → **`CNSn`** (CineStill 800T Night)
- **`SEPIA`** → **`PORTRA 400`** (Kodak Portra 400)
- **`HALATION / SKIN`** (`OFF` / `WEAK` / `STRONG`):
  - On **`CNSd`** and **`CNSn`**: adds ultra-fast (`< 80 ms`) 635nm red-orange CineStill 800T halation.
  - On **`PORTRA 400`** and all stock film simulations: preserves stock Smooth Skin Effect.
