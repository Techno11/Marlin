# Porting notes — how this config was built (Dec 2026)

## Sources

| Source | Used for |
|---|---|
| [MarlinFirmware/Marlin `2.1.3`](https://github.com/MarlinFirmware/Marlin/tree/2.1.3) | Base code |
| [MarlinFirmware/Configurations `2.1.3`](https://github.com/MarlinFirmware/Configurations/tree/2.1.3/config/examples/BIQU/B1%20SE%20Plus) `BIQU/B1 SE Plus` | Base config (single-extruder B1 SE Plus) |
| [bigtreetech/Marlin `SE-Plus-IDEX-2.1.x`](https://github.com/bigtreetech/Marlin/tree/SE-Plus-IDEX-2.1.x) | BTT's IDEX config + source patches (last commit Mar 2023, never released as a binary) |
| [bigtreetech/BIQU-B1-SE-PLUS](https://github.com/bigtreetech/BIQU-B1-SE-PLUS/tree/master/B1-SE-PLUS-IDEX%20firmware/Marlin) | The binaries actually shipped (2.0.9.3, Sep 2022): `firmware.bin` and `firmware-Independent-double-Z.bin` |
| The printer itself | `M503` / `M502`+`M503` / `M122` / `M119` dumps from the running firmware |

Which binary was on the printer? `M115` build stamp `Sep 21 2022 17:31:25` matches
`firmware-Independent-double-Z.bin` byte-for-byte (the plain `firmware.bin` is `12:01:02`).
`__DATE__`/`__TIME__` change on every build, so that also proved the firmware had
never been rebuilt locally.

## Config: 3-way merge

BTT's branch was based on Marlin bugfix from 2022-12-14, which is ~the `2.1.2` release.
So the config was produced with a 3-way merge:

```
base   = Configurations 2.1.2  BIQU/B1 SE Plus
theirs = BTT SE-Plus-IDEX-2.1.x Configuration*.h
ours   = Configurations 2.1.3  BIQU/B1 SE Plus
git merge-file ours base theirs
```

This isolates *only* what BTT changed for IDEX (~130 lines) instead of diffing
against Marlin's generic defaults (thousands). Conflicts were resolved by hand
(mostly option renames between 2.1.2 → 2.1.3, e.g. `*_ENDSTOP_INVERTING true` →
`*_ENDSTOP_HIT_STATE LOW`, `Z_HOMING_HEIGHT` → `Z_CLEARANCE_FOR_HOMING`,
`USE_*_PLUG` removed).

Then every compile-time default was checked against the *running* firmware: `M502`
(load defaults into RAM) → `M503` → `M501` (restore EEPROM). See
[settings/old-firmware-defaults-M502.gcode](settings/old-firmware-defaults-M502.gcode).
All matched except print acceleration: BTT's later "decrease speed" commit uses 400,
the printer had always run 500 → kept **500**.

## Independent dual Z (reconstructed — then turned off)

> **Update after commissioning:** this printer's Z motors turned out to share one
> driver, so Z2 and `G34` are disabled. See README → "Lessons from commissioning".
> The original reconstruction is kept below for reference.

BTT never published source for the double-Z variant. Reconstructed from the running
printer: `M122` shows a Z2 driver, `M503` shows `M422 S1 X12 Y155` / `M422 S2 X230 Y155`
(G34 points), `M119` shows no Z2 endstop. So:

- `Z2_DRIVER_TYPE TMC2208` (on EXP-MOT M2)
- `Z_STEPPER_AUTO_ALIGN` with `Z_STEPPER_ALIGN_XY { { 12, 155 }, { 230, 155 } }`
- No `Z_MULTI_ENDSTOPS`, no `INVERT_Z2_VS_Z_DIR` (assumed same direction — **verify physically**)

## Source patches (ported from BTT)

| File | Change |
|---|---|
| `module/stepper/indirection.h` | **X2 step scaling** (see below) |
| `module/motion.cpp` | Mirrored mode soft endstop uses `DEFAULT_MIRROR_X_OFFSET` |
| `gcode/control/M605.cpp` | `update_software_endstops(X_AXIS)` after every mode change; mirrored mode also runs `EVENT_GCODE_IDEX_AFTER_MODECHANGE` (`G28X`) |
| `gcode/feature/pause/M125.cpp`, `M600.cpp` | T1 parks at `NOZZLE_PARK_POINT2` (right side) |
| `pins/stm32f4/pins_BTT_SKR_V2_0_common.h` | Behind `#define B1_SE_PLUS_IDEX`: EXP-MOT M1→X2, M2→Z2; `X_MAX_PIN = Z_STOP_PIN` (X2 endstop); `PROBE_ENABLE_PIN PE8` (strain gauge); FAN0=PB7, FAN1=PB5 (**swapped vs BTT**, who had PB5/PB7 — wrong for this printer), controller fan PB6 |

BTT edited the pins file unconditionally; here it's gated by `B1_SE_PLUS_IDEX` in
`Configuration.h` so the stock SKR 2 mapping is untouched otherwise.

### The X2 step-scaling hack — read this before touching stepping options

The X2 carriage needs 64 steps/mm vs 80 for X1 (ratio 4:5). Marlin has no per-carriage
steps/mm for DXC, so BTT replaced `X2_STEP_WRITE` with a macro that drops 1 of every
5 step writes (`X2_STEPS_SCALE 4`, `X2_STEPS_BASE 5`).

Two non-obvious things:

1. **It depends on `static` per expansion site.** Each place the macro expands gets its
   own counter. The ISR's pulse-start and pulse-stop sites each get one, and they run
   in lockstep, so 4 of 5 pulses go out → ratio **0.8**. If both writes shared one
   counter the ratio would be **0.6** (simulated). Don't "clean up" the macro into a
   shared counter.
2. **`EDGE_STEPPING` must stay OFF.** Marlin 2.1.3 enables it by default for TMC
   drivers, and with it `trinamic.h` defines its own `X2_STEP_WRITE` (toggle-on-edge)
   which *silently replaces* the hack → X2 would move 25% too far. It's disabled with
   `NO_EDGE_STEPPING_WARNING` defined to acknowledge the build warning. BTT's own
   branches had square-wave stepping off too.

## Other config decisions

| Option | Why |
|---|---|
| `FILAMENT_RUNOUT_SCRIPT "M600 T%c"` | 2.1.3 requires the `%c` with 2 runout sensors (pauses the tool that ran out) |
| `SDCARD_SORT_ALPHA`, `HOST_START/SHUTDOWN_MENU_ITEM` off | Need MarlinUI; this printer has only the serial TFT |
| `E1_CURRENT 800` | Matches the running printer (`M906 T1 E800`), E0 is 950 |
| `BINARY_FILE_TRANSFER` + `CUSTOM_FIRMWARE_UPLOAD` on | Remote flashing from OctoPrint (see FLASHING.md) |
| TFT Color UI / SPI TFT off | Example config assumed a different screen |
| `STARTUP_COMMANDS "M122 I"` | Re-init TMC drivers after boot; EXP-MOT driver can miss setup at power-on |
| `default_envs = STM32F429VG_btt` | Board's MCU (old env name `BIGTREE_SKR_2_F429`) |
