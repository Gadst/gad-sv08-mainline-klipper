# Klipper extras (py/)

These are Klipper **klippy extra modules** — Python code that runs inside the Klipper host process and adds new printer features (new config sections / G-code commands).

## Install

Copy the files into your Klipper's `klippy/extras/` directory and restart Klipper:

```bash
cp py/klippy/extras/*.py ~/klipper/klippy/extras/
sudo systemctl restart klipper   # or restart via Mainsail/KlipperScreen
```

(With the image in this repo they are already installed in the right place — these files are here so you can see/modify the source.)

## Files

### `klippy/extras/probe_pressure.py`
GPL-3.0, from [Rappetor/Sovol-SV08-Mainline](https://github.com/Rappetor/Sovol-SV08-Mainline) project (upstream of Kevin O'Connor's probe code).
Adds a `probe_pressure` method to the `[probe]`/`[ PrinterProbePressure ]` module: performs a Z-probe and reports/uses the **pressure advance–style contact pressure** rather than just a hit/no-hit trigger. Used by Rappetor's SV08 probing workflow to get repeatable bed contact without relying on Klicky-style probes alone.
Config section: `[PrinterProbePressure]` (see `config/` in this repo for how it's wired on the SV08).

### `klippy/extras/z_offset_calibration.py`
GPL-3.0, from [Rappetor/Sovol-SV08-Mainline](https://github.com/Rappetor/Sovol-SV08-Mainline) project.
Adds a `[ZoffsetCalibration]` module + `ZOFFSET_CALIBRATION` G-code command: an automated Z-offset routine that probes at a configurable `center_xy_position`, compares against `endstop_xy_position` with an `internalendstopoffset`, then applies the result with standard z_hop behaviour — replaces the fiddly manual `Z_OFFSET_APPLY_PROBE` dance with one command.

## License
Both files keep their original GPL-3.0 license (distributed as part of [Rappetor's Sovol-SV08-Mainline](https://github.com/Rappetor/Sovol-SV08-Mainline), which itself builds on Klipper's GPL-3.0 code by Kevin O'Connor and contributors).
