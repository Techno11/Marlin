# BIQU B1 SE Plus — IDEX + independent dual Z — Marlin 2.1.3

This branch (`b1-se-plus-idex`) is stock **Marlin 2.1.3** with the BIQU/BTT IDEX
kit support ported forward from BTT's abandoned `SE-Plus-IDEX-2.1.x` branch, plus
the independent-dual-Z setup BTT only ever shipped as a binary.

| Doc | What's in it |
|---|---|
| [PORTING-NOTES.md](PORTING-NOTES.md) | Where every change came from, the X2 step-scaling hack, config decisions |
| [FLASHING.md](FLASHING.md) | How to flash this board (and everything that *didn't* work), remote updates via OctoPrint |
| [settings/](settings/) | `M503` dumps from the old firmware and the calibration-restore G-code |

## The machine

| | |
|---|---|
| Printer | BIQU B1 SE Plus + BTT IDEX upgrade kit, independent dual Z |
| Board | BTT **SKR 2**, MCU **STM32F429VGT6** (not F407! see FLASHING.md) |
| Drivers | TMC2208 UART ×7: X, X2, Y, Z, Z2, E0, E1 |
| X2 + Z2 | On a BTT **EXP-MOT** expansion module plugged into EXP1/EXP2 (M1 = X2, M2 = Z2) |
| Probe | Nozzle strain-gauge (`NOZZLE_AS_PROBE`, enable pin PE8), used for Z homing |
| Display | BTT TFT35 V3 over serial (no wired LCD — EXP ports are used by EXP-MOT) |
| Host | OctoPrint on a Raspberry Pi, USB → `/dev/ttyACM0` |
| Replaced firmware | BTT `firmware-Independent-double-Z.bin`, `Marlin bugfix-2.0.9.3.x (Sep 21 2022 17:31:25)` |

## Build

```sh
pio run -e STM32F429VG_btt        # default_envs is already set to this
# output: .pio/build/STM32F429VG_btt/firmware.bin
```

Use the **F429** env. The old BTT binary was an F407 build that happened to run on
the F429; don't copy that mistake.

## Flash

Normal path (no hardware access needed): OctoPrint → Settings → **Firmware Updater**
→ profile "B1 SE Plus IDEX (SKR 2)" → pick `firmware.bin` → Flash. Printer must be
connected and idle, and the microSD must stay in the board's side slot.

First-time / recovery path and all the gotchas: see [FLASHING.md](FLASHING.md).

## After flashing a build that changes the EEPROM layout

If Marlin's EEPROM version changes, stored settings are reset. Then:

1. `M502` then `M500` (load + save this build's defaults — they already match the old printer)
2. Send [`settings/restore-calibration.gcode`](settings/restore-calibration.gcode) (T1 offset, probe Z offset, `M500`)
3. Re-probe the mesh: `G28`, `G29`, `M500` (bilinear mesh points can't be pasted back in with `G29 W` on 2.1.3 — it reports "Invalid mesh")

## Sanity checklist after a new build

- `M115` shows the new build date; `M122` shows all 7 drivers "connection... OK"
- `M119`: `x_max` is the X2 endstop (on the Z-STOP connector) — TRIGGERED when X2 is parked
- Small Z move: **both Z motors turn the same way** (Z2 direction is not verifiable remotely)
- `T1` then `G28 X`: X2 homes to the **right**
- Command a 50 mm X move on T1 and measure it — checks the X2 4:5 step scaling
- `G34` (Z auto-align, points 12,155 / 230,155) then `G29`
