# Pixel 6 (`oriole`) — Resolved On-Paper Engineering Spec

**Date:** 2026-12-21  
**Status:** Complete on-paper audit — **every source-verifiable detail resolved.** Zero device changes; bootloader locked; zero unproven tracker claims.  
**Related docs:** [RESEARCH.md](RESEARCH.md) · [FIX_BLUEPRINT.md](FIX_BLUEPRINT.md)

---

## 1. Critical 8 GiB RAM Catch (Resolved Before Boot!)

> **BUG CAUGHT ON PAPER:** `xnu/patches/0174-sweet-wlan-g2-first-dma.patch` and `0357-sweet-wlan-rxpool.patch` enforce:
> ```c
> #define SW_G2_S2MPU_END   0x8C0000000ull
> ```
> On `bluejay` (6 GiB), `xnu_ram` is `0x8_8000_0000` + 4 GiB. On `oriole` (8 GiB), if `xnu_ram` reaches `0xA_0000_0000` (6 GiB high bank), **`kmem_alloc_contig` can allocate Wi-Fi DMA buffers above `0x8_C000_0000`**, causing the S2MPU granule `0x22` guard to **refuse the DATA block and break Wi-Fi**!

**Fix spec:**
1. First probe `oriole`'s S2MPU granules above `0x8_C000_0000` (or verify whether stock ABL leaves only `0x22` open).
2. Either **(a)** cap Wi-Fi `DATA`/`G1` contig allocation strictly below `SW_G2_S2MPU_END` (`0x8_C000_0000`), or **(b)** pass `xnu_ram` as 4 GiB (`0x8_8000_0000`..`0x9_8000_0000`) for initial bring-up and widen to full 6 GiB high bank once S2MPU/DMA bounds are tested.
3. Also confirm whether `0216`/`0220` (`s21xnu`: 4 MiB Mali PT pool, 2048 IOSurface slots, `1536 MiB` BO cap) benefit from the extra 2 GiB RAM once `xnu_ram` > 4 GiB.

---

## 2. Exact Resolved Hardware Register & Bus Table (`oriole`)

All values read verbatim from Google `android-gs-raviole-6.1-android16` unless noted:

