# Pixel 6 (`oriole`) Pre-Build Research Dossier

**Date:** 2026-12-20  
**Target:** Google Pixel 6 (`oriole`, SKU `GB7N6`, rev `MP1.0`)  
**Base fork:** `safuapy/pixelios-kernel-oriole` (fork of `PixOS-Project/pixelios-kernel`, Tensor G1 / `gs101`)  
**Tracker page:** <https://hackios.appaiproxy.com/device/pixel-6>  
**Rule:** Zero device changes made. Bootloader is locked; nothing has been unlocked, wiped, flashed, or booted on `oriole`.

Tags used in this document:
- **`[obs]`** — directly observed via read-only `adb` / host command on 2026-12-20 (no serial, IMEI, or carrier/region stored)
- **`[src]`** — read verbatim from a cited upstream source file
- **`[unknown]`** — cannot be determined without unlocking, root, or a live FDT probe
- **`[blocker]`** — must be resolved before building/booting

---

## 1. Executive Summary

- `EmoticonYT/ios-oriole` (listed as the primary `pixel-6` repo on the iOSOnAnd tracker) currently contains **no Pixel 6 code** — it is a fork of `oosexgang/hakios-xnu-kernel` (POCO X5 Pro 5G / `redwood`, SM7325) with only `README.md` replaced by `"pixel 6 ios soon..."` (commit `3477d52`, 2026-12-12). `[obs]`
- `PixOS-Project/pixelios-kernel` (Pixel 6a / `bluejay`) gates its entire SoC shim, GPU, touch, Wi-Fi, BT, ACPM, UFS, and USB stack on **`SOC_GS101`**, not `BOARD_BLUEJAY`. `[src]`
- Every checked `oriole` peripheral DTS node (`gpio-keys`, `spitouch`/FTM5, `pcie_1`/BCM4389 WLAN, `btbcm`/UART16, framebuffer layout, `max77759` fuel gauge/charger, `s2mpg11` thermal) matches `bluejay` / `soc/google/gs101/soc.json` closely — **except** RAM size (8 GiB vs 6 GiB), panel driver (`s6e3fc3` 60/90 Hz vs `s6e3fc3_6a` 60 Hz), audio amps (`cs35l41_l`/`cs35l41_r`), haptic codec (`cs40l2x`), firmware filenames (`ftm5_fw_o6.ftb`), and the **Android 17 bootloader (`slider-17.0-15681480`)**. `[obs][src]`
- **Three real blockers before a one-shot build:**
  1. `[blocker]` **Mac disk space:** Only **5.8 GiB free** on `/System/Volumes/Data` (99% used). Building XNU + IPSW extraction + root image needs ~15–25+ GiB free.
  2. `[blocker]` **Host toolchain:** Missing `aarch64-elf-gcc` / `aarch64-none-elf-gcc`, `7z`/`7zz`, and `qemu-system-aarch64`. Host has **Xcode 26.0.1** (macOS 15.6.1 x86_64); PixOS CI builds XNU on **Xcode 15.0.1** (use CI `.github/workflows/xnu.yml` or pinned Linux local build).
  3. `[blocker]` **Hardcoded `bluejay` guards in PixOS host scripts** (`tools/phone`, `tools/phone-state`, `tools/abl-dmesg`, `tools/to-fastboot.sh`, `tools/fflash-userdata.sh`, `tools/probe-run`, `tools/xrun` default) — intentional safety checks that currently refuse `oriole` until parameterized with `BOARD` / `--board`.

---

## 2. Live Device Snapshot (Read-Only `adb`)

