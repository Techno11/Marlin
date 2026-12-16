# Flashing the SKR 2 in the B1 SE Plus — what we learned (Dec 2026)

**TL;DR:** keep a small microSD in the board's side slot and flash from OctoPrint.
If you ever have to do it by hand: 4 GB card, FAT32, 4 KB clusters, `firmware.bin`
in the root, power-cycle.

## Remote flashing (the normal way now)

1. Build `firmware.bin` (`pio run -e STM32F429VG_btt`).
2. OctoPrint → Settings → Firmware Updater → profile **"B1 SE Plus IDEX (SKR 2)"**
   (method `marlinbft`) → choose file → Flash.
3. The plugin uploads `firmware.bin` to the board's SD over USB with Marlin's binary
   file transfer (~4 s), sends `M997`, the board soft-resets, the bootloader flashes it
   and renames it to `FIRMWARE.CUR`. Board is back in ~4 s.

Verified working 2026-12-16 (build stamp changed, settings retained).

Requirements:
- Firmware with `BINARY_FILE_TRANSFER` (+ `CUSTOM_FIRMWARE_UPLOAD`) — this branch has it.
  The old 2.0.9.3 BTT firmware did **not**, so the first flash had to be by hand.
- A microSD **in the board's slot** (the side slot, see below) at all times.
- On the Pi, in OctoPrint's venv:
  ```sh
  pip install https://github.com/OctoPrint/OctoPrint-FirmwareUpdater/archive/master.zip
  pip install heatshrink2
  pip install --no-deps marlin-binary-protocol
  ```
  `marlin-binary-protocol` depends on the old `heatshrink` package, which **fails to
  build on Python 3.11**. Its `binproto2` module falls back to `heatshrink2`
  automatically, so install that and skip the deps.
- Plugin profile, if it ever needs re-creating in `~/.octoprint/config.yaml`
  (stop OctoPrint first; profiles need an `_id` or the plugin "migrates" them away):
  ```yaml
  plugins:
    firmwareupdater:
      _selected_profile: 0
      profiles:
      - _id: 0
        _name: B1 SE Plus IDEX (SKR 2)
        flash_method: marlinbft
        marlinbft_timeout: 1000
        marlinbft_waitafterconnect: 0
  ```

## Manual flashing — and everything that didn't work

### Which slot

- The microSD slot on the **side** of the base is the **SKR 2's own slot**. You don't
  need to take the bottom off.
- The **screen (TFT35) has its own SD slot** — that one only updates the screen's
  firmware/icons. A `firmware.bin` there is ignored; the TFT can't flash the mainboard.

### The bootloader is very picky about the card

Same `firmware.bin`, same slot, power-cycle each time:

| Media | Result |
|---|---|
| 16 GB microSD, FAT32 8 KB clusters, whole card | ignored |
| same card, single 4 GB FAT32 partition, 4 KB clusters | ignored |
| same card, 1 GB FAT16 partition, plain 8.3 filename | ignored |
| 32 GB USB stick in the board's USB-A port | ignored |
| **4 GB microSD, FAT32, 4 KB clusters, whole card** | **flashed** ✅ |

Marlin itself could read *every* one of these fine — so "Marlin sees the file" proves
nothing about the bootloader. Partitioning a big card smaller doesn't help; it's the
physical card that matters. Reports in
[bigtreetech/SKR-2#89](https://github.com/bigtreetech/SKR-2/issues/89) agree: small
cards (≤ 4 GB, some needed ≤ 2 GB) and 4096-byte allocation units.

The final successful attempt also switched the build from F407 to F429, so strictly
it's not proven which change fixed it — but the card was the variable that the
GitHub reports point at.

Format on Linux:
```sh
sudo sfdisk /dev/sdX <<< $'label: dos\nstart=8192, type=c'
sudo mkfs.fat -F 32 -s 8 -S 512 -n PRINTER /dev/sdX1
```

### How to tell whether it flashed

- Success: `firmware.bin` is renamed to `FIRMWARE.CUR`, and the board stays off USB
  for ~10–20 s on power-up instead of ~2 s.
- From a host, `M115` shows the build date. In Marlin you can't *see* `.bin` files with
  `M20` (it only lists G-code), but `M23 firmware.bin` / `M23 FIRMWARE.CUR` tell you
  which one exists ("File opened" vs "open failed").
- **`M21` alone may say "No SD card"** — the old firmware had `MULTI_VOLUME` with the
  USB drive as default volume. Use **`M21 S`** (SD) or `M21 U` (USB).
- Pressing the **screen's** reset button only resets the screen, not the mainboard.

### F407 vs F429

SKR 2 boards exist with STM32F407VGT6 *or* STM32F429VGT6 (chip shortage). This board
is **F429** (read the chip — photo check). The old BTT binary was built for F407
(USB name `MARLIN_STM32F407VGT6_CCM`) and ran anyway. Build `STM32F429VG_btt`
(USB name becomes `MARLIN_STM32F429VGT6`). Both link at `0x08008000` (32 KB bootloader).

### Last-resort options (not needed in the end)

- **SWD header J1** on the SKR 2 (from the BTT schematic):
  `1 = 3.3V, 2 = SWDIO, 3 = GND, 4 = SWCLK, 5 = RESET`. An ST-Link, or the Pi's GPIO
  with OpenOCD (`raspberrypi-native`: SWCLK GPIO25/pin 22, SWDIO GPIO24/pin 18,
  SRST GPIO18/pin 12, GND pin 20), can read back the whole flash and write firmware
  regardless of the bootloader. Don't connect 3.3V if the board is self-powered.
- **USB DFU**: needs BOOT0 high at power-on. The SKR 2 has **no BOOT0 jumper** —
  BOOT0 is just pulled to GND through R15 (10K). Not worth it.
- Reading the existing firmware back over USB is impossible (Marlin can't dump flash,
  the BTT bootloader has no readback). `FIRMWARE.CUR` on the SD is the only copy.

## Settings across flashes

- Builds with the same EEPROM layout keep settings (the remote test flash did).
- A new layout resets them: `M502`, `M500`, then
  [settings/restore-calibration.gcode](settings/restore-calibration.gcode), then
  re-probe the mesh (`G28`, `G29`, `M500`).

Builds that changed the layout so far: removing the Z2 driver (one fewer stepper
current to store). Before a flash like that, save `M503` output so you can restore.
