# Raspberry Pi 5 Boot Test Checklist

Use a spare SD card and a bench setup for the first test.

## Before Flashing

- Confirm the source image is the official RatOS 2.1.0 Raspberry Pi 32-bit image.
- Confirm `ratos-pi5-candidate.img` exists.
- Review `pi5-graft-verification.txt`.
- Use a spare SD card.

## First Power-On

Watch for:

- Raspberry Pi boot screen
- Linux kernel start
- console output
- filesystem resize or first-boot scripts
- login prompt
- network link

Record any HDMI output, LED blink patterns, or bootloader messages.

## If Linux Boots

Run:

```bash
uname -a
cat /etc/ratos-release
cat /etc/os-release
systemctl --failed
systemctl status klipper moonraker ratos-configurator
dmesg | grep -Ei 'error|fail|firmware|brcm|rp1|mmc|usb|uart|spi|i2c'
```

## Hardware Checks Before Connecting A Printer

Check:

- Ethernet
- Wi-Fi, if used
- USB
- UART
- SPI
- I2C
- CAN adapter, if used
- `/dev/serial/by-id`
- `/dev/serial/by-path`

## Printer Connection Checks

Before enabling heaters or motion:

- Verify MCU paths.
- Verify pin mappings.
- Verify emergency stop behavior.
- Verify Moonraker can talk to Klipper.
- Verify no heaters are enabled unexpectedly.
- Verify motors do not energize unexpectedly.

## Report Back

Useful upstream feedback:

- Pi model and RAM size
- SD card size and brand
- power supply used
- exact boot result
- `uname -a`
- failed services
- relevant `dmesg` lines
- photos or logs from HDMI if boot fails

