# Flash the SV08 eMMC without a USB adapter (SD-card route)

> Canonical standalone guide: [Gadst/sv08-flash-emmc-without-adapter](https://github.com/Gadst/sv08-flash-emmc-without-adapter) — this copy is a mirror for image-repo readers.

> I (Gad) wrote this method in 2024 — originally posted in
> [Rappetor/Sovol-SV08-Mainline issue #93](https://github.com/Rappetor/Sovol-SV08-Mainline/issues/93).
> No Makerbase MKS EMMC-ADAPTER or eMMC-to-microSD adapter needed: what you need is
> **one SD card ≥ 16 GB + a card reader + SSH access**.

## Why
The SV08's 8 GB eMMC sits in a socketed connector on the mainboard — pop it out and it
goes straight into an eMMC-USB reader (Gad's original flash route; see `notes/checksums.md`
workflow). **But you don't even need that:** the board can boot from SD, which means the
running Linux can read and rewrite the eMMC in place. Two valid routes — pick whichever
hardware you have.

## The plan
1. Prove the image works from SD first (printer fully operational from SD).
2. Back up the stock eMMC (so you can always go home again).
3. Wipe the eMMC and write the new image — from the printer itself.
4. Reboot from eMMC. Remove the SD card.

## Step 1 — Run from SD first
- Download the release image, verify sha256, decompress:
  `zstd -d --long=31 sovol-sv08-mainline-klipper-debian13-kernel6.18.img.zst`
- Flash to the SD card (Etcher / balenaEtcher / `dd`).
- Boot the printer from SD (eMMC still in place — SD wins at boot). Verify Klipper
  comes up, motors respond. Do not skip this: this is your rescue environment later.

## Step 2 — Back up the stock eMMC
SSH into the printer (running from SD):

```sh
fdisk -l                # identify: SD = 32GB device, eMMC = 8GB device (mmcblk…)
dd if=/dev/mmcblkX conv=sync,noerror bs=128M status=progress | gzip -c > /tmp/sovol_emmc.gz
```

Copy `sovol_emmc.gz` off the printer (WinSCP / `scp`). Keep it — that file **is** the
undo button. Restore if ever needed:

```sh
gunzip -c sovol_emmc.gz | dd of=/dev/mmcblkX status=progress
```

## Step 3 — Wipe the eMMC and write the new image
Transfer the decompressed `.img` to the SD card's data space won't work directly
(SD is fully used by the OS) — so do it over the network instead:

```bash
# from your PC, push the image to the printer
scp sovol-sv08-mainline-klipper-debian13-kernel6.18.img sovol@<printer-ip>:/tmp/
```

On the printer:

```sh
sfdisk --delete /dev/mmcblkX          # destroy the old eMMC content
dd if=/tmp/sovol-sv08-mainline-klipper-debian13-kernel6.18.img of=/dev/mmcblkX bs=4M conv=fsync status=progress
sync
```

(`dd` straight from the image file is simpler and more robust than partition-copying;
the image already contains both partitions with correct offsets.)

## Step 4 — Boot from eMMC
```sh
poweroff
```
Remove the SD card. Power on. The eMMC boots with the full KIAUH stack — done.

Verify: `lsblk` should show the eMMC root (~7 GiB root per this image's layout),
Moonraker/Mainsail up on `http://<printer-ip>/`.

## Gotchas
- **Check twice which device is the eMMC** before `sfdisk`/`dd`. Wrong device = your SD
  OS dies (recoverable) or worse. `fdisk -l` size is the giveaway: eMMC is the 8 GB one.
- SD card must have enough free space for nothing — the image travels PC→printer over
  the network, never onto the SD.
- Wi-Fi: if `nmcli` is missing, `apt-get install network-manager`, then `nmtui` for a
  "graphical" setup.
- Keep the gz backup until you're happy. It compresses ~8 GB → ~1.7 GB.

## Credits
Original method written by me (Gad), 2024, in
[issue #93](https://github.com/Rappetor/Sovol-SV08-Mainline/issues/93).
Adapted here with image-specific details (partition layout, image name,
`--long=31` decompress flag).