- **Model / Codename / SKU / Rev:** Pixel 6 / `oriole` / `GB7N6` (non-Verizon SKU) / `MP1.0` `[obs]`
- **OS / Build:** Android 17 (`CP3A.261005.002.A1`, SDK `37`, security patch `2026-10-05`) `[obs]`
- **Kernel:** `6.1.162-android14-11-g9dd05ae3a1de-ab16261587` `[obs]`
- **Bootloader:** `slider-17.0-15681480`, active slot `_b` `[obs]`
- **Lock state:** **LOCKED** (`ro.boot.flash.locked=1`, `ro.boot.verifiedbootstate=green`, `ro.boot.vbmeta.device_state=locked`) `[obs]`
  - Anti-rollback rule (`docs/SAFETY.md`): **never flash a factory image older than `slider-17.0-15681480`**.
  - `sys.oem_unlock_allowed` was empty without elevated privileges; verify **Developer options → OEM unlocking** manually before planning an unlock. `[unknown]`
- **RAM:** `8GiB,Samsung,LPDDR5,0108` (`MemTotal: 7787844 kB`) `[obs]`
- **Storage:** `128GB,Kioxia` UFS at `14700000.ufs` (`/data` `dm-61`: 110G total, 84G used, 26G free) `[obs]`
- **Display:** `1080×2400` @ 420 dpi, `panel-samsung-s6e3fc3`, modes 60 / 90 Hz `[obs]`
- **Input / SPI:** `fts` (`google_touchscreen`), `spi11.0`, `gpio_keys`, `goodix_fingerprint` `[obs]`
- **GPU / BT:** `ro.hardware.egl=mali`, `vendor.mali.platform_agt_frequency_khz=24576`, `init.svc.bcmbtlinux=running` `[obs]`
- **Unreadable without root/unlock:** `/proc/iomem`, `/sys/firmware/fdt`, `/vendor/firmware/fw_bcmdhd*`, `sys.oem_unlock_allowed`. `[obs]`

---

## 3. Subsystem Comparison: `oriole` (Pixel 6) vs `bluejay` (Pixel 6a)

Sources cited below:
- **ML** = mainline Linux `torvalds/linux` `arch/arm64/boot/dts/exynos/google/`
- **GS** = Google `android.googlesource.com/kernel/devices/google/gs101` (`android-gs-raviole-6.1-android16`)
- **RV** = Google `android.googlesource.com/kernel/devices/google/raviole` (`android-gs-raviole-6.1-android16`)
- **BJ** = Google `android.googlesource.com/kernel/devices/google/bluejay` (`android-gs-bluejay-6.1-android16`)

