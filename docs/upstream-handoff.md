# Upstream Handoff Notes

This repository is intended to make the Raspberry Pi 5 compatibility experiment easy to review by RatOS maintainers.

## Intent

The goal is not to fork RatOS permanently. The goal is to test whether RatOS 2.1.0 Bullseye armhf can be made to boot on Raspberry Pi 5 with a Pi 5 `2712` kernel and matching boot assets.

## What Would Be Helpful From Upstream

Questions for RatOS maintainers:

- Is a 64-bit Pi 5 kernel with the existing 32-bit RatOS Bullseye userland worth pursuing?
- Are there RatOS services that are known to require a Bookworm userspace for Pi 5?
- Are there RatOS-specific first-boot assumptions that will break on a Pi 5 graft?
- Should the proper solution be a Bookworm-native RatOS Pi 5 image instead?
- Which Pi 5 peripherals matter most for RatOS validation: UART, SPI, I2C, CAN, USB, camera, display, or host MCU?

## Evidence To Provide After Hardware Test

- Pi 5 RAM size
- SD card details
- power supply details
- first boot result
- `uname -a`
- `/etc/ratos-release`
- failed systemd services
- Moonraker/Klipper status
- relevant `dmesg` output
- HDMI photos or logs if boot fails

## Boundary

This repo is unofficial. It should not be presented as RatOS Pi 5 support unless the RatOS maintainers review, accept, or supersede the approach.

