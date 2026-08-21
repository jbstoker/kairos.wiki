## The web app

The PWA in `web/` is self-contained and installable (manifest + service
worker). Open it two ways:

- **Live demo** (GitHub Pages, no install): https://jbstoker.github.io/kairos/
  — the offline SunCalc engine runs entirely in your browser.
- **Locally**:
  ```bash
  python web/server.py               # http://127.0.0.1:8000 (+ /api/kst, /api/now, /api/checksum)
  # or just open web/index.html directly — the offline SunCalc engine takes over
  ```

- **Unified spatial panel** — one `#kstDisplay` dashboard: the primary
  Kairos line, the sky-dome observation matrix with the Gregorian clock in
  its centre, and the metric footer (solar longitude, lunar age, planets,
  celestial season). Gregorian is only the centre clock; the tradition is
  an optional layer set in Configure.
- **Sky-dome observation matrix** — the Sun and Moon are placed by their
  real **altitude + azimuth** (vendored SunCalc) on a circular **degree
  wheel** (0–360° every 30°, N/E/S/W cardinals — facing south, east is
  left), with subtle altitude rings and a light-grey orbital band.
- **Eclipse detection** — when the beads share azimuth, altitude and the
  Moon is near a lunar node, the beads glow and the `#eclipse-status` line
  lights up — tolerances cover partial eclipses (validated against the
  2026-08-12 Wergea 89% partial eclipse).
- **Solar-position display** — the primary line reads `HH:MM (DDD.D°)`:
  true solar time (12:00 = solar noon) with the Sun's real azimuth as the
  degree, so the number and the bead always agree.
- **Manual observer location** — ⚙️ Configure → 📍 Your location (lat/lon
  fields + "Use my GPS"). No GPS required.
- **Observation buttons** — calibrate solar noon two ways: 🌅 Sunrise + 🌇
  Sunset (noon is the midpoint) or, as a fallback, ⚖️ Equal Shadows (press
  when a stick's shadow equals the stick, morning and afternoon). Season
  buttons and moon emojis store observations in `localStorage` and
  re-calibrate the display instantly.
- **Help panel (?)** — explains every number, the planets' positions and
  traditional meanings, today's energy (archetype, moon mood, element,
  festival, seasonal food), and the five elements.
- **Offline mode** uses browser geolocation (else `kairos_location` in
  localStorage, else 52°N 5°E) to run the SunCalc engine locally.
- **Continuous self-check** — the footer line shows the precession checksum
  status with the live offset (e.g. `🔭 Precession offset: 90.5168° ·
  stable · updated 14:32`). With the Flask server running, each check is
  also recorded in `data/checksums.json`, so drift in the epoch or the math
  becomes a visible trend; offline, the identical arithmetic runs in the
  browser (`web/checksum_selfcheck.js`, pinned to the Python engine by a
  test).
- **Seasonal layer** — produce, herbs, mushrooms, meat, and festivals for the
  current Kairos season, filterable by region and tradition. Every item is
  clickable → a detail modal. "➕ Add Produce" / "➕ Add Festival" save family
  knowledge to `data/seasonal_data.json` when the server is running, else to
  this device (`web/seasonal_display.js` + `web/seasonal_defaults.js`,
  generated from the JSON by `tools/sync_seasonal.py`).
- **Offline planets** — the five naked-eye planets' tropical zodiac signs are
  computed in the browser (`web/planets.js`, compact orbital elements,
  verified against the Skyfield engine) when no backend is reachable.
- **Share this moment** — the current Kairos line as text, copy to clipboard,
  or a canvas-rendered image; **📸 Capture Moment** lets you take (or pick) a
  photo, stamps it with the Kairos line, and shares it via the native share
  sheet (or downloads it as a PNG).
