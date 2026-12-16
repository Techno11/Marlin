# BIQU B1 SE Plus — IDEX + dual Z — Marlin 2.1.3

This branch (`b1-se-plus-idex`) is stock **Marlin 2.1.3** with the BIQU/BTT IDEX
kit support ported forward from BTT's abandoned `SE-Plus-IDEX-2.1.x` branch, plus
fixes found while commissioning it on the real printer (Dec 2026) — see
[Lessons from commissioning](#lessons-from-commissioning-dec-2026) below.

| Doc | What's in it |
|---|---|
| [PORTING-NOTES.md](PORTING-NOTES.md) | Where every change came from, the X2 step-scaling hack, config decisions |
| [FLASHING.md](FLASHING.md) | How to flash this board (and everything that *didn't* work), remote updates via OctoPrint |
| [settings/](settings/) | `M503` dumps from the old firmware and the calibration-restore G-code |

## The machine

| | |
|---|---|
| Printer | BIQU B1 SE Plus + BTT IDEX upgrade kit, dual Z motors |
| Board | BTT **SKR 2**, MCU **STM32F429VGT6** (not F407! see FLASHING.md) |
| Drivers | TMC2208 UART ×6: X, X2, Y, Z, E0, E1 (an unused 7th on EXP-MOT M2) |
| Z motors | **Both on the SKR 2's two Z sockets = one driver** (not independent, despite BTT's "Independent double Z" firmware) |
| X2 | On a BTT **EXP-MOT** expansion module plugged into EXP1/EXP2 (M1 = X2; M2 empty) |
| Part fans | T0 = board FAN0 header (PB7), T1 = FAN2 header (PB5) |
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
- `M106 P0 S255` spins **T0's (left)** part fan, `M106 P1` T1's
- `T1` then `G28 X`: X2 homes to the **right**
- Command a 50 mm X move on T1 and measure it — checks the X2 4:5 step scaling
- Gantry level: `G28`, `M420 S0`, `G30 X12 Y155`, `G30 X230 Y155` — difference should be ≲ 0.2 mm
  (fix by hand, see below), then `G29`, `M500`

## Lessons from commissioning (Dec 2026)

Found by testing every subsystem on the real printer after the port. All three were
also wrong in BTT's original firmware.

1. **Part fans were swapped.** BTT's pins put fan 0 on PB5 (FAN2 header), which on this
   printer is T1's fan. Slicer fan commands for T0 cooled T1 and vice versa. Fixed:
   FAN0 = PB7, FAN1 = PB5.
2. **"Independent double Z" was never independent.** `G34` measured a 0.84 mm tilt and
   didn't change it over 5 iterations; `M122` showed **open-load** (`ola`/`olb`) on the
   Z2 driver — no motor on EXP-MOT M2. Both Z motors are on the SKR 2's paired Z
   sockets (one driver). Z2 driver and `Z_STEPPER_AUTO_ALIGN` are now off.
   To get real `G34`: power off, move one Z motor cable to EXP-MOT M2, re-enable
   `Z2_DRIVER_TYPE` + `Z_STEPPER_AUTO_ALIGN` (points 12,155 / 230,155), check direction.
3. **X2 driver sometimes misses its setup at power-on.** After a power cycle `M122`
   showed `X2 0x00:00:00:00 Bad response!` / `Testing X2 connection... Error: All LOW`:
   the EXP-MOT driver came up after Marlin configured the drivers, so it ran at
   defaults (256 µsteps → T1 moves 1/16 of the distance). `M122 I` fixed it, so
   `STARTUP_COMMANDS "M122 I"` now re-inits all drivers after every boot.
   If T1 ever moves strangely, run `M122` and look for "Bad response".

### Leveling the gantry by hand (no G34)

Motors off (`M18`), turn **one** lead screw (T8: 8 mm/turn, so 0.1 mm ≈ 4.5°), finish the
turn in the lowering direction with light downward pressure on that end (there's
slack — small turns of ~10° did nothing), then re-home and re-measure with the two
`G30`s above. Went from 0.84 mm to 0.18 mm in a few rounds; the mesh handles the rest.

Don't unplug a Z motor to move one side with the printer on — that can kill the
driver. With power off it works, but the attempt here made things worse (unclear why),
so hand-turning is the recommended way.
