# Pixel 6 (`oriole`) — Full Fix Blueprint (On Paper)

**Date:** 2026-12-21  
**Status:** Design / research only — **zero hardware changes, zero untested claims on the tracker.**  
**Companion doc:** [RESEARCH.md](RESEARCH.md) (live read-only `adb` snapshot, DTS comparison, Mac toolchain audit).

Every broken, slow, or missing area from the `pixel-6` tracker and `bluejay` upstream is mapped below to:
1. **What's actually wrong / missing** (with source citation)
2. **Existing code to reuse** (never rewrite what already exists!)
3. **Exact on-paper fix design** (files, boot-args, safety gates)
4. **How we prove it on hardware** once unlocked

> **Language & crate rule:** For any genuinely new host/runtime tools, prefer Rust importing existing crates (`crates.io` and `akshaynexus/OneiOS` crates via Cargo git deps). Use C/C++ only for XNU kernel code, IOKit C++ interfaces, existing C shims, and vendor ABIs.

---

## Phase 0 — Pre-Boot Fixes (Do Before Touching Hardware)

### 0.1 Hardcoded `bluejay` guards in 7 host scripts
- **Problem:** `tools/phone`, `tools/phone-state`, `tools/abl-dmesg`, `tools/to-fastboot.sh`, `tools/fflash-userdata.sh`, `tools/probe-run`, and `tools/xrun` (default) hardcode `bluejay` and refuse `oriole`.
- **Fix design:** Parameterize every script with `--board` / `BOARD` env (default `bluejay`), keeping **every** safety assertion intact (`product == BOARD`, `unlocked == yes`, `GATE PASS`, hash check, `userdata_mib` size cap).
- **Verify:** Host unit tests (`BOARD=oriole` accepted only when `getvar product` returns `oriole`; rejected for any mismatch).

### 0.2 Live hardware measurements for `device/google/oriole/board.json`
- **Problem:** `dram_banks` (8 GiB), `xnu_ram`, `usb_dma_range` (`abl@` = 32 MiB in DTS vs 16 MiB observed on `bluejay-16.3`), `fb_base` on `slider-17.0-15681480`, and GPT `userdata_mib` are `[unknown]`.
- **Fix design:** Build read-only probe shim (`tools/pix build oriole --avb --usb-gadget --qrlog`), `fastboot boot` (zero writes), parse FDT `/memory`, `reserved-memory`, `GEVNTADR`, framebuffer, and GPT `userdata`, write scrubbed logs to `device/google/oriole/hardware/`, and populate `board.json`.
- **Gate:** `tools/pix check oriole` must print `oriole: ok`. (Note: `tools/mkadt.py` and `tools/boards.py` already read `dram_banks` / `xnu_ram` dynamically with 32 MiB alignment checks — zero kernel code changes needed for 8 GiB RAM!)

---

## Phase 1 — Core Bring-Up Fixes (Target: Match & Beat Pixel 6a)

### 1.1 Thermals (MUST precede any clock bump!)
- **Problem:** Tracker `pixel-6` marks `thermal` `broken` (`"No thermal throttling"`). `bluejay` hit 51.6–53 °C under stress before throttling.
- **Existing code to reuse:**
  - `PixOS-Project/pixelios-kernel` patch `0336-sweet-thermal.patch` (`bsd/dev/sweet_thermal.c`): already polls `MAX77759` FG temp (`0x36` reg `0x08`) every 10 s on every boot, feeds `IOPMPowerSource` + `SweetHIDTemperature` (`TG0B`), drops X1 cores at ≥ 48 °C, holds charging current at ≥ 45 °C, and parks cleanly to fastboot at ≥ 55 °C (two consecutive samples).
  - **`rguisantos/s21xnu`** patch `0187`: 4-step Exynos TMU CPU/GPU throttling (78 / 82 / 86 / 92 °C) + GPADC thermistors + charge current capping.