| Subsystem | `oriole` (Pixel 6) | `bluejay` (Pixel 6a) | Carry-over? | Source |
|---|---|---|---|---|
| **SoC / Timer / UFS** | `gs101`, `24576 kHz`, `14700000.ufs` | Same | **Yes** | `[obs]` + `soc/google/gs101/soc.json` |
| **DRAM** | **8 GiB** LPDDR5 | **6 GiB** (`0x80000000` + `0x880000000` 4 GiB) | **No — must measure live FDT** | `[obs]` vs `bluejay/board.json` |
| **ABL Reserved / USB DMA** | DTS: `abl@f8800000` **32 MiB** (`0x02000000`) | Live FDT (`16.3`): `abl@f8800000` **16 MiB** (`0x01000000`) | **Must re-measure on `slider-17.0-15681480`** | `[src]` GS `dts/gs101-rmem.dtsi` |
| **Framebuffer** | `0xfac00000`, `1080×2400`, stride `4320`, `a8r8g8b8` | Same | **Expected yes (confirm on `17.0`)** | `[src]` ML `gs101-oriole.dts` |
| **Display Panel** | `samsung,s6e3fc3` (60/90 Hz, `vddi` always-on `PP1850_SA`, `m_ldo22_reg` 3.025 V) | `samsung_s6e3fc3_6a` (60 Hz) | ABL init carries over; 90 Hz not driven | `[src]` RV `dts/gs101-oriole-display.dtsi` + `[obs]` |
| **Keys (`gpio-keys`)** | Power `gpa10-1`, Vol+ `gpa8-1`, Vol− `gpa7-3`, active-low (`0xf`) | Identical | **Yes (1:1)** | `[src]` ML `gs101-pixel-common.dtsi` & GS `dts/gs101-common.dtsi:46-68` |
| **Touch (`fts` / FTM5)** | `st,fts`, chip ID `0x36 0x48`, `1079×2399`, `spi_11` @ 10 MHz, `gpp23-0..3`, `gpa9-0`, `gpp26-0..1`, `m_ldo25`/`m_ldo26`. FW: `ftm5_fw_o6.ftb`, UDFPS `<540 1769>` | Same controller/ID/pins/coords. FW: `ftm5_fw_b3.ftb`, UDFPS `<540 1717>` | **Yes (1:1 hardware)**; verify FW not needed by shim/XNU | `[src]` RV `gs101-oriole-touch.dtsi` vs BJ `gs101-bluejay-touch.dtsi` |
| **WLAN (`bcmdhd_wlan`)** | `pcie_1` (`ch-num=1`), `wl_reg_on=gpp14-2`, `wl_host_wake=gpa7-0`, `wl_dev_wake=gph2-5` | Identical (`soc.json`) | **Yes**; confirm `/vendor/firmware/` filenames once rooted | `[src]` GS `dts/gs101-common-wlan.dtsi` |
| **Bluetooth (`btbcm`)** | `goog,nitrous` on `serial_16`, `shutdown=gpp16-2`, `host-wake=gpa6-6`, `dev-wake=gpp14-3` | Same (`gs101-common-bluetooth.dtsi`) | **Yes** | `[src]` GS `dts/gs101-common-bluetooth.dtsi` |
| **Battery / Fuel Gauge / Charger** | `max77759_fg` (`maxfg`), `4520 mAh`, `pca9468_dc` (4.6 A max) | `max77759` family (`hsi2c12`, `0x36` FG / `0xb0..0xbc` chg) | **Existing PixOS patches `0283..0318` target `max77759`!** Test on `oriole` | `[src]` RV `gs101-oriole-{battery,charging}.dtsi` & GS `gs101-raviole-battery.dtsi` |
| **Thermal** | `google,gs101-spmic-thermal` on `s2mpg11` (`gs101_tm1`), critical `quiet_therm` sw 57°C / hw 59°C | Same `s2mpg11` / `gs101` | Patch `0336` exists in PixOS — audit before enabling | `[src]` RV `dts/gs101-raviole-thermal.dtsi` |
| **Audio / Speakers** | `cs35l41_l` + `cs35l41_r` (TDM0, AoC `o6`) | Not working yet on `bluejay` | **Not implemented** | `[src]` RV `dts/gs101-oriole-audio.dtsi` & GS `gs101-raviole-audio.dtsi` |
| **Haptics** | `cs40l2x_codec` (AoC haptic RX) | Not implemented | **Not implemented** | `[src]` GS `dts/gs101-raviole-audio.dtsi` |
| **GPU (`Mali-G78 MP20`)** | `gs101` G3D (`soc.json`) | Working GLES (~48.4–50.6 fps @ 150 MHz) | **Expected yes**; Metal not implemented | `[src]` `soc/google/gs101/soc.json` |
| **PMIC (`s2mpg10`/`s2mpg11`)** | `gs101-whitefin2-pmic.dtsi` + `s_ext5_rail` (`VSYS_PWR_WLAN_BT`) | `gs101` PMIC | Shared; re-check rail readouts with `--gpu-rails` first | `[src]` RV `dts/gs101-{raviole,oriole-pmic}.dtsi` |

### Key Takeaway on Memory (`dram_banks` & `xnu_ram`)
- `tools/mkadt.py` and `tools/boards.py` do **not** hardcode `bluejay`'s 6 GiB size — they read `dram_banks` and `xnu_ram` straight from `board.json` and enforce 32 MiB alignment (16 KiB L2 block) and no carve-outs inside `xnu_ram`. `[src]`
- **Do not guess `oriole`'s 8 GiB bank layout.** `gs101-rmem.dtsi` places carve-outs in the low 2 GiB bank (`0x90000000`–`0xfd90d000`, including `abl@f8800000` `0x02000000` — **bigger** than `bluejay`'s observed `0x01000000`!). Capture the exact live FDT `/memory` banks and `reserved-memory` nodes on `slider-17.0-15681480` via the read-only probe shim before setting `dram_banks`, `xnu_ram`, or `usb_dma_range`.

