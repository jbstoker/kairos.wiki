## Hardware

Kairos ships firmware for a physical clock: an SSD1306 OLED + a single
button on a microcontroller.

| Board | Firmware | Notes |
| --- | --- | --- |
| Raspberry Pi Pico / Pico W | `hardware/pico/main.py` (MicroPython) | I2C OLED on GP0/GP1, button on GP15 |
| ESP32 | `hardware/esp32/kairos.ino` (Arduino) | pins in `config.h` |

Press the button when the shadow is shortest — the display then counts
solar time from your noon. Full wiring and flashing instructions are in
`docs/hardware_guide.md`.

For a watch with a screen, the PWA's **wearable watch face**
(`web/watch.html`) is a ready-made reference implementation of the same
solar-time display — open it on any watch with a browser or mirror its
layout onto the SSD1306 canvas.

> Note: the stock SSD1306 font can't render emoji, so the moon glyphs are
> placeholders on the device itself.
