## API reference

### Python

```python
from core.timekeeper import Kairos

kairos = Kairos("rhythm")                    # or any tradition
kairos.observe_solar_noon()                  # record your noon
kairos.observe_moon_phase("🌕")
kairos.now()                                 # structured snapshot
kairos.display()                             # human-readable
kairos.kst_now(51.5, -0.1)                   # celestial snapshot (needs skyfield)
kairos.kst_display_line(51.5, -0.1)          # the primary one-line display
kairos.calendar_date()                       # the tradition date
kairos.archetype()                           # today's archetype
```

Also: `core.solar`, `core.lunar`, `core.season`, `core.meeus_algorithms`,
`core.suncalc_bridge`, `core.celestial`, `core.cross_reference`,
`core.checksum`, `core.constants`. Full details in `docs/api.md`.

### HTTP (web server)

| Endpoint | Returns |
| --- | --- |
| `GET /` | the PWA |
| `GET /api/kst?lat=&lon=` | the celestial snapshot |
| `GET /api/now` | the tradition snapshot |
| `GET /api/checksum` | the precession checksum + tracked trend |
