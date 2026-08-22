## Project structure

```text
core/            observation store, solar/lunar/season math, Meeus &
                 SunCalc engines, Skyfield celestial engine, checksum,
                 canonical constants
traditions/      the seven calendar traditions
modules/         food, energy, ritual layers
data/            observations, traditions, star catalog, checksum log,
                 ephemeris, seasonal + phytochemical inventories
web/             the PWA: index, styles, app logic, KST renderer, help
                 layer, vendored SunCalc, Flask server, wearable watch face
hardware/        Pico (MicroPython) + ESP32 (Arduino) firmware
tests/           the pinned test suite
docs/            philosophy, calibration, API, hardware guide, Wikipedia draft
```
