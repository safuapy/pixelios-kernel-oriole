# Pixel 6 (oriole)

SoC: `soc/google/gs101`. Status: scaffold (no unlock/flash performed; bootloader locked).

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

## Pending measurements (requires unlocked bootloader + probe shim or root)

- `dram_banks` and `xnu_ram` (8 GiB FDT `/memory` banks and carve-outs)
- `usb_dma_range` (`abl@` reserved memory and `GEVNTADR` on `slider-17.0-15681480`)
- `fb_base` / `fb_size` / `fb_stride` confirmation on `slider-17.0-15681480` (currently filled from mainline Linux `gs101-oriole.dts`)
- `userdata_mib` (exact GPT `userdata` entry)
- `touch_*` chip ID, pinout, and `max-coords`
- `key_pins` verification on `oriole`
- Wi-Fi chipset/firmware confirmation (`/vendor/firmware/` requires root)
