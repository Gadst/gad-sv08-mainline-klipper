# SV08 image build notes — Gad's personal build (2026-11/12)

## Base
- Base image: BTT CB1 V3.1.0 release (2026-04-30), `CB1_Debian13_minimal_kernel7.0_20260430.img.xz`
- sha256 of downloaded .img: see `btt-sv08-image-checksum.txt`

## 45 MHz eMMC patch (SV08-specific, REQUIRED)
- Sovol SV08 mainboard is Sovol's own CB1-based design; its eMMC is stable only at 45 MHz (Sovol factory value). BTT image ships 150 MHz (mmc0+mmc2) → data corruption on SV08 board.
- Patch `sun50i-h616-bigtreetech-cb1-emmc.dtb` (the FILE inside boot partition p1, mounted — never pattern-patch the raw image):
  - find bytes `08 F0 D1 80` (150 MHz max-speed prop, big-endian) at offset 0x38f0
  - replace with `02 AE A5 40` (= 45,000,000, big-endian)
- mmc0 (SD) left at BTT's value — SD behaves, eMMC was the corrupt one.

## eMMC resize procedure (1 GiB boot → 256 MiB)
Why: stock layout wastes 1 GiB on boot partition; root cramped.
- ext4 root is start-anchored (resize2fs never moves fs start) → gap-free reclaim requires mkfs at new start sector + full `rsync -aAXH` from a dd backup. Same UUID kept → no fstab/armbianEnv edits.
- FAT32 boot: NEVER just shrink the partition without shrinking the fs — uInitrd clusters beyond the cut = black screen, no boot. Fresh `mkfs.vfat -F 32 -n BOOT` + full file copy is the clean fix.
- Fresh FAT32 = new UUID → update `/etc/fstab` /boot line immediately (symptom if forgotten: ~90 s dev-by-uuid hang after NetworkManager, then emergency mode).
- Final layout: p1 8192–532479 (256 MiB), p2 534528–15269887 (~7.06 GiB). Verify with e2fsck + zstd compression test of result.

## Lessons
- zstd archives of these images need `--long=31` to decompress (window > 2 GiB default? actually -19 --long=31 encode; decode also needs the flag).
- Always keep a pre-resize dd backup; verify with sha256 before deleting anything.
- LCD 180° fix is printer-side only: `/etc/X11/xorg.conf.d/10-rotate-ud.conf` (fbdev Rotate UD + touch TransformationMatrix) — not part of the image build.

## Sovol mainline image (Debian 13, kernel 6.18.65) — 45 MHz verified IN DTB (2026-12-10)
- `dtb/allwinner/sun50i-h616-sovol-sv08.dtb` parses correctly (fdt prop walk):
  - mmc@4020000 (SD) = 50 MHz, mmc@4021000 = 25 MHz, **mmc@4022000 (eMMC) = 45 MHz already = Sovol factory value**
  - confirmed in FILE bytes: offset 0x31d8 = `02 AE A5 40` (45,000,000 BE)
- The 150→45 MHz hex patch above applies ONLY to the BTT image (bigtreetech-cb1-emmc.dtb, 150 MHz at 0x38f0).
- No patch needed on Sovol mainline image — that's why eMMC has been stable on it.