| Block | Bus / Base Address | Addr / CS | IRQ / Reset / Params | Matches `bluejay`? | Source |
|---|---|---|---|---|---|
| **Keys (`gpio-keys`)** | `0x174D0000` / `0x174E0000` | — | Pwr `gpa10-1`, Vol+ `gpa8-1`, Vol− `gpa7-3`, active-low (`0xf`) | **1:1** | `gs101-pixel-common.dtsi`, `gs101-common.dtsi:46-68` |
| **Touch (`st,fts` FTM5)** | `spi_11` (`0x10D40000`, 10 MHz) | `cs=0` | ID `0x36 0x48`, `1079×2399`, `gpp23-0..3`, IRQ `gpa9-0`, RST `gpp26-0`, MUX `gpp26-1`, rails `m_ldo25`/`m_ldo26`. FW: `ftm5_fw_o6.ftb`, UDFPS `<540 1769>` | **1:1 HW** (FW/UDFPS differ) | `gs101-oriole-touch.dtsi` vs `gs101-bluejay-touch.dtsi` |
| **WLAN (`bcmdhd_wlan`)** | `pcie_1` (`ch-num=1`) | — | `wl_reg_on=gpp14-2`, `wl_host_wake=gpa7-0`, `wl_dev_wake=gph2-5` | **1:1** | `gs101-common-wlan.dtsi` |
| **Bluetooth (`btbcm`)** | `serial_16` | — | `goog,nitrous`, `shutdown=gpp16-2`, `host-wake=gpa6-6`, `dev-wake=gpp14-3` | **1:1** | `gs101-common-bluetooth.dtsi` |
| **Fuel Gauge (`max77759_fg`)** | `hsi2c_12` (`0x10D50000`) | **`0x36`** | `maxim,rsense-default = <500>` (5 mΩ → `312.5 µA/LSB`), `4520 mAh` capacity (vs 6a `4306 mAh`) | **1:1 bus/reg/rsense** | `gs101-raviole-battery.dtsi:91-148`, `gs101-oriole-battery.dtsi` |
| **Charger (`max77759_chg`)** | `hsi2c_12` (`0x10D50000`) | **`0x69`** | `irq=gpa8-3` active-low, `chg-term-voltage=4400 mV` | **1:1** | `gs101-raviole-battery.dtsi:149-163` |
| **IF PMIC (`max77729/77759`)** | `hsi2c_12` (`0x10D50000`) | **`0x66`** | Same read pass as PixOS `0284` (`0x00`/`0x01`/`0x60`) | **1:1** | `gs101-raviole-battery.dtsi:98-108` |
| **Display (`drmdsim0`)** | **`0x1C2C0000`** (`0x300`) | — | D-PHY `0x1C2E0100` (`0x700`), bias `0x1C2E0000` (`0x100`) — **NOT Exynos 2100's `0x19EC0000`!** | **gs101** | `gs101-drm-dpu.dtsi:172-179` |
| **Panel (`s6e3fc3`)** | DSI0 ch 0 | — | `1080×2400`, 60/90 Hz, 4 lanes, **12-bit brightness** (`min=4`, `dft=1023`, `max=4095`), `m_ldo22_reg=3.025 V` | Close (`s6e3fc3_6a` on 6a) | `gs101-oriole-display.dtsi`, `panel-samsung-s6e3fc3.c:684-693` |
| **Haptics (`cs40l2x_codec`)** | **`hsi2c_8` (`0x10970000`)** | **`0x43`** | IRQ `gpa6-5`, Reset `gpp24-0` (**NOT S21U's `0x40`!**) | New driver | `gs101-raviole-audio.dtsi:162-218`, `gs101-usi.dtsi:220` |
| **Speakers (`cs35l41_l/r`)** | **`spi_13` (`0x10D60000`, 25 MHz)** | CS `0` / `1` | L: IRQ `gpa6-3`, RST `gpp16-3`. R: IRQ `gpa9-6`, RST `gpp23-7` (TDM0, AoC `o6`) | New driver | `gs101-raviole-audio.dtsi:223-315`, `gs101-usi.dtsi:644` |
| **Thermal (`gs101_tm1`)** | `s2mpg11` (`acpm_mfd_bus1`) | — | `quiet_therm`: passive 56 °C, crit SW 57 °C / HW 59 °C | **1:1 SoC** | `gs101-raviole-thermal.dtsi` |
| **Cameras (`lwis`)** | I2C/MCLK 1/2/4 | — | Rear GN1 (`mclk4`), Front IMX355 (`mclk2`), UW IMX386 (`mclk1`) | Out of scope (Phase 3+) | `gs101-oriole-camera.dtsi` |
| **Modem** | Exynos **S5123 / S5200** | — | **NOT Qualcomm MPSS/QMI** | Out of scope (Phase 3+) | `gs101-whitefin2-cp-s5200-sit.dtsi` |

---

## 3. Exact Patch & Reuse Compatibility Matrix

| Feature / Fix | Source Patch | Target File(s) | Exact Porting Note / Conflict Resolution |
|---|---|---|---|
| **Thermals (must be 1st)** | **Already in fork:** `0336-sweet-thermal.patch` | `bsd/dev/sweet_thermal.c` | Reuses `max77759` FG temp `0x36:0x08`. Mask `0x18` requires `cpus=5` + `/cpus` order `0,6,7,4,5,1,2,3` — verify topology log on `oriole`. |
| **Battery / FG readout** | **Already in fork:** `0283`, `0284`, `0287`, `0298`, `0307`, `0314`, `0318` | `bsd/dev/sweet_chg*.c` | Exact same `hsi2c_12`, `0x36`/`0x69`/`0x66`, and `rsense=5 mΩ`! Update capacity note to `4520 mAh` only if exposed to iOS. |
| **UDP loss / RX starvation** | **Already in fork:** `0357-sweet-wlan-rxpool.patch` | `bsd/dev/sweet_wlan.c` | Sizes RX pool up to `255` (batches of `32`; 227 doorbells vs 7000 per 7000 rx frames). **Enforce `SW_G2_S2MPU_END` (`0x8_C000_0000`) guard on 8 GiB!** |
| **CPU core placement** | **Already in fork:** `0270-sweet-sched-recommended-cores.patch` | `iokit/Kernel/arm/SweetFramebuffer.cpp` | `sweetrecores=0x1e` keeps slow A55 `cpu0` for interrupts. |
| **CPU / GPU DVFS** | **Already in fork:** `tools/boards.py:206-214`, `0367-sweet-cpu-dvfs-witness.patch` | `shim/gpuclk.c`, `SweetCPU.cpp` | GPU ceiling `--gpu-clk-level 1` = `762/996 MHz` (`718.75/775 mV`). CPU CL0/1/2 via ACPM ch 1 (`A55` 2196 / `A76` 2466 / `X1` 3195 MHz). **Gate behind verified `0336` thermals!** |
| **MobileGestalt cache invalidation (Safari / pitch)** | **Already in fork:** `0317-sweet-devoverlay-mgcache.patch` + `s21xnu` `0230` | `bsd/dev/sweet_devoverlay.c` | Do NOT port `s21xnu`'s `s21_drop.c` hunk — reuse PixOS's existing `0317` devoverlay allowlist entry for `com.apple.MobileGestalt.plist`! |
| **Manual brightness** | Port `s21xnu` `0208` + `0225` | `iokit/Kernel/arm/SweetFramebuffer.cpp` | Reuse `AppleARMBacklight` + work-loop timer, **change DSIM0 base to `0x1C2C0000`** and **DCS `0x51` scale to 12-bit (`0..4095`)** matching `panel-samsung-s6e3fc3.c`. Verify DSIM FIFO register offsets on `gs101` before enabling writes (`sweetbl=1`). |
| **Persistent passcode & Keychain** | Port `s21xnu` `0222` + `0223` | `iokit/Kernel/arm/SweetKeyStore.cpp` | Software-backed keybag (`sweetpasscode=2`). Does **not** provide SEP/Face ID/Wallet/FairPlay. Re-anchor context hunks against PixOS's `SweetKeyStore.cpp`. |
| **Mali 8 GiB headroom** | Port `s21xnu` `0216` + `0220` | `bsd/dev/sweet_mali.c`, `iokit/Kernel/arm/SweetMali.cpp` | Expand PT pool `2 → 4 MiB` (requires ADT reservation) and `SM_MAX_TOTAL` `1024 → 1536 MiB`. Safe on `oriole`'s 8 GiB RAM once `xnu_ram` ≥ 4 GiB. |
| **Scoped Metal (Mali-G78)** | Port `s21xnu` `0210`/`0214`–`0220`/`0231` + `RedwoodMetal` | `SweetMali.cpp` + userland Mesa `26.2.4` | Allowlist-gated (`s21metal=2`), GLES fallback kept for SpringBoard. Reference #2: `jesvi-eulah/Jesvi-iOS` (`air-panfrost.patch`). |
| **Haptics (`cs40l2x`)** | Adapt `s21xnu` `0227` + `0233` | **New** `bsd/dev/sweet_haptic_cs40l2x.c` (do **not** dump into `SweetKeyStore.cpp`!) | Target `hsi2c_8` **`0x10970000`**, addr **`0x43`**, IRQ `gpa6-5`, RST `gpp24-0`. Read-only `devid` probe first! |

---

## 4. Exact Host-Script Parameterization Plan (Phase 0.1)

No safety checks weakened — only replace hardcoded `"bluejay"` literals with `BOARD` / `--board` (default `bluejay`):

| Script | Exact Lines to Update |
|---|---|
| `tools/fflash-userdata.sh` | Lines `41`, `42`, `47`, `80` (`boards.py "$board" --get userdata_mib`, `[ "$prod" = "$board" ] && [ "$unl" = yes ]`) |
| `tools/abl-dmesg` | Line `95`–`96` (`m.group(1) != board`, accept `--board` / `BOARD` env) |
| `tools/probe-run` | Line `125` (`--board "$board"`) |
| `tools/phone-state` | Lines `32`, `33`, `43`, `66`, `73` (compare against `BOARD` env, default `bluejay`) |
| `tools/phone` | Lines `431`–`473`, `541`–`544`, `635`, `659` (`verify_board_target(board, ...)`) |
| `tools/to-fastboot.sh` | Line `4` and product check → `BOARD` env |
| `tools/xrun` | Pass `--board oriole` (line `89` defaults to `bluejay`); ensure line `357` passes `BOARD="$board"` |

---

## 5. CI Build Resolution (No Local Xcode 26 Issue!)

- **`.github/workflows/xnu.yml` already builds XNU on GitHub-hosted `macos-14` (Xcode 15)**, matching `xnu-8796`'s `iig` IORPC ABI!
- Trigger: pushing changes to `xnu/patches/**` or `.github/workflows/xnu.yml` on `main`, or manual `workflow_dispatch` on `safuapy/pixelios-kernel-oriole`.
- **Result:** We do **not** need local Xcode 15 or 3.2 GiB local XNU build space on this Mac!

---

## 6. Strictly Hardware-Gated Unknowns (Cannot Be Resolved On Paper)

Only **4** facts remain genuinely impossible to know without unlocking the phone:
1. Live FDT `/memory` banks + carve-outs (`dram_banks`, `xnu_ram`) on 8 GiB `oriole`.
2. Live `abl@` size + `GEVNTADR` (`usb_dma_range`) and `fb_base` confirmation on bootloader `slider-17.0-15681480`.
3. Exact GPT `userdata_mib` on the 128 GB Kioxia UFS chip.
4. Exact `/vendor/firmware/` BCM4389 filenames and whether S2MPU granules above `0x8_C000_0000` are open or closed.
5. *(Host prerequisite)* Freeing ≥ 15–25 GiB disk space (currently `5.8 GiB` free on `/System/Volumes/Data`) and installing `aarch64-none-elf` GCC for the shim build.