---

## 4. Tooling & Code Audit (What Must Change for `oriole`)

These scripts currently hardcode `bluejay` (intentional safety gates so `bluejay` runs never touch the wrong phone). Parameterize them cleanly with `BOARD` / `--board` (no loosening of safety checks!) before running on `oriole`:

| File | Hardcoded `bluejay` check | Required change for `oriole` |
|---|---|---|
| `tools/phone` | `verify_bluejay_target()` checks `== "bluejay"` | Accept expected codename from `--board` / `BOARD` env (default `bluejay`) |
| `tools/phone-state` | `[ "$dev" = bluejay ]` / `product: bluejay` | Accept `BOARD` env |
| `tools/abl-dmesg` | `m.group(1) != "bluejay"` | Accept `--board` / `BOARD` env |
| `tools/to-fastboot.sh` | Verifies `bluejay` | Accept `BOARD` env |
| `tools/fflash-userdata.sh` | `boards.py bluejay --get userdata_mib` and `[ "$prod" = bluejay ]` | Accept `BOARD` (and keep `GATE PASS`, size, hash, and unlock checks intact) |
| `tools/probe-run` | Hardcodes `--board bluejay` (line 125) | Parameterize with `BOARD` |
| `tools/xrun` | Default `board=bluejay` (pass `--board oriole` explicitly) | Also check `to-fastboot` call uses matching board |
| `shim/build.sh` | Generates `out/bluejay-testkey.pem` (cosmetic name only) | Already accepts `--board oriole`! |
| `tools/test-bluejay-boot.py` | Safety audit script name & function names (`bluejay_probe`) | Works for all `SOC_GS101` boards (do not weaken audits) |

---

## 5. Host Build Environment Audit (This Mac)

