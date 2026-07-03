# RatOS Raspberry Pi 5 Experimental Boot Graft

This repository contains an unofficial, experimental builder for creating a Raspberry Pi 5 boot-grafted candidate from the RatOS 2.1.0 32-bit Raspberry Pi image.

It exists so the work can be reviewed, reproduced, and shared with the RatOS author and community.

## Status

Experimental. Not an official RatOS release. Not boot-verified yet.

The current approach keeps the RatOS Bullseye `armhf` userland intact and grafts in a Raspberry Pi 5-capable `rpi-2712` boot chain:

- Raspberry Pi 5 firmware
- `kernel_2712.img`
- `bcm2712-rpi-5-b.dtb`
- Pi 5 overlays
- matching `/lib/modules/6.12.93+rpt-rpi-2712`

This is technically plausible because the `2712` kernel has `CONFIG_COMPAT=y`, which can run a 32-bit armhf userland. It still needs real Raspberry Pi 5 boot testing.

## What This Repo Does Not Include

This repo does not include:

- RatOS image binaries
- Raspberry Pi firmware binaries
- Debian package binaries
- flashed SD card images

The builder downloads the needed free upstream packages and patches a local copy of the official RatOS image. That keeps the repo small, reviewable, and respectful of upstream licensing.

## Credits

RatOS is developed and maintained by Mikkel Schmidt and the RatOS community. This repository is an unofficial compatibility experiment by William Tinney / Tinman-FP, prepared with Codex assistance, and is intended to give proper credit and provide useful review material for the original author.

See [ATTRIBUTION.md](ATTRIBUTION.md) for full credit and source links.

## Requirements

- macOS or Linux
- Docker with privileged container support
- `xz`
- `shasum` or `sha256sum`
- at least 25 GB free disk space
- official RatOS 2.1.0 Raspberry Pi 32-bit image, compressed or expanded
- a spare SD card for boot testing

On macOS with Colima or Docker Desktop, the script uses a privileged Linux container to mount and modify the image partitions.

## Build

Download the official RatOS image first, then run:

```bash
./scripts/build-ratos-pi5-candidate.sh \
  --source /path/to/2026-03-04-RatOS-2.1.0-raspberry-rpi32.img.xz \
  --out ./work
```

Outputs:

- `work/source.img`
- `work/ratos-pi5-candidate.img`
- `work/pi5-graft-verification.txt`
- `work/debs/`

The original downloaded image is not modified.

## Boot Test

Flash `work/ratos-pi5-candidate.img` to a spare SD card and boot a Raspberry Pi 5 with HDMI/keyboard attached for the first attempt.

If it reaches Linux, collect:

```bash
uname -a
cat /etc/ratos-release
systemctl --failed
systemctl status klipper moonraker ratos-configurator
dmesg | grep -Ei 'error|fail|firmware|brcm|rp1|mmc|usb|uart|spi|i2c'
```

See [docs/boot-test-checklist.md](docs/boot-test-checklist.md).

## Recommended Upstream Path

If this graft boots, the next step is to turn it into a clean, repeatable RatOS Pi 5 build path.

If it does not boot, the better long-term route is probably a Bookworm/Pi 5 base image with RatOS services migrated onto it, rather than stacking more compatibility patches onto the older Bullseye image.

See [docs/upstream-handoff.md](docs/upstream-handoff.md).

## License

Repository scripts and documentation are released under GPL-3.0 to keep the compatibility work aligned with open-source sharing expectations. Upstream projects and firmware remain under their own licenses.