- **Oriole notes:** DTS `gs101-raviole-thermal.dtsi` uses `google,gs101-spmic-thermal` on `s2mpg11` (`gs101_tm1`), with `quiet_therm` critical shutdown at 57 °C (SW) / 59 °C (HW). Patch `0336`'s X1 core-drop mask (`0x18`) **depends on `cpus=5` and `/cpus` order `0,6,7,4,5,1,2,3`** — verify topology log line on `oriole`!
- **Verify:** Boot with `sweetthermal=1` and confirm `SWEET THERMAL: batt T C state S` lines plus test ramp `sweetthermalramp=10` (dry-run state machine test without heating battery).

### 1.2 Battery Reporting & Charging (`max77759_fg`)
- **Problem:** Tracker `pixel-6` reports `battery` `broken` (`"Refuses to read from fuel guage chip"`).
- **Existing code to reuse:** `PixOS-Project/pixelios-kernel` patches `0283`, `0284`, `0287`, `0298`, `0305`, `0307`, `0314`, `0318` target the **exact `max77759`** family confirmed in `gs101-oriole-battery.dtsi` (`max77759_fg`, `4520 mAh`, `hsi2c12`, `0x36` FG / `0xb0..0xbc` charger).
- **Design:** Audit `0283`–`0307` constants against `oriole` `4520 mAh` capacity (no charge-limit writes until read-only P1/P2 reads match stock Android). Note `pca9468_dc` (direct charger) is present on `oriole` (`4.6 A` max in DTS) — leave untouched initially.
- **Verify:** Boot with `sweetchgprobe=1 sweetchgi2c=1` and verify `RepSOC`, `VCell`, `Current`, and `Temp` match stock Android readings.

### 1.3 Display & Safari / WebKit Fixes (incl. Optional 90 Hz)
- **Problem:** `oriole` uses `panel-samsung-s6e3fc3` (60/90 Hz) vs `bluejay`'s `s6e3fc3_6a` (60 Hz). Safari/WebKit can render black/bad surfaces on non-sRGB gamuts.
- **Existing code to reuse:**
  - `rguisantos/s21xnu` patch `0230` (`sRGB` gamut in ADT + one-time `MobileGestalt` cache invalidation) + `0208`/`0225` (`AppleARMBacklight` → DSIM0 DCS `0x51` manual brightness slider).
  - `rguisantos/S21-baremetal` / `s21xnu` patch `0221` (high-refresh mode + double-buffered flips) as blueprint for future 90 Hz on `s6e3fc3`.
- **Verify:** Confirm ABL framebuffer base/stride/tearing at 60 Hz first; test manual brightness DCS `0x51` only after checking `s6e3fc3` panel driver DCS sequence.

### 1.4 CPU & GPU Clock Scaling (After Thermals Pass!)
- **Problem:** ABL leaves `gs101` CPUs at ~35–54% of max (A55 `1197 MHz`, A76 `1197 MHz`, X1 `1106 MHz`, `docs/research/25-cpu-dvfs-gs101.md`) and GPU at lowest **`151 MHz`** (`~49–50 fps`).
- **Existing code to reuse (already in `pixelios-kernel`!):**
  - **GPU:** `tools/boards.py:206-214` already contains the **reviewed `gs101` GPU DVFS v2 table** (`_GPU_DVFS_V2`), with ceiling **`--gpu-clk-level 1` = `762 MHz` G3D / `996 MHz` G3DL2** (`718.75 mV` / `775 mV` — stock max!).
  - **CPU:** ACPM DVFS channel `1` (`exynos_acpm_set_rate`, `docs/research/25-cpu-dvfs-gs101.md`) — stage CL0 (`A55` max `2196 MHz`) → CL1 (`A76` max `2466 MHz`) → CL2 (`X1` max `3195 MHz`) **one cluster at a time**, reading back rates and monitoring `SWEET THERMAL`.
  - **8 GiB GPU memory headroom:** `rguisantos/s21xnu` patches `0216`/`0220` raise Mali page-table pool to `4 MiB`, IOSurface slots to `2048`, and BO cap to `1536 MiB`. (Pixel 6 has 8 GiB RAM, plenty of room once `xnu_ram` is mapped!)
- **Hard gate:** Never raise CPU/GPU clocks past ABL init until **1.1 thermal throttling** is verified on `oriole`.