| Requirement | Status on this Mac | Notes |
|---|---|---|
| **OS / Arch** | macOS `15.6.1` (`24G90`), `x86_64` | `[obs]` |
| **Free Disk Space** | **`5.8 GiB` free** on `/System/Volumes/Data` (99% full) | `[obs]` **`[blocker]`** — free at least 15–25+ GiB before building |
| **Shim Compiler** | **Missing** (`aarch64-{elf,linux-gnu,none-elf}-gcc`) | `[obs]` **`[blocker]`** — install Arm GNU Toolchain (`docs/BUILD.md`) or Homebrew `aarch64-elf-gcc` |
| **AOSP bootimg tools** | Not fetched yet | Run `tools/fetch-android-tools.sh` into ignored `tools/third_party/` |
| **XNU Compiler** | **Xcode `26.0.1` (`17A400`)** | `[obs]` PixOS CI reference is **Xcode `15.0.1`** (`xnu-8796.141.3`). Recommend building XNU via `.github/workflows/xnu.yml` CI or Linux `tools/xnu-local-build` (~3.2 GiB disk) |
| **IPSW / Root Tools** | Present: `ipsw`, `lz4`, `python3`, `rustc`, `cargo`, `clang`, `git`, `gh`, `adb`, `fastboot`. Missing: `7z`/`7zz`, `qemu-system-aarch64` | `[obs]` `pixelios-userland/tools/build-ios-root-rootless.sh` additionally needs `apfs-fuse`, `mkfs.hfsplus`/`fsck.hfsplus`, `qemu-system-aarch64` (Linux host recommended, ~28 GiB scratch + output during build) |
| **Apple Inputs (local, never committed)** | Not extracted yet | `research/ipsw-x/d22ap.adt` (`DeviceTree.d22ap.im4p` from user's own iOS 16.7.16 IPSW via `ipsw img4 im4p extract`) |

---

## 6. Post-Boot Improvement Roadmap & Tracker References

Once `oriole` boots iOS 16 with `boot`, `touch`, `gpu`/`gles`, `wifi`, and `bluetooth`, here are the best verified references from `hackios.appaiproxy.com`:

| Area (currently broken/missing on `pixel-6`) | What exists to reuse / study | Reference |
|---|---|---|
| **Battery reporting** | PixOS already has `max77759` I2C patches `0283`, `0284`, `0287`, `0298`, `0307`, `0314`, `0318` (RepSOC, VCell, Current, Temp) — `oriole` uses `max77759_fg`! | `PixOS-Project/pixelios-kernel` `xnu/patches/0307-sweet-chg-soc.patch` |
| **Thermals** | PixOS has patch `0336-sweet-thermal.patch`; `oriole` uses `s2mpg11` `gs101_tm1`. Also see `rguisantos/s21xnu` (Mali-G78 MP14, `thermal` working) | `PixOS-Project/pixelios-kernel` + `rguisantos/s21xnu` |
| **Metal acceleration** | **Mali Valhall reference:** `jesvi-eulah/Jesvi-iOS` (`RedwoodMetal` → AIR → NIR → Mesa Panfrost `air-panfrost.patch`, Mali-G77 MP11). Also `open-mapple/mapple_gpu_mali`, `Nik300/viva-gpu` (Mali-G57) | <https://github.com/jesvi-eulah/Jesvi-iOS#readme> |
| **Audio / Haptics** | `cs35l41` (stereo amps) + `cs40l2x` (haptics) behind Google AoC (`o6`); no gs101 speaker driver exists yet in PixOS | RV `dts/gs101-oriole-audio.dtsi` |
| **Higher GPU/CPU clocks** | `bluejay` runs GPU at lowest 150 MHz (~50 fps) and 5/8 cores; `oriole` has the same `gs101` `fvmap` structure — check thermal throttling **before** raising clocks | `PixOS-Project/pixelios-kernel` `docs/research/25-cpu-dvfs-gs101.md` |
| **Rust rule for new tools/code** | Reuse crates.io and `akshaynexus/OneiOS` crates (`oneios-*`, `xh-core`, `xnuloader`, etc.) via Cargo git deps before writing new tooling | iOSOnAnd tracker guidelines |

---

## 7. One-Shot Build & First-Boot Checklist (When Ready)

1. **Free disk space** on the build host (≥ 20–30 GiB for full root + XNU; ≥ 4 GiB for probe shim alone).
2. **Install shim toolchain:** `aarch64-none-elf` / `aarch64-elf-gcc` + run `tools/fetch-android-tools.sh`.
3. **Parameterize `bluejay`-only host scripts** (`tools/phone`, `tools/phone-state`, `tools/abl-dmesg`, `tools/to-fastboot.sh`, `tools/fflash-userdata.sh`, `tools/probe-run`) to accept `BOARD=oriole` without weakening any safety checks.
4. **Verify OEM unlocking** in Pixel 6 Developer Options; **back up all data** (84 GiB used).
5. **Unlock bootloader** (explicit user go-ahead required — wipes `/data`).
6. **Build & `fastboot boot` the read-only probe shim** (`tools/pix build oriole --avb --usb-gadget --qrlog`) — zero storage writes!
7. **Capture live `oriole` hardware values** into `device/google/oriole/hardware/` (scrub serial/IMEI) and fill `board.json`:
   - `dram_banks` + `xnu_ram` (8 GiB, 32 MiB-aligned, hole-free)
   - `usb_dma_range` (`abl@` + `GEVNTADR` on `slider-17.0-15681480`)
   - `fb_base` / `fb_size` / `fb_stride` confirmation
   - `userdata_mib` (exact GPT entry)
8. **Run `tools/pix check oriole`** until it prints `oriole: ok`.
9. **Extract `d22ap.adt`** from your own iOS 16.7.16 IPSW; build XNU via CI (`.github/workflows/xnu.yml`) or Linux local build; build root image via `pixelios-userland-oriole`.
10. **Flash `userdata` only** (explicit user go-ahead; wipes Android until `flash-all.sh`) and boot with `xrun --board oriole`.
11. **Record results on the iOSOnAnd tracker** (`pixel-6`, with public pushed commit/log URL as `--source`; always ask before uploading any image/video).
