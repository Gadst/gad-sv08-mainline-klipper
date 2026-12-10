# Sovol SV08 Klipper Config — File Guide

Built 2026-12-01 (Sheala walkthrough with Gad). Active include set per `printer.cfg`: `_64` steppers/extruder, `probe_homing_leveling`, `macro_start_end_cancel_original`, and everything else standard.

## py/ — Klipper extras (source reference)

`py/klippy/extras/` holds two Rappetor GPL-3.0 modules that are already installed in the image (they live in `~/klipper/klippy/extras/` on the printer):

- **`probe_pressure.py`** — `[PrinterProbePressure]`: probing that measures contact pressure rather than just hit/no-hit. Wired into `probe_homing_leveling.cfg`.
- **`z_offset_calibration.py`** — `[ZoffsetCalibration]` + `ZOFFSET_CALIBRATION` command: automated Z-offset routine (probe at `center_xy_position`, compare against `endstop_xy_position` with `internalendstopoffset`, apply the result automatically with z_hop). Replaces the manual `Z_OFFSET_APPLY_PROBE` dance with one command.

These files are mirrored here as readable source. The image already has them installed; config sections live in `probe_homing_leveling.cfg`:

- `[probe_pressure]` — the probe definition using the pressure-aware module (pin `^!PE12`, no XY offset).
- `[z_offset_calibration]` — `center_xy_position: 191,165`, `endstop_xy_position: 289,361`, `z_hop: 10`. Command `ZOFFSET_CALIBRATION` runs it; run `SAVE_CONFIG` after it finishes to persist the offset.

If you build from a fresh image without them: `cp py/klippy/extras/*.py ~/klipper/klippy/extras/` and restart Klipper. Full details in `py/README.md`.

Order below follows printer.cfg's include list.