### 1.5 Known `bluejay` Stability Bugs (`lskdd` loop, `bluetoothd`, UDP loss)
- **`lskdd` / daemon exit loops:** Follow `docs/research/35-boot-daemon-exits.md` — build `launchd.plist` via `tools/patch-launchd-plist.py` with `StandardErrorPath=/dev/console` + `OS_ACTIVITY_DT_MODE=YES` to capture the real exit reason before stubbing or fixing. (In `bluejay`, `bluetoothd` exited silently every 10.1 s because BT services weren't registered yet.)
- **UDP download loss under load (27–40% on 6a):** Profile BCM4389 RX ring depth (`xnu/patches/0357-sweet-wlan-rxpool.patch` and `0349`–`0351` IRQ doorbell/ack paths) and confirm Wi-Fi IRQ coalescing vs `usbnet` polling contention.

---

## Phase 2 — Major Missing Features (Prioritized by Value & Reusability)

### 2.1 Metal Acceleration on Mali-G78 MP20
- **Problem:** Tracker `pixel-6` marks `metal` `broken` (OpenGL ES only).
- **Best existing code to reuse (same Mali Valhall + `ios-sweet` / iOS 16 family!):**
  1. **`rguisantos/s21xnu`** (`Mali-G78 MP14`, iOS 16.7.16): `RedwoodMetal.bundle` → `libredwoodair.dylib` (AIR→NIR) → Mesa `26.2.4` Panfrost (`s21metal=2`, patches `0210`, `0214`–`0220`, `0231`). Already renders `AegirPoster` live wallpapers and gallery cards on Mali-G78!
  2. **`jesvi-eulah/Jesvi-iOS`** (`Mali-G77 MP11`, iOS 16.5): full Metal stack (`RedwoodMetal` → AIR → NIR → `air-panfrost.patch`).
  3. **`open-mapple/mapple_gpu_mali`** & **`Nik300/viva-gpu`**: additional Mali Valhall references.
- **Design:** Port `s21xnu`'s scoped allowlist (`s21metal=2`) first (starting with `AegirPoster` / `MetalHello`), keeping Mesa Panfrost GLES as fallback for SpringBoard until frame times & artifacts match or beat GLES.
- **Verify:** Frame-time benchmark + screenshot check (no black/white tiles, no GPU faults) on `oriole`.

### 2.2 Persistent Passcode & Keychain (No Secure Enclave)
- **Problem:** Tracker `pixel-6` marks `passcode` `broken` (`"No Secure Enclave Replacement"`).
- **Existing code to reuse:** `rguisantos/s21xnu` patches `0222` + `0223` (`sweetpasscode=2`, AKS Keychain wrap/unwrap + persistent system keybag across reboots — **verified on hardware on iOS 16.7.16**!).
- **Caveat:** Software-backed keybag ≠ hardware SEP security (do **not** claim Face ID / Wallet / Apple Pay / FairPlay DRM!). Clearly document as software keybag / passcode lock only.

### 2.3 Wi-Fi Persistence & Bluetooth (`BCM4389`)
- **Wi-Fi:** Matches `soc/google/gs101/soc.json` (`pcie_1`). Reuse `rguisantos/s21xnu` patches `0222`/`0224`/`0228` for Keychain credential persistence, RSSI auto-join, and WPA/TKIP. Still confirm `oriole` `/vendor/firmware/` filenames (`fw_bcmdhd.bin`, `bcmdhd.cal`, `bcmdhd_clm.blob`) once rooted/unlocked.
- **Bluetooth:** `gs101-common-bluetooth.dtsi` uses `goog,nitrous` on `serial_16` (`gpp16-2`, `gpa6-6`, `gpp14-3`). `bluejay` already has pairing working via `pixelios-userland/bt-client` + XNU `bt-*` patches (`0219`–`0296`, `0360`); A2DP audio streaming remains unimplemented (depends on audio stack).

### 2.4 Haptics (`cs40l2x_codec`)
- **Hardware on `oriole`:** Cirrus Logic `cs40l2x_codec` (AoC haptic RX in `gs101-raviole-audio.dtsi`).
- **Existing code to reuse:** `rguisantos/s21xnu` patches `0227` + `0233` (`CS40L25A` driver + `/dev/redwood-haptic` char device on Exynos 2100). Verify exact I2C bus/address (`0x40`?) and reset GPIO in `gs101` DTS before porting.

### 2.5 Audio / Speakers (`cs35l41_l` + `cs35l41_r`) & Mic
- **Hardware on `oriole`:** Dual Cirrus Logic `cs35l41` smart amps on TDM0 behind Google's **AoC (`aoc-board-cfg = "o6"`)**.
- **Gap:** **No gs101 speaker driver exists yet** in `pixelios-kernel` or `s21xnu`. Study `jesvi-eulah/Jesvi-iOS` (Exynos 990 audio architecture) + mainline Linux `sound/soc/codecs/cs35l41*.c` + Google's AoC kernel module for TDM0 routing. Hardest medium-term driver.

### 2.6 Sensors, Auto-Brightness, Camera, Cellular, HEVC
| Area | `oriole` Hardware (`[src]`) | Reference / Feasibility |
|---|---|---|
| **Manual Brightness** | `panel-samsung-s6e3fc3` (DCS `0x51`) | **Easy-Medium:** Port `s21xnu` `0208`/`0225` (`AppleARMBacklight`) |
| **Auto-Brightness / Sensors** | Behind Google AoC / sensor hub (`gs101-aoc.dtsi`) | **Hard:** `s21xnu` `0213` provides HID service stub; needs AoC mailbox protocol |
| **Cameras** | Rear GN1 (`sensor0`), Front IMX355 (`sensor1`), UW IMX386 (`sensor2`) via Google LWIS (`gs101-oriole-camera.dtsi`) | **Very Hard:** `Jesvi-iOS` covers Exynos cameras; `gs101` LWIS/ISP is completely different |
| **Cellular / Modem** | Samsung Exynos **S5123 / S5200** (`gs101-whitefin2-cp-s5200-sit.dtsi`, **not** Qualcomm QMI/MPSS!) | **Very Hard:** `Jesvi-iOS` covers Exynos Shannon RIL/LTE/VoLTE; ignore Qualcomm `hakios.mpss.c` |
| **Video Encode (HEVC)** | Exynos MFC / BigOcean (`gs101-bigo.dtsi`) | **Hard:** Study `akshaynexus/OneiOS` `AppleVideoToolboxParavirtualizationDriver` pattern (fixes white widget snapshots) |
| **Face ID / Wallet / Apple ID** | Needs Apple Secure Enclave (absent) | **Out of scope / hardware limit** (Apple ID note in `Jesvi-iOS` requires companion Hackintosh; FairPlay/iMessage unavailable) |

---

## 3. Recommended Execution Order (Once Disk Space & Toolchain Are Ready)

1. **Host prep (no phone touched):** Free ≥ 20–30 GiB disk, install `aarch64-none-elf` GCC + `tools/fetch-android-tools.sh`, parameterize the 7 `bluejay` scripts for `BOARD=oriole`.
2. **Unlock + Phase 0 probe (read-only):** Capture live `oriole` FDT (`dram_banks`, `xnu_ram`, `usb_dma_range`, `fb_base`, `userdata_mib`) → `tools/pix check oriole` = `ok`.
3. **First iOS 16 boot:** Build XNU via CI (`.github/workflows/xnu.yml`) + root via `pixelios-userland-oriole` → match Pixel 6a (`boot`, `touch`, `gpu`/`gles`, `wifi`, `bluetooth`).
4. **Safety & daily polish:** Verify `0336` thermals → `max77759` battery readout → `s21xnu` `0230` Safari sRGB fix → `0208`/`0225` manual brightness → `0222`/`0223` passcode/keychain.
5. **Performance & Metal:** Step up GPU (`--gpu-clk-level 1`, 762 MHz) and CPU clocks **under active thermal watch** → raise Mali BO/IOSurface limits for 8 GiB RAM → port `s21xnu`'s scoped `RedwoodMetal` backend.
6. **Harder peripherals:** `cs40l2x` haptics → `cs35l41` audio/AoC → sensors/AoC → MFC HEVC → camera/modem.
7. **After every verified boot:** Auto-update `pixel-6` on `hackios.appaiproxy.com` (per `~/.config/iosonand/agent-prefs.json`) with pushed commit/log URL as `--source`; **always ask before uploading images/videos**.
