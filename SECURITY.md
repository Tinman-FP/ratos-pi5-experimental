# Safety And Security

This is an experimental embedded Linux image modification project.

Do not use a first-boot candidate on a production printer with heaters, motors, or toolboards connected unless you are prepared to supervise and recover it.

Recommended first test:

1. Use a spare SD card.
2. Boot the Raspberry Pi 5 on a bench.
3. Use HDMI and keyboard for first boot.
4. Confirm Linux, networking, and services before connecting printer hardware.
5. Confirm Klipper pin mappings, MCU paths, UART, SPI, I2C, CAN, and USB devices before enabling motion or heaters.

Do not commit printer passwords, Wi-Fi credentials, SSH keys, Moonraker secrets, or personal network details to this repository.

