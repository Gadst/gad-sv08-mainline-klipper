# Sovol SV08 — Mainline Sovol image, Klipper (Debian 13, kernel 6.18)

## ⚠️ Personal build — use at your own risk
This is **my private build** for my Sovol SV08, shared as-is. **No warranty of any kind.** Flash it, modify it, share it — do whatever you want with it, but whatever breaks is on you. If you brick your printer, that's a you-and-your-eMMC problem. 🙂

- **Image base:** Sovol's own mainline SV08 image — stock `sun50i-h616-sovol-sv08.dtb` (fdtfile in armbianEnv.txt), Debian 13 (Trixie), kernel 6.18.65-current-sunxi64.
- **Why this image works on the SV08's 8 GB eMMC as-is:** the Sovol DTB already ships the eMMC controller (mmc@4022000) at **45 MHz — Sovol's factory value** (`0x02AEA540`, verified in the DTB at file offset 0x31d8). SD runs 50 MHz. **No patching is needed.** BTT CB1 images ship 150 MHz on the eMMC and corrupt data on the SV08 mainboard; this Sovol DTB does not have that problem — that's the entire reason this image is stable on stock SV08 8 GB eMMC.

## What I changed vs. the stock Sovol image

1. **Nothing hardware-related needs patching** — the Sovol DTB already runs the eMMC at the correct factory 45 MHz (see above). If you ever build from a BTT CB1 image instead, you'd need the 45 MHz eMMC patch (BTT ships 150 MHz in `sun50i-h616-bigtreetech-cb1-emmc.dtb`, offset `0x38f0`: `0x08F0D180 → 0x02AEA540`) — details in `notes/build-notes.md`.
2. **eMMC partition resized** boot 1 GiB → 256 MiB, root enlarged to ~7 GiB (procedure + pitfalls in `notes/`).
3. **Only content change:** `sv08` user's `.bash_history` zeroed (my install commands — nothing else in the image is modified; it is otherwise a fresh-install Sovol mainline image with the full KIAUH stack: Klipper, Moonraker, Mainsail, KlipperScreen, crowsnest, katapult).
4. **Full Klipper config** in `config/` — reviewed, finalized, documented (see `README-config.md` for the why behind every file).
5. Klipper & stack install via [KIAUH](https://github.com/dw-0/kiauh) is preinstalled from the stock image.

## Repository layout

```
config/          Klipper config (printer.cfg + all includes, as running on my SV08)
py/              Klipper extra modules (probe_pressure, z_offset_calibration — GPL-3.0, from [Rappetor/Sovol-SV08-Mainline](https://github.com/Rappetor/Sovol-SV08-Mainline))
notes/           checksums and build notes
README-config.md full walkthrough of every config file — what it does, what I changed, why
```

## Flashing

**Two routes:**

- **USB eMMC adapter** (pull the chip): decompress the release asset (`zstd -d --long=31 file.img.zst` — ALWAYS use `--long=31`), flash to eMMC/SD with Raspberry Pi Imager / balenaEtcher / `dd`, verify sha256 before flashing (see `notes/`).
- **No adapter? Boot-from-SD route:** read & rewrite the eMMC from the running printer over SSH — full walkthrough in [`notes/flash-without-adapter.md`](notes/flash-without-adapter.md), my own method, first posted in [Rappetor's issue #93](https://github.com/Rappetor/Sovol-SV08-Mainline/issues/93) back in 2024.

4. Stock accounts: `root` has a default password from the Sovol image; create your own user and change/disable root before anything else.

## Credits

- [Sovol](https://github.com/Sovol3d/SV08) (SV08 hardware, mainline image & DTB, stock config & macros lineage)
- [Rappetor](https://github.com/Rappetor/Sovol-SV08-Mainline) & the SV08 mainline community (Klipper-on-SV08 groundwork; `py/` modules — probe_pressure, z_offset_calibration)
- [Armbian](https://github.com/armbian/build) + Allwinner/sunxi community (downstream build/framework work this image lineage descends from)
- Alex Zellner ([mainsail macro pack](https://github.com/mainsail-crew/mainsail), vendored untouched)

All GPL-licensed components remain under their respective licenses — share and modify freely under the same terms.

## License

This repository mixes components under different licenses:

- **py/klippy/extras/** (probe_pressure.py, z_offset_calibration.py) — **GPL-3.0**, from [Rappetor/Sovol-SV08-Mainline](https://github.com/Rappetor/Sovol-SV08-Mainline) (which builds on Klipper's GPL-3.0 code). Upstream license applies unchanged: [GNU GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.html)
- **config/** (printer.cfg + all cfg files) — the SV08 Klipper config is shared freely; remix at will. Portions derive from stock Sovol macros (GPL-3.0, via [Rappetor's mainline](https://github.com/Rappetor/Sovol-SV08-Mainline)) and Alex Zellner's [mainsail macro pack](https://github.com/mainsail-crew/mainsail) (GPL-3.0, vendored unmodified).
- **Image** — built from Sovol's mainline SV08 image, which is [Armbian](https://github.com/armbian/build)-derived: kernel & build framework **GPL-2.0** ([full text](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html)), userland packages per their own licenses. No Sovol/Armbian branding is re-distributed beyond what the image itself already carries.

GPL components: copy, modify, redistribute — under the same license, with credit. See LICENSE-SOURCES below.
