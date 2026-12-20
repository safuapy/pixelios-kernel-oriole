# Pixel 6 (oriole)

SoC: `soc/google/gs101`. Status: scaffold + pre-build research complete (no unlock/flash performed; bootloader locked).

Full pre-build research dossier (hardware comparison, blockers, tooling audit, and checklist): [docs/RESEARCH.md](docs/RESEARCH.md).

Full on-paper fix blueprint for every broken/missing area (reusing `pixelios-kernel`, `rguisantos/s21xnu`, and `jesvi-eulah/Jesvi-iOS`): [docs/FIX_BLUEPRINT.md](docs/FIX_BLUEPRINT.md).

Final reconciled engineering spec (exact buses, addresses, patch compatibility matrix, 8 GiB S2MPU catch, and script diff plan): [docs/RESOLVED_SPEC.md](docs/RESOLVED_SPEC.md).

Captures from this device go in `hardware/` (strip personal identifiers such as serial numbers, IMEI, and carrier/location data before committing).

## Observed read-only over `adb` (2026-12-20)

- Model / codename / SKU / rev: Pixel 6 / `oriole` / `GB7N6` / `MP1.0`
- OS: Android 17 (`CP3A.261005.002.A1`, SDK `37`, security patch `2026-10-05`)
- Kernel: `6.1.162-android14-11-g9dd05ae3a1de-ab16261587`
- Bootloader: `slider-17.0-15681480`, active slot `_b`, locked (`verifiedbootstate=green`)
- RAM: 8 GiB Samsung LPDDR5 (`MemTotal: 7787844 kB`) — +2 GiB vs. `bluejay`
- Storage: 128 GB Kioxia UFS at `14700000.ufs` (`/data` ~110 GiB)
- Display: `1080×2400`, 420 dpi, `panel-samsung-s6e3fc3`, 60/90 Hz
- Input / SPI: `fts` (`google_touchscreen`), `spi11.0`, `gpio_keys`
- Wireless daemon: `bcmbtlinux` running

## Verified from upstream DTS sources (matches `bluejay`; untested on hardware)

- **Framebuffer:** `0xfac00000`, `1080×2400`, stride `4320`, `a8r8g8b8` (mainline Linux `gs101-oriole.dts`; re-verify on `slider-17.0-15681480`).
- **Keys (`key_pins` / `key_active_low`):** power `gpa10-1`, vol+ `gpa8-1`, vol- `gpa7-3`, active-low (mainline `gs101-pixel-common.dtsi` and Google `android-gs-raviole-6.1-android16` `gs101-common.dtsi:46-68`).
- **Touch (`touch_*`):** STMicro FTM5 (`st,fts`), chip ID `0x36 0x48`, `max-coords` `1079×2399`, `spi_11` @ 10 MHz, `gpp23-0..2` func 2, CS `gpp23-3`, IRQ `gpa9-0`, reset `gpp26-0`, `TS_SPI_SEL` `gpp26-1`, rails `m_ldo25_reg` / `m_ldo26_reg` (Google `gs101-oriole-touch.dtsi`, `gs101-fts-touch.dtsi`, `gs101-common-touch.dtsi`). Note: oriole firmware name is `ftm5_fw_o6.ftb`, `udfps-coords` `<540 1769>`.
- **WLAN:** `android,bcmdhd_wlan` on `pcie_1` (`ch-num = 1`), `wl_reg_on=gpp14-2`, `wl_host_wake=gpa7-0`, `wl_dev_wake=gph2-5` (Google `gs101-common-wlan.dtsi`) — matches `soc/google/gs101/soc.json`.

## Pending measurements (requires unlocked bootloader + probe shim or root)

- `dram_banks` and `xnu_ram` (8 GiB FDT `/memory` banks and carve-outs)
- `usb_dma_range` (`abl@` reserved memory and `GEVNTADR` on `slider-17.0-15681480`)
- `fb_base` / `fb_size` / `fb_stride` confirmation on `slider-17.0-15681480`
- `userdata_mib` (exact GPT `userdata` entry)
- Wi-Fi firmware filenames under `/vendor/firmware/` (requires root)
