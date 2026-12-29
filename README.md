<p align="center">
  <img src="assets/banner.png" alt="SetsunaKernel — Android 16 (6.12 GKI) for TECNO Pova 5 Pro 5G (LH8n)" width="100%">
</p>

<h1 align="center">SetsunaKernel</h1>

<p align="center">
  <em>setsuna — a single fleeting moment</em><br>
  Linux <strong>6.12 GKI (<code>android16-6.12</code>)</strong> kernel for <strong>TECNO Pova 5 Pro 5G (<code>LH8n</code> / MT6833)</strong>
</p>

<p align="center">
  <a href="https://github.com/Swaggyxren/SetsunaKernel-Release/releases">
    <img src="https://img.shields.io/github/v/release/Swaggyxren/SetsunaKernel-Release?label=Latest%20Release&style=flat-square" alt="Latest Release">
  </a>
  <img src="https://img.shields.io/badge/Kernel-android16--6.12-blue?style=flat-square" alt="Kernel 6.12">
  <img src="https://img.shields.io/badge/Device-TECNO%20LH8n%20(MT6833)-informational?style=flat-square" alt="Device LH8n">
</p>

---

## Overview

| Item | Details |
| :--- | :--- |
| **Device** | TECNO Pova 5 Pro 5G (`LH8n`, Dimensity 6080 / `MT6833`) |
| **Kernel Base** | Upstream AOSP GKI `android16-6.12` (`6.12.122-android16-7-SetsunaKernel`) |
| **Toolchain** | AOSP Clang 19.0.1 (`r536225`, `+pgo +bolt +lto +mlgo`, `LLD 19.0.1`) |
| **Root** | Built-in **KernelSU-Next v3.4.2** |
| **GPU / Vendor Overlay** | Bundled 6.12 vendor modules + **Mali r49p1 (Vulkan 1.3)** via `setsuna-lh8n-vendor` |
| **Maintainer** | **xiannn** ([@Swaggyxren](https://github.com/Swaggyxren)) |

---

## Requirements

1. **Device**: Strictly **TECNO Pova 5 Pro 5G (`LH8n` / `MT6833`)**. The AnyKernel3 installer verifies both SoC and device properties and aborts on any other hardware.
2. **Active Mount Metamodule (Required)**: Because SetsunaKernel ships matching 6.12 vendor modules and Mali r49p1 userspace as a systemless overlay (`setsuna-lh8n-vendor`), you **must** have an active mount backend installed and enabled before flashing:
   - KernelSU / KernelSU-Next with a metamodule (`meta-overlayfs`, `meta-magic_mount-rs`, or `hybrid_mount`), **or**
   - Magisk.
   - *The installer checks for an active metamodule/Magisk before touching any partition and aborts if none is found.*
3. **Backup**: Always back up your current `boot`, `vendor_boot`, and `dtbo` partitions before flashing.

---

## Installation

1. Install and enable a KernelSU metamodule (e.g. `meta-overlayfs`, `meta-magic_mount-rs`, or `hybrid_mount`) and reboot once so it is active.
2. Download the latest `SetsunaKernel-LH8n-6.12-*.zip` from the [**Releases**](https://github.com/Swaggyxren/SetsunaKernel-Release/releases) page *(coming soon)*.
3. Flash the zip in **KernelSU-Next Manager** (or a compatible AnyKernel3 flasher).
   - The installer replaces the kernel image in `boot` (preserving your existing ramdisk), flashes `vendor_boot` and `dtbo`, and installs/updates the `setsuna-lh8n-vendor` overlay module.
4. Reboot.

---

## Reverting to Stock / Previous Kernel

1. Restore your backed-up `boot`, `vendor_boot`, and `dtbo` images (via `fastboot` or your recovery/flasher).
2. Remove or disable the `setsuna-lh8n-vendor` module in KernelSU-Next Manager (or delete `/data/adb/modules/setsuna-lh8n-vendor`).
3. Reboot.

---

## Credits

- **AOSP / Linux** kernel maintainers for `android16-6.12`
- **KernelSU-Next** developers
- **osm0sis** for AnyKernel3
- **Naze** for the initial LH8n 6.6 kernel port that this 6.12 upgrade builds on
- **vlxlxlv** for the A13/5.10 `fuelgauged` compatibility patch
- Testers and the TECNO `LH8n` / MT6833 community
