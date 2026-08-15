## Configuration

| Setting | How | Default |
| --- | --- | --- |
| Ephemeris file | env `KAIROS_EPHEMERIS` | `de421.bsp` (17 MB; `de440.bsp` for 100 MB) |
| Earth age (years) | `core/timekeeper.EARTH_AGE_YEARS`, `core/checksum.EARTH_AGE_DEFAULT` | `4_540_000_000` |
| Observations file | `core/anchor.OBS_FILE` | `data/observations.json` |
| Offline web location | geolocation → `localStorage['kairos_location']` | 52°N 5°E |

The Earth-age epoch is deliberately *configurable*: science evolves, and
Kairos follows — the checksum will show the new offset.