## printer.cfg
Entry point (repo root of config set; review pass complete 2026-12-02). Includes all 15 functional files in config/; comment toggles select variants (steppers_64 + extruder.cfg active; steppers/extruder_64/start_print_original/probe_accuracy/get_ip commented out — see printer.cfg for the live include block). Defines both MCUs (mainboard + extra_mcu, stm32f103, serial-by-id), corexy kinematics (max_velocity 700, max_accel 40000, minimum_cruise_ratio 0.5 — see dedicated note), z_offset = **2.210** (re-tuned from 2.215, Gad 2026-12-02), virtual_sdcard at ~/printer_data/gcodes, idle timeout 600s running `_IDLE_TIMEOUT`, main LED via [led] module (white PA3 — see note), filament runout sensor (PE9, pause on runout), save_variables, gcode_arcs resolution 0.1 (finer than old 1.0 — see item #16). SAVE_CONFIG block dropped from edited copy. `# PLEASE REMOVE THIS WHEN USING EDDY` fossil comment stays — not actionable, no eddy installed.

## mainsail.cfg
Stock Mainsail client macro pack, untouched (Nov 2024). Provides CANCEL_PRINT/PAUSE/RESUME (wrap Klipper base via rename_existing), pause-at-layer features, park helper, temp-guarded extrude/retract. `_CLIENT_VARIABLE` customization block fully commented — defaults: park rear-right (max-5mm), 2mm lift, 1mm retract @35mm/s. Re-declares [virtual_sdcard] identically to printer.cfg (harmless duplicate).

## timelapse.cfg
Stock Moonraker-timelapse macros v1.15, unchanged. Frame-taking with optional park (default center) + retract, HYPERLAPSE ACTION=START/STOP, TIMELAPSE_RENDER with spinner, stream-delay test macro. User settings live in moonraker.conf's [timelapse]; this file integrates with mainsail.cfg PAUSE/RESUME dynamically.

## steppers_64.cfg  (active; steppers.cfg = older 16µstep version)
The fine-tuned variant, Nov 29 2024. XY: microsteps 16→64, rotation_distance 40→39.800 (calibrated), interpolate off, run_current 1.061A (older comment trail shows 1.5→1.1→1.061), sensorless homing thresholds driver_sgthrs X:75 Y:85 (tuned per axis), spreadcycle tuning (TBL 1, TOFF 3, HSTRT 7, HEND 5), stealthchop for XY disabled. Z/Z1/Z2/Z3: microsteps 64, interpolate off, run_current 0.566A, stealthchop stays (999999), driver tuning present but commented out. All sensorless XY via tmc virtual_endstop; Z endstop = probe. gear_ratio 80:12 on all Z. WHY: 64µstep + interpolation off for smoothness at tolerable MCU load; currents lowered to fight heat/skipping; sgthrs raised per-axis to stop false/missed sensorless triggers.

## extruder_64.cfg  (COMMENTED OUT 2026-12-02; extruder.cfg 16µstep is now ACTIVE)
Nov 29 2024. Extruder on extra_mcu, microsteps 16→64, rotation_distance recalibrated to 6.604 (trail: 6.5→6.745→6.475→6.435→6.604 — iteration after microstep change), interpolate off, run_current 0.8A, hold default, spreadcycle tuning (TBL 1, TOFF 3, HSTRT 7, HEND 8). Same 110k thermistor curve (25°C/110k, 100°C/7008, 220°C/435). verify_heater max_error 120.

## bed.cfg
Bed heater PA0, 100k thermistor PC5 with own 3-point curve, max 105°C, PID (kp 65.165/ki 1.285/kd 825.973 — retuned from older 73.571/1.820/783.849 kept in comments). verify_heater: 5°C hysteresis, 2°C/40s gain. Unchanged since Jul 2024.

## fans_and_temp.cfg
Hotend fan (heater_fan, on at extruder ≥50°C, tachometer wired on PA1 of extra_mcu... actually tach pin extra_mcu:PA1). Part cooling = ONE [fan] driving BOTH model fans via multi_pin (extra_mcu:PA7 + PB1) — front/back split variants commented out. Chamberfan generic on PA2 (dumb on/off; temp-controlled version commented). MCU fan = temperature_fan on HOST temp, target 50°C, hardware PWM, min 30%, PID (Ki raised 0.2→5.0 through tuning), from the Reddit SV08 Noctua-mod thread (but fan is not Noctua 24V PWM — that warning in comments). Sensors exposed: mcu_temp, Host_temp, Toolhead_Temp.

## probe_homing_leveling.cfg  (active)
Stock SV08 inductive probe (extra_mcu:PB6, offset -17/+10), 3-sample median, tolerance 0.016, 3 retries. probe_pressure on PE12 (z_offset_calibration scripts use it). QGL 4 points, tolerance 0.05, max_adjust 30. z_offset_calibration: center 191,165; physical endstop tap at 289,361 (the only contact-touch routine; plain G28 Z is contactless — probe triggers ~2.215mm above bed). homing_override: safe-homing choreography — Y first, 2s settle, then X (sensorless needs settled gantry), park at bed center 191,165 before Z-home so probe reads flat area; X-only/Y-only homings also park at center. bed_mesh: 9×9 bicubic over 10,10→333,340, pps 3×3, adaptive margin 5mm, fade 0→10mm.

## probe_homing_leveling_accuracy.cfg  (INACTIVE — printer.cfg uses the non-accuracy one)
Accuracy dial-in variant (May 2024). Probe: average instead of median, tolerance halved to 0.0075, 10 retries, retract 5mm, slow moves 350. QGL retry_tolerance 0.0075. Known quirk: duplicate `speed:` lines (15.0 then 5.0 — last wins). Use file for PROBE_ACCURACY testing / probe calibration sessions, swap include for that, then swap back.

## resonance_and_input_shape.cfg
ADXL345 on extra_mcu PB12 (SPI, lives on the toolhead/extra board — separate chip from the display, no conflict with EXP2_4=PB12 mainboard). Resonance sweep 1–100Hz at point 175,175,30. Shaper: X=ZV @60.6Hz, Y=EI @75.2Hz, damping_ratio 0.001 (unusually low vs Klipper default 0.05 — possibly from custom analysis session; re-run SHAPER_CALIBRATE if ringing appears). Unchanged since Sep 2024.

## display.cfg
Stock mini-LCD: UC1701 128×64 mono on mainboard EXP1/EXP2, soft SPI, encoder + inverted click, contrast 63, beeper pin (default off), 3× neopixel backlight (Screen_Colour, muted violet 0.5/0.4/0.7 — macro_lcd_color.cfg changes it). All pins mainboard; aliases EXP1_*/EXP2_*.

## macro_calibration.cfg
Temperature-aware calibration wrappers (custom). Pattern: heat bed to `_global_var.bed_mesh_calibrate_target_temp` before any leveling (aluminum gantry/steel bed shift with heat). QUAD_GANTRY_LEVEL / BED_MESH_CALIBRATE / PROBE_CALIBRATE all wrap base with heat-wait-home logic; BED_MESH_CALIBRATE forces ADAPTIVE=1 by default; PROBE_CALIBRATE jumps TESTZ Z=-4 to speed manual dance. CALIBRATION_ZOFFSET = full ritual (QGL → 65°C → CLEAN_NOZZLE → Z_OFFSET_CALIBRATION → APPLY → SAVE_CONFIG); _auto_zoffset/_Delay_Calibrate can auto-trigger it. G34 = clear mesh, home, QGL, home Z, park center. bed_mesh_init loads 'default' profile at boot. TEST_BELT shows x/y shaper freqs on LCD once.

## macro_start_end_cancel_original.cfg  (ACTIVE start/end set)
Two-phase START_PRINT state machine ('Prepare'→'Start', advanced via _print_start_wait delayed gcode from macro_calibration.cfg): home if needed → abort via CANCEL_PRINT if filament sensor empty → heat to slicer targets (skips if already hot) → QGL only if not already applied → BED_MESH_CALIBRATE ADAPTIVE=1. END_PRINT: tip-shaping retract if filament present & hot (E-2 fast + E-2 with 0.2 Z-lift), Z+10 capped, park hardcoded X0 Y360, fans/heaters off, steppers released, factors reset to 100%, state reset. CANCEL_PRINT (wraps Mainsail CANCEL_PRINT_BASE): sensor-guarded retract, Z+10, park via cancel_park (X0 Y350), cleanup, state reset. All numbers from _global_var in macro.cfg.

## macro_pause_resume_fillament.cfg  (ACTIVE — overrides mainsail PAUSE/RESUME, included after it)
Custom filament-aware pause/resume. PAUSE: Z+5 capped by z_maximum, park at pause_park (X0 Y0), keep nozzle hot, then by sensor state: filament present = simple retract (pause_park.e = 1mm); filament MISSING = clog-breaking choreography (E+95 burst, staged pulls E-10@1500, E-20@600, 3s wait, E-50@300) to clear the melt zone; STATE=filament_change forces that sequence. RESUME: refuses without filament (sensor check), reheats + M109-waits if cold, purge E30+E10 slow, then base resume; normal mode re-extends the pause retract first. LOAD_FILAMENT / UNLOAD_FILAMENT: heat to load_filament_extruder_temp (230) or keep existing target, refuse during active print; load = E75+E30 feed + E-2 tip cut; unload = E+25 decompress + staged E-10/-20/-50 leaving a clean cool end; nozzle off afterwards if it started cold.

## macro.cfg  (ACTIVE)
**Central tuning panel — `_global_var` holds every number the other macros use:**
```ini
pause_park   : x=0,   y=0,   z=10, e=1       # PAUSE parks front-left X0 Y0
cancel_park  : x=0,   y=350, z=10, e=1       # CANCEL parks back-left X0 Y350
z_maximum_lifting_distance: 345
pause_resume_travel_speed: 150
bed_mesh_calibrate_target_temp: 65       # all leveling runs at 65°C bed
load_filament_extruder_temp: 230
heat_soak_time: 0                        # disabled
```
**CLEAN_NOZZLE:** brush wipe at front-right bed edge (X315–352, Y356–360). Heat to 200 then cool to 130 (soft blob removed first pass, crisp fine pass), fan blast, two full wiggle passes, fan off, re-home Z. **GAD'S NOTE 2026-12-01: wanted behavior = retract filament BEFORE cleaning the nozzle — NOT yet implemented, macro currently goes straight to cleaning.**

## GAD'S FINALIZE LIST 2026-12-01 (planned changes, not yet implemented)
Context: printer worked "with few glitches" since ~2 years, never finalized; firmware kernel update prompted this finalization pass.
1. **Probe heat-soak before leveling:** heat-soak the inductive probe together with the bed — it sits near the hotend, so also heat the **hotend to ~130–150°C** for a few minutes before QGL/mesh. Current QUAD_GANTRY_LEVEL wrapper only heats the bed (65°C).
2. **QGL retries 5 → 3:** `retries: 5` in probe_homing_leveling.cfg [quad_gantry_level] is too many; reduce to 3. (retry_tolerance 0.05 stays.)
3. **CLEAN_NOZZLE: retract filament BEFORE cleaning** (from macro.cfg note above).
4. **LCD status colors:** restore LCD_ORANGE/RED/GREEN wiring from the disabled macro_start_end_cancel.cfg into the active macros; fix or remove the messy color section in the LCD menu (per macro_lcd_color.cfg note).
5. **Purge/blob before print:** current blob + 2 purge lines come from ORCASLICER's machine start G-code, NOT the macros — START_PRINT hands off straight after BED_MESH_CALIBRATE. Decide: either edit the slicer profile, or (better) build a printer-side prime routine in START_PRINT (blob/purge chute on printer side so every slicer behaves the same) and delete it from the slicer start G-code.
6. **Z-offset never finalized:** never trusted the sensor/probe for offset — manually re-calibrated z offset every few prints. Printer has z_offset 2.215 (inductive probe) and probe-homes Z at bed center, but Z_OFFSET_CALIBRATION ritual (CALIBRATION_ZOFFSET macro exists, and the disabled custom START_PRINT ran Z_OFFSET_CALIBRATION after QGL) has never been properly dialed in. Goal: probe-based z-offset that actually works so manual offset babysitting stops — likely run full Z_OFFSET_CALIBRATION → APPLY → SAVE once, verify on real print, then let the macros use it per-print (restore the post-QGL auto calibration from the disabled macro if consistent).
7. **OrcaSlicer profiles finalize:** create SV08 profiles running at **70% and 50% speed** (printer occasionally too fast for some prints) — as derived profile variants (scale vel/accel or set machine speed multiplier). Plus a batch of other Orca changes Gad wants (to be enumerated at the session). OrcaSlicer MCP is wired (openclaw.json, port 13131, token) — settings/presets editable live once the app is open.
8. **Printer security (after setup done):** change root AND user passwords on the printer (current password is just "sv08").
9. **Finish Wi-Fi setup:** only LAN cable connection is set up so far; Wi-Fi still to be configured.
10. **If Wi-Fi/LAN unstable:** check cabling/antenna first — this image (mainline Sovol DTB) already runs the eMMC at the correct factory 45 MHz; no patch applies or needed.
11. **Storage expansion:** free space on the printer is under 1 GB — add/resize an SD card if timelapse is wanted (frames go to /tmp, videos to ~/timelapse/ per moonraker.conf [timelapse]).
12. **USB automount** on the printer (for plugging in a USB drive with gcodes/media).
13. **Timelapse trial run:** wire it properly (uncomment/enable park in timelapse.cfg, confirm Orca injects TIMELAPSE_TAKE_FRAME) and test on a small ~1h print — Gad never used it, suspects gimmick, wants to try once. Note: layer-change timing only; mid-infill frames possible but ugly. Storage warning applies (item 11).

## macro.cfg  (ACTIVE) — continued: M109/M190 overrides
Replaced blocking heat+wait with `TEMPERATURE_WAIT MINIMUM={s-1} MAXIMUM={s+1}` — waits for a ±1°C window around target. Accurate settle, no premature release, no dead-hangs; all heating waits elsewhere use this.
M600 → `PAUSE STATE=filament_change` (routes to the custom sensor-aware PAUSE). _IDLE_TIMEOUT (600s from printer.cfg): mid-pause = echo only; otherwise steppers + heaters off. \_ALL_FAN_OFF = M106 S0 + M107 (120s exhaust-fan run-on commented out). Utilities: CENTER (bed center), BEEP (10ms piezo), mainled_on/off, [force_move] enabled.

## macro_lcd_color.cfg  (ACTIVE)
Color API for the LCD's 3 neopixel backlight. `LCD_DEFAULT` = muted violet 0.5/0.4/0.7 (matches display.cfg boot color), plus one-macro color set: LCD_RED, _ORANGE, _GREEN, _BLUE, _PURPLE, _CYAN, _YELLOW, _WHITE, _BLACK. Only actively used by the DISABLED files: `macro_prepare_print.cfg` (LCD_ORANGE during preheat) and `macro_start_end_cancel.cfg` (custom variant — ORANGE heating / RED failure / GREEN ok), the active `macro_start_end_cancel_original.cfg` doesn't call any. Kept around as utility color knobs.
**GAD'S NOTE 2026-12-01:** intent was to use the LCD backlight color so he can see from a distance whether everything is OK (e.g. green printing / orange heating / red failure). Two open TODOs: (1) wire the color macros into the ACTIVE start/end/cancel macros (status colors), and (2) either break each color into its own LCD menu entry, or remove the color section from the LCD menu — it's currently a mess in the menu.

## sovol-lcd-menu.cfg  (ACTIVE)
The mainboard LCD's entire menu tree (Klipper [menu] system, 20KB). Main menu indexes: Tune(1) with speed/flow/fans + LED **dimming slider** (not just on/off), Save & Exit (= Z_OFFSET_APPLY_PROBE + SAVE_CONFIG), Change filament(2, only during print — PAUSE then LOAD/UNLOAD), Resume/Pause/Cancel(3), Prepare(4) preheats PLA65/200 PETG75/230 ABS90/260, Levelling(5) — Calibrate Zoffset via _Delay_Calibrate auto-ritual + QGL + adaptive Bed Mesh w/ SAVE_CONFIG, Print(6, vsdlist), Control(7) exhaust fan on/off+speed, Move(8) 10/1/0.1mm axis joggers, Filament(9), Advanced(10) — **Belt test** (SHAPER_CALIBRATE TEST=1 + restart), **Auto-Calibrate** (ACCELEROMETER_QUERY + G28 + SHAPER_CALIBRATE + SAVE_CONFIG), PID tune both heaters, **Shutdown host** (remote method via Moonraker). Info page = "SV08 Mainline Klipper v0.1b". Stock Sovol items (octoprint, temp, old filament feeds, Obico link, factory reset) disabled at the bottom. Commented-out relics: manual Z-offset slider (needs old Sovol-modified menu.py), timelapse toggle, Show IP.
Auto-generated only: print list sorted date_desc. Everything else defaults.

---

## Not included / disabled (for reference)
- `steppers.cfg`, `extruder.cfg` — previous 16µstep versions (superseded by _64)
- `macro_start_end_cancel.cfg` — custom start/end macros (disabled, original stock active instead); uses LCD_ORANGE/RED/GREEN status colors
- `macro_start_end_cancel_original.cfg` — ACTIVE start/end macro set
- `saved_variables.cfg` — persistent vars (shaper freqs, offsetadjust etc.); auto-managed, see below
- `moonraker.conf` — Moonraker web API config, see below
- `sovol_original_macro.cfg`, `macro_prepare_print.cfg`, `macro_start_end_cancel.cfg` — commented-out/disabled, see below

## moonraker.conf  (ACTIVE, on printer)
Moonraker server on port 7125 (klippy UDS at /home/**biqu**/printer_data/comms — note: stock BTT CB1 image user, not sovol). Trusts all RFC1918 LAN ranges + localhost; CORS open for *.lan/*.local/localhost/Mainsail/Fluidd remote fronts. Components: octoprint_compat, history, update_manager (dev channel, weekly refresh) tracking 4 repos — moonraker-timelapse, mainsail-config, mainsail (web/stable), crowsnest.
**[timelapse] block:** standard paths only — output `~/timelapse/`, frames `/tmp/timelapse/`, ffmpeg `/usr/bin/ffmpeg`. **Park-head-before-frame is NOT configured here** (no park_time/park settings — that lives on the Klipper side in timelapse.cfg, where it's also commented out). So: camera just snaps wherever the head happens to be.
`.bkp` file: empty/nonmeaningful backup.

## 2026-12-02 REVIEW STATUS (Gad's review pass)
Gad reviewed every file one by one on 2026-12-02 — the reviewed list became the include block used in printer.cfg. Review decisions, with his changes:

- **bed.cfg** — OK, unchanged.
- **display.cfg** — OK; **beeper enabled**.
- **extruder.cfg (16µstep)** — now ACTIVE; **extruder_64.cfg commented out**. Gad's call: no benefit running the extruder at 64µstep (only adds step-pulse load). List keeps `[include extruder.cfg]`, `#[include extruder_64.cfg]`.
- **fans_and_temp.cfg** — OK; **commented out `[temperature_sensor Host_temp]`** (duplicate of host temp shown in display/Mainsail). Content otherwise as documented above (hotend heater_fan w/ tach, multi_pin part cooling PA7+PB1 as one [fan], chamberfan PA2 dumb, MCU fan = temperature_fan PID on host temp @50°C min 30%).
- **get_ip.cfg** — OK, and it's now INCLUDED in the reviewed list (was disabled). Command path changed to `/home/sv08/get_ip/get_ip.sh` (user home sv08, not biqu); **deploy target is the printer's `/home/sv08/get_ip/`** (the get_ip.sh + send_ip.py scripts are NOT in this repo — only get_ip.cfg, which calls them) (reminder.txt: `chown sv08:sv08 when copied`). Scripts unchanged otherwise: get_ip.sh calls send_ip.py → UDP-socket IP detection → POST M117 to Moonraker :7125.

## saved_variables.cfg  (auto-managed — don't hand-edit while Klipper runs)
Klipper's persistent [save_variables] store: `filepath`/`last_file` (pause/resume state), `offsetadjust`, `power_resume_z` (power-loss recover Z), `was_interrupted`, `x_freq`/`y_freq`/`show_freq` (input shaper results for LCD display). All currently defaults/empty — reset since last reload.

14. **Exhaust charcoal filter:** Gad bought activated-charcoal sponge sheets but never printed the exhaust filter holder — design + print one for the exhaust fan (P3), slot the charcoal sponge in. Pair with the exhaust-fan run-on idea if desired.

15. **Replace MCU/electronics fan with 80mm or 120mm:** current stock controller fan is small/noisy — swap to a bigger, quieter 80 or 120mm fan (also covers the fans_and_temp.cfg controller-fan config if pin/speed behavior changes).

16. **DONE 2026-12-02 — gcode_arcs resolution:** printer.cfg now `resolution: 0.1` (was 1.0). Gad applied the finer value; smoother arcs, more segments, CPU fine. CLOSED.

## sovol_original_macro.cfg  (disabled — stock Sovol glue)
Stock Sovol M106/M107 override: for any fan other than P3 (exhaust) it hard-couples the command to fan0+fan1 (part/aux fans move together), so slicer fan commands hit both part fans at once. Not needed with the current setup.

## macro_prepare_print.cfg  (disabled — one-liner)
PREPARE_PRINT = LCD_ORANGE + BEEP + `M117 PREHEAT {filename}`. The missing color link in the planned scheme (orange heating → green printing → red failure).

## macro_start_end_cancel.cfg  (disabled — Gad's custom rewrite; the active `_original` superseded it)
Same two-phase START_PRINT state machine ('Prepare' → 'Start') that survives in the ACTIVE file, but this version kept the LCD color calls the active version dropped:
- START_PRINT: filament check (LCD_RED + cancel if empty) → nozzle preheat 100 → home → bed heat to mesh-calibrate-temp minimum → optional heat-soak (from _global_var.heat_soak_time) → QGL if not applied → G28 Z again after QGL → Z_OFFSET_CALIBRATION → final temps → flip state → delayed-gcode pass 2 = LCD_GREEN + "Printing". Croatian inline comments from the tuning era ("a prije ovoga sz iščupa glavu", "ovde si zajeba...", "ovo fizicki test").
- END_PRINT: retract 25mm if filament present + hot enough, tip-shape (E-2 + Z0.2), lift Z+25 capped at 345, park X5 Y350 (active version parks X0 Y360), fans off, heaters off, speeds 100%.
- Custom CANCEL_PRINT (wraps CANCEL_PRINT_BASE): retract cancel_park.e, +10mm Z, park at _global_var cancel corner, reset START_PRINT state to 'Prepare'.
NOTE for the colors finalization: LCD_ORANGE/RED/GREEN wiring lives HERE, disabled — restore it into the active macro set rather than reinventing.

Remaining loose files: `config-20261009-094101.zip` + `gcodes-20241020-154310.zip` — old config/gcode backups.
Full eMMC backup image: `/mnt/Work/sovol_sv08_work_in progress/gad_sovol.img` (+.xz), clean install, gcode dir `/home/sv08/printer_data/gcodes` (empty, Klipper via kiauh under /home/sv08).

## 2026-12-02 eMMC RESIZE — DONE (boot verified on printer)
Goal: shrink 1 GiB boot partition to 256 MiB, give the reclaimed space to root. Two failed attempts taught the real procedure.

**Final layout (verified, boots):**
- p1 BOOT (FAT32): sectors 8192–532479 = 256 MiB. Fresh `mkfs.vfat -F 32 -n BOOT`, all boot files byte-copied from gad_sovol.img p1 (uInitrd/Image verified identical).
- p2 armbi_root (ext4): sectors 534528–15269887 = ~7.06 GiB, aligned, zero gaps. Fresh `mkfs.ext4 -U 8c362f28-3b90-4291-96f4-3145db2a0870 -L armbi_root` + full `rsync -aAXH` copy from gad_sovol.img p2.
- Root now 83% used (was 91%). Same fs UUID kept → armbianEnv.txt untouched.

**fstab fix:** the new FAT32 got a new UUID — `/boot` line updated EC4E-0883 → 5C0D-58ED. (Symptom was a 90s dev-by-uuid hang after NetworkManager, then emergency mode.)

**Lessons (why attempt 1 black-screened and attempt 2 rescued it):**
1. ext4 shrink `resize2fs -M` never moves the fs start — in-place partition shrink leaves an unreachable gap before the fs. Gap-free reclaim requires mkfs-at-new-start + full copy.
2. FAT32 has the same anchoring but worse: shrin**king the partition** without shrink**ing the fs** leaves uInitrd clusters beyond the cut → black screen, no boot at all. A fresh FAT32 + file copy is the clean fix (fatresize on this box wouldn't run).
3. Fresh FAT32 = new UUID → fstab must follow immediately.


**Backups:** `gad_sovol.img` (pre-resize full backup; the fallback) + `emmc-mainline-backup-2026-11-30.img`. The intermediate `sovol-gad-resized.img(+.zst)` backups were deleted after the successful rebuild.

## 2026-12-02 LCD DISPLAY FIX (SV08, HDMI screen)
Screen was 180° upside-down (Sovol default quirk, unrelated to eMMC work). Fixed live + persistently on the printer:
- `/etc/X11/xorg.conf.d/10-rotate-ud.conf`: fbdev `Option "Rotate" "UD"` (display 180°) + touchscreen InputClass `TransformationMatrix "-1 0 1 0 -1 1 0 0 1"` (touch 180°).
- Verified via remote verification (xrandr change + xinput matrix + user tap test), survives reboot via the Xorg file.
- Klipper config repo needs nothing — display fix lives printer-side only.

## steppers.cfg — REVIEWED OK (2026-12-02)
- X/Y: `stealthchop_threshold: 0` (SpreadCycle) — required for sensorless homing (StallGuard/sgthrs 70 + diag pins); highest speeds, best torque.
- Z (all four): `stealthchop_threshold: 999999` (StealthChop always) — slow, heavy, silent; homes via probe, no sensorless conflict.
- `hold_current` omitted everywhere — per Klipper docs (TMC_Drivers.html): "Prefer to not specify a hold_current". Z-motor specific warning: hold_current on idle Z can cause uncommanded Z movement during bed_mesh/probing — and this setup uses bed_mesh (bed_mesh_calibrate_temp 65), so omitting holds is the correct call.
- GAD'S NOTE: Gad verified reasoning and approved. (see printer.cfg)

## mainsail.cfg — REVIEWED OK (2026-12-02)
- Stock Mainsail client macro base (Alex Zellner distribution), included FIRST in printer.cfg — confirmed by Gad (top of his live printer.cfg). Include order correct: mainsail.cfg's PAUSE/RESUME/CANCEL_PRINT (rename_existing to *_BASE) must come before the custom macro wrappers.
- _CLIENT_VARIABLE stays commented → defaults: park back-right (max-5), retract 1mm, no fw_retract, no runout sensor wired in.
- GAD'S NOTE: do not edit this file (vendor-updated with Mainsail releases). Customization happens in printer.cfg via uncommented _CLIENT_VARIABLE, not here.
- **PENDING (Gad's order 2026-12-02): when we review/edit macro_start_end_cancel.cfg (custom variant), REMIND: add LCD_DEFAULT to END_PRINT + CANCEL_PRINT cleanup, so back light returns to idle violet after print end/cancel.** Palette finalized in macro_lcd_color.cfg: DEFAULT · RED (softened GREEN=0.08) · ORANGE · GREEN; WHITE/BLACK/YELLOW/CYAN/BLUE/PURPLE deleted per Gad (no references existed).

## 2026-12-02 RENAMES (Gad)
- `sovol-lcd-menu.cfg` → **lcd-menu.cfg**, `macro_lcd_color.cfg` → **lcd_color.cfg** (both at top level).
- Final call steppers: `[include steppers_64.cfg]` is active, `#[include steppers.cfg]` commented out. Gad flipped the steppers decision from this morning: 64µstep set (sgthrs 75/85, run 1.061, rot_dist 39.8) wins, not the 16µstep. FINAL DECISION (Gad 2026-12-02, on-the-fly review): steppers = 64µstep active, extruder = 16µstep active. Intentional asymmetry — heavy XY axes get 64µstep, extruder stays 16. Confirmed by Gad, no flag needed.
- lcd_color.cfg reviewed in README as macro_lcd_color.cfg (palette: DEFAULT/RED softened/ORANGE/GREEN).
- Stock Sovol originals parked as `sovol_original_macro.cfg`-style backups locally, not deleted (see 'Not included / disabled').

## pause_resume_fillament.cfg — REVIEWED 2026-12-02 (renamed from macro_pause_resume_fillament.cfg)
Custom filament-sensor-aware PAUSE/RESUME overriding Mainsail defaults; LOAD_FILAMENT/UNLOAD_FILAMENT refuse during print; all numbers from _global_var. Full behavior as documented in prior section (park X0 Y0, Z+5, cold-guards, clog-breaker E+95→-10→-20→wait→-50, M600→STATE=filament_change, prime E30+E10 on resume, heater dropped only if nozzle started cold).
Changes: M117 "Pause Print!!!"→"Paused", "Printing now!!!"→"Printing" — uniform short status language (Paused/Printing/Done/Print canceled!) per Gad's approved style. 800x480 screen: all messages short by design.

## probe_homing_leveling.cfg + _accuracy.cfg — REVIEWED 2026-12-02 (Gad keeps BOTH, confirmed)
Backstory per Gad: had leveling problems; _accuracy was the diagnostic test rig that revealed the fault was MECHANICAL on one Z axis (not probe/noise). Active file = daily driver (median, tolerance 0.016, QGL max_adjust 30); _accuracy = lab rig kept for future diagnostics (average, 0.0075, retries 10, max_adjust 10). Known quirk: _accuracy [probe] has duplicate speed: lines (15.0 then 5.0, last wins = 5.0) — harmless, noted only. Shared skeleton: probe PB6 -17/+10, probe_pressure PE12 for z_offset endstop tap, QGL overscanned corners, homing_override with Y-then-X + G4 P2000 settle (sensorless anti-false-trigger), center-referenced Z home, 9x9 bicubic mesh.

## start_print.cfg + end_and_cancel.cfg — SPLIT + FIXED + COLORS 2026-12-02
Files split from macro_start_end_cancel.cfg (pre-edit backups kept locally).
THE WALL, root-caused with Klipper docs (Command_Templates.md §Variables/§Delayed Gcodes): [_print_start_wait] in macro_calibration.cfg reads printer['gcode_macro START_PRINT'].execute — variable never declared via variable_execute → Jinja Undefined error kills delayed gcode → START_PRINT never re-calls → state stuck after final heating (no GREEN, no "Start!"). Confirmed: undeclared keys error out; delayed re-call via UPDATE_DELAYED_GCODE is the sanctioned pattern.
Fix in start_print.cfg: variable_execute: True declared; set True before arming _print_start_wait; set False in 'Start' branch so the loop terminates. Start branch also ends the delayed loop instead of re-arming forever.
Colors (step 2, Gad approved): start_print.cfg LCD_ORANGE at Prepare start, LCD_RED on no-filament, LCD_GREEN in Start branch. end_and_cancel.cfg LCD_DEFAULT after Finish Print console msg AND before "Ready" in CANCEL. M117 cosmetics: Finish Print!!!→Done, Cancel Print!!!→Print canceled!, Ready stays. Pending item (LCD_DEFAULT on end/cancel) CLOSED.
BED_MESH_CALIBRATE still commented (crash note = finalize item #17, untouched).

## macro_calibration.cfg — REVIEWED 2026-12-02 (left AS-IS, Gad: "its ok")
Contains: CALIBRATION_ZOFFSET (QGL→bed65→clean→Z_OFFSET_CALIBRATION→APPLY→SAVE_CONFIG), _auto_zoffset/_Delay_Calibrate (menu-wired, lcd-menu 315), QUAD_GANTRY_LEVEL wrapper (bed-to-65 preconditioning — where the mesh-temp doctrine lives; START_PRINT's QGL inherits it), PROBE_CALIBRATE wrapper (bed 65, full G28, TESTZ -4 headstart, renamed BASE), BED_MESH_CALIBRATE wrapper (bed 65, home, clear, ADAPTIVE=1, cools if started cold — the SAFE mesh path; START_PRINT crash note is about raw in-mesh probe clearance, item #17), G34 (realign+park), bed_mesh_init (loads profile 'default' on boot), _print_start_wait (NOW SOUND post start_print.cfg fix). Two harmless fossils left by choice: TEST_BELT delayed gcode (show_freq=1 never set anywhere — dead wiring from old resonance flow) and _print_start_wait 'Heating' console msgs (states don't exist in this variant). No changes made.

## resonance_and_input_shape.cfg — REVIEWED + FIXED 2026-12-02
ADXL345 on extra_mcu PB12; resonance_tester single point 175,175,30 (bed center, pairs with G34 park), accel_per_hz 50 (gentler than default 75), sweep 1-100Hz, slow 0.5Hz/s. input_shaper baked results: X=ZV@60.6, Y=EI@75.2.
FIX applied (Gad approved, web-verified against Klipper docs Resonance_Compensation.html): damping_ratio_x/y 0.001 DELETED — bad/stale value (docs default 0.1; real-world range 0.04-0.1 per community measurements). Klipper default 0.1 now applies implicitly, noted in config comment. Frequency/shaper values left as-is — Gad will rerun SHAPER_CALIBRATE when the printer runs (lcd-menu items SHAPER_CALIBRATE available), which will rewrite these.

## macro_prepare_print.cfg — REVIEWED 2026-12-02 → PARKED
Stock Sovol macro (LCD_ORANGE + BEEP + M117 "PREHEAT <filename>"). Review verdict: ORPHAN — no call sites anywhere in the current config (START_PRINT covers the stage itself with its own color/status flow), and the file wasn't even included. Decision (Gad): parked (kept locally, not deleted), excluded from the repo — START_PRINT covers the same stage.

## timelapse.cfg — REVIEWED 2026-12-02 → PARKED
Stock upstream timelapse macro pack v1.15 (fryakatkop/alexzeller, GNU GPLv3) — unmodified. Inert in this build: moonraker timelapse component not installed, so timelapse_newframe/timelapse_render remote methods are no-ops; macro default enable=False. Decision (Gad): excluded from the repo, `[include timelapse.cfg]` REMOVED from printer.cfg. Re-add include + install component if timelapse ever becomes a thing.

### printer.cfg fossil-comment note (logged 2026-12-02, ahead of final edit)
The `# PLEASE REMOVE THIS WHEN USING EDDY` comment above `[probe] z_offset = 2.215` is a fossil comment for a hardware upgrade Gad does NOT currently have (no eddy probe installed; possibly future). Not actionable now — do NOT flag again. It only becomes relevant on the day an eddy probe replaces the PB6 inductive probe. z_offset now 2.210 (re-tuned 2026-12-02).

### printer.cfg minimum_cruise_ratio note (2026-12-02)
`minimum_cruise_ratio: 0.5` — NOT a round-trip typo of the old max_accel_to_decel 10000/40000 (which would convert to 0.75). Likely picked up from a guide (Gad: "maybe copied from internet"). Klipper docs post-2024 deprecation commonly suggest 0.5; every move spends ≥50% of move time at cruise velocity. DO NOT "fix" to 0.75 — 0.5 is intentional/acceptable. Explanatory comment lines about the deprecated option are cosmetic fossils, may be cleaned during the final printer.cfg edit.

## PRINTER.CFG FINAL SWEEP incl-sanity check (2026-12-02)
printer.cfg verified complete: all 15 functional includes present, includes (mainsail, macro, display, lcd-menu, lcd_color, probe_homing_leveling, start_print, end_and_cancel, pause_resume_fillament, steppers_64, extruder, bed, fans_and_temp, calibration, resonance_and_input_shape). Deliberately excluded: start_print_original (fallback), probe_homing_leveling_accuracy (test), steppers + extruder_64 (µstep decision), get_ip, and parked files (timelapse, macro_prepare_print, sovol_original_macro). All cross-file dependencies resolve (LCD colors, BEEP, _global_var, _IDLE_TIMEOUT, CANCEL_PRINT, _CLIENT_VARIABLE).

### Known duplicates (verified identical or order-dependent):
- [virtual_sdcard] in printer.cfg AND mainsail.cfg — identical values, tolerated by Klipper. Keep single-source if ever edited.
- [pause_resume] in printer.cfg AND mainsail.cfg — no conflicting values.
- **[gcode_macro PAUSE]/[RESUME]/[CANCEL_PRINT] defined in BOTH mainsail.cfg and custom files (pause_resume_fillament.cfg, end_and_cancel.cfg), all with rename_existing.** Include order: mainsail first, custom later. MUST verify at first klippy start (watch log for "must be unique" error); if it errors, comment the mainsail PAUSE/RESUME/CANCEL bodies.

### DEPLOY CHECKLIST (first printer boot with new config):
1. Watch klippy.log/startup for duplicate-section or macro-override errors (esp. PAUSE/RESUME/CANCEL_PRINT).
2. Confirm START_PRINT reaches 'Start' state (the _print_start_wait execute fix) — LCD goes ORANGE→GREEN→DEFAULT.
3. Run SHAPER_CALIBRATE (damping now default 0.1) → save.
4. Finalize item #17: BED_MESH_CALIBRATE re-enable + probe path clearance (still commented in calibration.cfg START_PRINT).
5. First print validates z_offset 2.210.

## FINALIZE ITEM #1 — DONE 2026-12-02: probe heat-soak at 150°C
QUAD_GANTRY_LEVEL wrapper (calibration.cfg) now heats the hotend to 150°C before bed-wait when bed isn't already at target: M104 S150 + TEMPERATURE_WAIT MINIMUM=148 (extruder sensor), then the existing M190 bed wait. Rationale: probe sits near hotend; both structures soak together, matching the mesh-temp doctrine. Only wired in the QUAD_GANTRY_LEVEL wrapper (the main leveling entry; PROBE_CALIBRATE/BED_MESH_CALIBRATE wrappers left untouched for now — they run after QGL, probe is already soaked). Value Gad-set: 150.

## FINALIZE ITEM #1 — REVISED 2026-12-02 (Gad corrected the design): full parallel heat-soak ritual, ALWAYS
QUAD_GANTRY_LEVEL wrapper now does a combined bed+probe soak every run:
1. Start BOTH heaters in parallel: M104 S150 (hotend) + M140 (bed target, existing or 65).
2. Hotend reaches ~150°C fast and HOLDS (no target change) while the bed climbs — parallel soak during bed ramp.
3. TEMPERATURE_WAIT MINIMUM=148 extruder, then M190 bed wait as before.
4. Explicit 2-minute soak dwell (G4 P120000) with both at temperature, then G28/QGL proceed.
5. After QGL: bed turned off if it started idle (unchanged); hotend target RESTORED to its pre-leveling value (0 if idle → soak turned off).
Values Gad-set: hotend 150°C, soak 120s. Hotend temp captured BEFORE the soak so restore is honest. Always-on (not gated on bed-cold branch). PROBE_CALIBRATE/BED_MESH_CALIBRATE wrappers still untouched (run post-QGL, probe already soaked).

### CLEAN_NOZZLE thermal flow note (2026-12-02, review continuation)
Verified macro.cfg CLEAN_NOZZLE: G28-if-unhomed → heat to 200 (M109) → brush scrub → M109 S130 (cool-down wait) → re-home Z. Combined with the new soaked QUAD_GANTRY_LEVEL: probe + gantry fully soaked through QGL; CLEAN_NOZZLE re-heats nozzle to 200 for scrub then rests at 130; Z_OFFSET_CALIBRATION taps at nozzle 130/bed 65/soaked gantry = deterministic thermal state. Consistent chain, no change required.

## FINALIZE ITEM #3 — DONE 2026-12-02: retract before CLEAN_NOZZLE (5mm, Gad-set)
CLEAN_NOZZLE (macro.cfg) now after M109 S200 heat-up, before the brush scrub: sensor-guarded retract — only if filament detected AND extruder can_extrude (no dead-extruder pulls) — M220 S100, M83, G0 E-5 F1800. LCD shows "Retracting...". Prevents ooze onto brush, park position, and the Z-probe spot at bed center during the subsequent Z_OFFSET_CALIBRATION taps. Fixed 5mm per Gad (not pause_park.e 1mm). Closes finalize item #3.

## FINALIZE ITEM #2 — DONE 2026-12-02: QGL retries 5→2 (Gad chose 2, not 3)
[quad_gantry_level] in probe_homing_leveling.cfg: retries: 5 → 2. Rationale: with the new always-on heat-soak ritual the gantry is thermally settled before QGL, so 5 re-homing passes were insurance for drift that no longer exists; retry_tolerance 0.05 unchanged. If a level ever genuinely fails to converge in 2 passes, that's a signal to investigate (loose gantry corner, probe) — not to add retries back.

## FINALIZE ITEM #17 — DONE 2026-12-02: BED_MESH re-enabled in START_PRINT with sanity gate
Start_print.cfg (was parked, Gad's "iščupa glavu" comment): reinstated BED_MESH_CALIBRATE ADAPTIVE=1 inside the QGL-done branch, wrapped in a homing sanity check — mesh only runs if fully homed (axes==xyz), head lifted G0 Z10 F600 before the sweep so the probe path can't dip, G28 Z re-home after mesh, LCD "Bed Mesh"/"Mesh skipped!" feedback. Gad's original comment lines deleted. Mesh profile "default" saves on first machine run (BED_MESH_CALIBRATE→SAVE_CONFIG); bed_mesh_init's LOAD=default becomes valid from then on.
NOTE corrected same turn: no double ritual — START_PRINT calls the Klipper built-in Z_OFFSET_CALIBRATION, not the CALIBRATION_ZOFFSET macro. Print flow runs soak+QGL ONCE via the wrapper, then built-in z-offset, then mesh. No change needed.

## FINALIZE ITEM #4 — FULLY CLOSED 2026-12-02: color macros hidden from Mainsail/LCD macro lists
lcd_color.cfg: the 6 unused color macros (BLUE/PURPLE/CYAN/YELLOW/WHITE/BLACK) DELETED per Gad. The 4 active ones renamed with underscore prefix — _LCD_DEFAULT, _LCD_RED, _LCD_ORANGE, _LCD_GREEN — so they no longer appear as clickable macros in Mainsail or on the printer LCD macro browser (Klipper hides _-prefixed macros), while remaining fully callable. Call sites updated: start_print.cfg (ORANGE heating :28, RED failure :48, GREEN printing :113), end_and_cancel.cfg (DEFAULT idle :45, :90). Status color behavior unchanged. lcd-menu.cfg had no color entries (checked).

## FINALIZE LIST STATUS UPDATE 2026-12-02
Gad decided: no action on the stale get_ip include — printer.cfg stands as-is (get_ip stays commented/available). Do not re-raise.

## SESSION WRAP 2026-12-02 — CONFIG PORTION DONE (Gad confirmed)
Core finalize pass complete: #1 heat-soak ritual (parallel 150/bed + 2min dwell), #2 QGL retries→2, #3 5mm retract before clean, #4 status colors wired + hidden (_LCD_*), #16 gcode_arcs 0.1 (earlier), #17 adaptive mesh re-enabled with homing gate + Z10 lift + G28 Z. All finalized changes live in config/ (deploy to the printer still pending). Gad: everything left waits until he runs the printer; remaining items are "cosmetic" compared to this core. DEPLOY CHECKLIST in PRINTER.CFG FINAL SWEEP section is the entry point for the first klippy start.

## LIVE FIX 2026-12-02 20:17 — mainled macros: SET_PIN → SET_LED (both copies)
Error "value 'main_led' not valid for PIN, options: 'beeper'": printer.cfg's [led main_led] module doesn't take SET_PIN (that's for output_pins). Fixed mainled_on/mainled_off in macro.cfg to SET_LED LED=main_led WHITE=1/0. Applied to macro.cfg (config/) AND deployed to the running printer's `~/printer_data/config/macro.cfg` over SSH; FIRMWARE_RESTART done; macros executed OK (200) — mainled_on/off no longer error.

## LIVE FIX 2026-12-02 20:35 — BED_MESH_CALIBRATE wrapper: hotend soak added (Gad's field-test finding)
Standalone BED_MESH_CALIBRATE only heated the bed — hotend/probe cold during mesh (Gad noticed at first live run; mesh was done/saved OK). Fix: same pattern as QGL wrapper — capture hotend_target_before, M104 S150 if below 150 (parallel with bed climb), restore after bed wait (0 = idle → off). No 2-min dwell (probe body heats during bed's slow ramp; full dwell reserved for QGL path). Applied to BOTH copies (config/ + the deployed calibration.cfg on the printer). Needs FIRMWARE_RESTART on next convenient moment (not urgent — takes effect at next restart).

## OPEN ISSUE 2026-12-02 20:40 — CALIBRATION_ZOFFSET homing (Gad stopped the run; discuss/fix tomorrow before print)
Gad live-tested CALIBRATION_ZOFFSET: stopped it because it did NOT home before starting. Current code: conditional {% if homed_axes != xyz %} G28 {% endif %} inside the QUAD_GANTRY_LEVEL call. Suspected: stale/half homed state after SAVE_CONFIG restart, or the conditional trusted a wrongly-homed flag. Candidate fixes (Gad's pending decision): (a) unconditional G28 up front in CALIBRATION_ZOFFSET, (b) at least G28 Z, (c) keep conditional but verify homing state right before Z_OFFSET_CALIBRATION. DO NOT change anything until Gad decides tomorrow.

## LIVE ADDITION 2026-12-02 21:13 — CLEAN_TEST_* staged nozzle-clean diagnostics (installed)
Gad's hypothesis: CLEAN_NOZZLE brush may not be touching the nozzle (blob survives → poisoned z_offset taps → negative nonsense numbers). Added 4 staged macros to macro.cfg (draft CLEAN_NOZZLE_TEST macros kept locally, not in the repo): CLEAN_TEST_HEAT (park+heat 200, pause) → CLEAN_TEST_RETRACT (5mm, pause) → CLEAN_TEST_SCRUB (ONE slow F1500 pass, vs stock fast 20-pass; scrubs HOT at 200 unlike stock CLEAN_NOZZLE which cools to 130 first) → CLEAN_TEST_COOL (130, park). Manual advance between stages. Gad to run in front of printer after input shaper test tonight/tomorrow. Findings pending.

## LIVE FIX 2026-12-02 21:26 — SHAPER_CALIBRATE SAVE_CONFIG conflict (resolved by baking values into file)
Gad ran SHAPER_CALIBRATE live: results X mzv 54.8 Hz, Y mzv 37.8 Hz (damping 0.1). SAVE_CONFIG failed: "section 'input_shaper' option 'shaper_type_x' conflicts with included value" — Klipper can't write an #*# override for a section that lives in an included file. FIX: wrote the new values directly into resonance_and_input_shape.cfg (both copies): shaper_type_x=mzv freq_x=54.8; shaper_type_y=mzv freq_y=37.8 (was zv/60.6, ei/75.2). NOTE for future: SAVE_CONFIG-based saves never work for [input_shaper] here — always edit the file directly. No FIRMWARE_RESTART yet (Gad shut down after tests; values live at boot tomorrow).

## 2026-12-02 21:28 — SHAPER_CALIBRATE console log archived
Full console output of Gad's live SHAPER_CALIBRATE run (21:16-21:24) saved locally as calibration-logs/ (471 lines; not in the repo). Key results: X mzv 54.8 Hz, Y mzv 37.8 Hz, damping 0.1. CSV data at printer /tmp/calibration_data_{x,y}_20261202_211653.csv (volatile - /tmp, gone at reboot).

## LIVE FIX 2026-12-02 21:35 — beeper stops beeping constantly (display.cfg [output_pin beeper] value 1 -> 0)
The pin boots HIGH by default (value: 1) → beeper on constantly. Changed to 0 on deployed display.cfg + workspace copy. FIRMWARE_RESTART (or power cycle) makes it stick — note the running pin won't flip until restart; SET_PIN PIN=beeper VALUE=0 via console silences immediately if needed.

## 2026-12-02 22:07 — Gad's live findings: brush geometry + z_offset still wrong (TOMORROW)
- Z_OFFSET result tonight: -0.7 (still crazy despite 2.210 seed) — printer off, Gad will correct tomorrow. Something in the Z_OFFSET_CALIBRATION calc chain is still wrong (suspect probe_pressure sensor read or internalendstopoffset).
- CLEAN_NOZZLE scrub contact verified LIVE: at z_offset 2.210 nozzle DOES touch the rubber brush, buries ~0.5mm (eyeball) — contact exists but scrub starts rubbing BEFORE the brush (drop point X315 Y360 is ~4mm outside brush left edge) and doesn't use the whole brush.
- Brush measured by Gad: X 319-351, Y 357-361; center ≈ (335, 359). Probe approx center at (289, 362). Current scrub path X324-352 @ Y357-360 is offset ~5mm right of brush center and the initial G1 X315 Y360 drop is off-brush.
- PLAN tomorrow: (1) fix z_offset first (fresh CALIBRATION_ZOFFSET or debug probe_pressure), (2) re-center CLEAN_NOZZLE scrub to brush center (enter X~325-330, scrub X319-351, consider full-width pass), (3) CLEAN_TEST_* staged macros available for contact inspection.

## 2026-12-02 22:40 — PRESSURE PROBE INVESTIGATION (z_offset −0.7 closed as systematic)
- Gad hand-cleaned nozzle + re-ran CALIBRATION_ZOFFSET tonight → STILL negative. Blob theory dead; error is deterministic hardware math.
- Gad's disk observation: pressure probe at (289,362) is a ~10 mm SHINY (likely metal) disk; nozzle taps it twice slow-Z, then toolhead inductive probe triggers twice over the same point, then moves to center-bed probe.
- Sequence reading (z_offset_calibration.py verified): `diff = probe_pressure_z − probe_z` = nozzle-contact-vs-electrical-trigger at the disk; final `offset = (diff − internalendstopoffset[0.75]) + offsetadjust + pz`. **Healthy run should print Diff ≈ 0.75 and Total ≈ pz (2.210).** Gad got −0.7 → Diff ≈ −2.9 instead of +0.75.
- Gad's hypothesis: 0.75 = pin plunger depression before switch fires (constant cancels in formula) — consistent; alternative (disk-material trigger-height delta) also self-corrects at the corner. Either way the two readings correct each other; 0.75 is the only hand-baked constant.
- `QUERY_PROBE1` (registered by probe_pressure.py) polls pin state live: `probe: open / TRIGGERED`. Tomorrow's paper test: microstep Z, poll between steps → Z_contact vs Z_trigger gap = the real internalendstopoffset for this machine.
- Web search for the exact Sovol probe part/teardown: no identifies. Known from Rappetor/Sovol-SV08-Mainline: probe_pressure.py + z_offset_calibration.py are custom klippy extras; hardware = plain binary endstop input on ^!PE12 (pullup+inverted). Magnet + caliper test on the disk tomorrow gives material/height truth.

## 2026-12-03 — TOMORROW'S TEST PLAN (printer OFF, Gad sleeping)
1. Power on → SSH ok (sv08@192.168.7.121).
2. Grep deployed probe_homing_leveling.cfg for internalendstopoffset / [probe_pressure] z_offset (line 21 = 0).
3. QUERY_PROBE1 sanity: rest = open; finger-press disk = TRIGGERED.
4. Paper test at disk: microstep Z (0.025/0.005), QUERY_PROBE1 between steps → Z_contact vs Z_trigger gap = real plunger-travel constant vs factory 0.75.
5. CALIBRATION_ZOFFSET run → CAPTURE console lines probe_pressure_z / probe_z / Diff / Config Manual Adjust / Total. Healthy = Diff≈0.75, Total≈2.210. Tonight's back-solve: Diff≈−2.9 (something ~3.6mm off).
6. Fix per evidence: if pin-gap ≠0.75 → internalendstopoffset=<measured>; else if probe reading lies over disk → offsetadjust; never both, never double-compensate.
7. SAVE_CONFIG warning: check printer.cfg z_offset seed state after any save (Gad re-seeded 2.210 on 2026-12-02).
- Plan B reference cloned to `/mnt/Work/sovol_sv08_work_in progress/eddy-ng/` (vvuk/eddy-ng, shallow) — BTT/Sovol eddy probe + nozzle tap; replaces pressure-disk chain; needs sensor firmware flash. SV08 proven in Sovol Discord eddy-ng forum + Rappetor repo PRs #231/#267.

## 2026-12-03: Z-offset bug SOLVED — root cause + fix (closes #6)

**Root cause found (no hardware fault):** klippy.log from yesterday's auto-run showed the calibration math is CORRECT: Diff measured 0.789 (matches internalendstopoffset 0.75 within pin slop), Total 2.249. The poison was in the macro chain: `CALIBRATION_ZOFFSET` = Z_OFFSET_CALIBRATION → **Z_OFFSET_APPLY_PROBE** → **SAVE_CONFIG**. The module already applies its result as a live gcode offset; the chained APPLY_PROBE then did `new = config_z_offset − offset` = 2.210 − 2.249 = **−0.039** and SAVE_CONFIG wrote it → poisoned seed → every downstream manual calibration (−2.068) inherited the corrupt base. Classic double-application.

**Fixes applied (printer files only, Gad's OK, PC copies left untouched):**
- `calibration.cfg`: removed `Z_OFFSET_APPLY_PROBE` + `SAVE_CONFIG` from CALIBRATION_ZOFFSET. Macro now ends after Z_OFFSET_CALIBRATION, which applies live and prints the Total. Nothing rewrites the seed. (bak: calibration.cfg.bak20261203)
- `printer.cfg`: re-seeded `z_offset = 2.210` (line 41 active), deleted `#*# z_offset = 2.068` + empty `#*# [probe]` SAVE_CONFIG residue. (bak: printer.cfg.bak20261203)
- Klipper restarted, exit 0.

**Post-fix run:** Diff 0.826, Total 2.286, applied live, no save prompt (expected — SAVE_CONFIG is gone).

**Design decision (Gad approved):** leave seed 2.210; per-print self-heal. `start_print.cfg` line 88 already runs Z_OFFSET_CALIBRATION after QGL every print → live correction computed fresh each time. Config keeps nominal number, machine corrects live, no file churn. NB: SAVE_CONFIG would NOT persist a live gcode offset — only pending `#*#` updates — so manual saving after a calibration does nothing (verified reasoning, kept as lesson).

**Pin characteristics (observed):** [probe_pressure] samples: 3, samples_result: **median**, tolerance 0.016, retries 3. Diff run-to-run: 0.789 → 0.826 (±~0.02–0.03 systematic plunger/hysteresis slop, not random noise — more taps don't kill systematic error). Decision: keep 3 taps. If first layer ever suffers → eddy plan-B (real sensor, no pin).

**CLEAN_NOZZLE drop-in fixed (Gad's coords):** macro.cfg line 17 was `G1 X348 Y0 Z0.3` (old park corner, front-right). Now `G1 X325 Y359 Z1.0` — brush center (X319–351, Y357–361), 1mm clearance. (bak: macro.cfg.bak20261203)

**Backups on printer:** calibration.cfg.bak20261203, printer.cfg.bak20261203, macro.cfg.bak20261203.

## 2026-12-03 (afternoon) — SHOW_Z_OFFSET truth-fix, popup attempt, multi-sample experiment REVERTED

**DISPLAY FIX (important):** effective z-offset = `printer.gcode_move.homing_origin.z` ALONE. Z_OFFSET_CALIBRATION writes the Z gcode offset ABSOLUTELY via SET_GCODE_OFFSET (verified in gcode_move.py line 208: `Z=0` then `Z=<Total>` = replace, not add). Earlier SHOW_Z_OFFSET added the 2.210 seed on top → phantom "4.598". Macro fixed, verified live: reported 2.350 = logged Total 2.350. Do NOT add the seed to homing_origin.

**SHOW_Z_OFFSET popup:** KlipperScreen (this build, ks_includes/notification_handler.py:128) pops a notification only for gcode responses starting `echo: ` / `!! `/`// action:` — plain `// Z-offset: x` does NOT popup. Gad mainly uses Mainsail; popup left as-is (console line still full). To enable later: send `echo: Z-offset: <val>` instead of `// Z-offset: <val>`.

**Multi-sample experiment (CLOSED, REVERTED):** [probe_pressure] had NO samples block — the 3/median was only on [probe]. Calibration module calls run_probe() twice with probe_pressure defaults (samples=1) → Gad's "2 taps not 3". Experiment: samples 3/median/tolerance 0.016 → tolerance abort + retries ≈ 7 presses, errored; loosened to 0.05 → 10 taps, spread 0.1mm (0.025–0.107), still aborted. **Conclusion: PE12 pressure pin repeatability ≈ ±0.05mm re-rolled every press — no tolerance fixes that.** Original config's samples:1 never showed the noise (one roll, absorbed by internalendstopoffset 0.75). The Diff drift 0.789→0.928 across runs = this pin noise, NOT plunger-travel theory (that 2026-12-03 "pin characteristics" note above is superseded).
- **REVERTED byte-identical** to probe_homing_leveling.cfg.bak20261203 (samples line gone, section back to pin/offsets/speed). Gad confirmed working after revert (~13:52).
- Future options as before: live with it (status quo, works) or eddy plan-B (real sensor). No config micro-dosing on this pin.

**Backups added:** probe_homing_leveling.cfg.bak20261203, .bak20261203b (experiment state), show_z_offset.cfg.bak.

## 2026-12-07: Bed load cell identified — JXHSV05P-07701-f (Jie Xinhua)

Vendor datasheet found and archived: `hardware/sv08-load-cell.md` (+ original PDFs in chat history).
Half-bridge strain gauge, 10 kg, 1.2 mV/V, 1000 Ω, 4-wire (R/B power, G/W signal), JST 1.25-4P, 60 mm cable, analog mV out — amp lives on mainboard. Replacement must match range/mV/V/bridge, not just connector.
