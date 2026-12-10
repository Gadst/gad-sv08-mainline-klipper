# SV08 Klipper config — file guide (short version)

Full original walkthrough (very detailed, Gad's review pass 2026-12-02) is in the repo
history notes; this is the publish-ready summary. Every file marked ACTIVE is included
from printer.cfg.

- **printer.cfg** — entry point. CoreXY, MCU serials by-id (YOURS WILL DIFFER — edit),
  z_offset seed 2.210, gcode_arcs 0.1, LED, filament sensor, save_variables.
- **mainsail.cfg** — stock Mainsail macro pack (Alex Zellner), vendored UNTOUCHED.
  Do not edit; customize PAUSE/RESUME via your own overrides instead.
- **steppers_64.cfg** — 64 µstep XY (sensorless, sgthrs 75/85, 1.061 A) + Z all-StealthChop.
- **extruder.cfg** — 16 µstep (deliberate: no benefit at 64 for extruder).
- **bed.cfg / fans_and_temp.cfg** — PID bed, hotend heater_fan w/ tach, part cooling
  as ONE fan via multi_pin, MCU fan temperature-controlled.
- **probe_homing_leveling.cfg** — SV08 inductive probe (PB6), probe_pressure (PE12
  z-offset tap), QGL retries 2 (with the heat-soak ritual drift is gone), 9×9 mesh.
- **calibration.cfg** — the heat-soak QGL wrapper (hotend 150 °C parallel with bed,
  2 min dwell), CALIBRATION_ZOFFSET (NOTE: no Z_OFFSET_APPLY_PROBE + SAVE_CONFIG
  chained — double-application poisoned the seed once; macro now ends after the
  module's live apply), BED_MESH wrapper w/ hotend soak.
- **start_print.cfg / end_and_cancel.cfg** — two-phase START_PRINT state machine
  (Prepare→Start via delayed gcode, variable_execute fixed), LCD status colors
  (_LCD_ORANGE heating / _LCD_GREEN printing / _LCD_RED failure / _LCD_DEFAULT idle),
  BED_MESH re-enabled with homing gate + Z10 lift, per-print live z_offset correction
  (Z_OFFSET_CALIBRATION after every QGL — self-heals, never re-saves the seed).
- **pause_resume_fillament.cfg** — sensor-aware PAUSE/RESUME with clog-breaking
  choreography, LOAD/UNLOAD_FILAMENT, M600 routing.
- **macro.cfg** — central tuning panel (_global_var) + CLEAN_NOZZLE (5 mm retract
  before scrub) + M109/M190 as TEMPERATURE_WAIT ±1 °C window.
- **lcd-menu.cfg / lcd_color.cfg / display.cfg** — full LCD menu tree, 4-color status
  backlight, beeper default OFF.
- **resonance_and_input_shape.cfg** — ADXL345 on extra_mcu, live-measured shapers
  (X mzv 54.8, Y mzv 37.8, damping default 0.1) — RERUN SHAPER_CALIBRATE on your
  machine, values are printer-specific.
- **get_ip.cfg** — UDP IP-display helper (left commented out of printer.cfg; the shell
  script itself is not shipped here).
- **saved_variables.cfg** — auto-managed by Klipper, don't hand-edit while running.

Known Klipper quirks in this setup:
- [input_shaper] lives in an include → SAVE_CONFIG can't write overrides for it.
  New shaper values must be edited straight into the file.
- PAUSE/RESUME/CANCEL_PRINT defined in mainsail.cfg AND custom files (rename_existing)
  — include order matters (mainsail first). Watch klippy.log for duplicate-section
  errors on first boot.
