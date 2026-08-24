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
  celestial season). Gregorian is only the centre clock; the calendar and
  energy lenses are optional layers set in Configure.
- **Sky-dome observation matrix** — the Sun and Moon are placed by their
  real **altitude + azimuth** (vendored SunCalc, `web/static/js/
  astronomy_engine.js`) on a circular **degree wheel** (0–360° every 30°,
  on the corrected axis — facing south, east is left).
  Altitude rings (20/40/60/80°) mark the bead scale (0° = the wheel edge,
  zenith at the centre). A decorative **13-point natural ring**
  (`web/static/js/degree_wheel.js`, 360/13 = 27.692307°) is drawn as a
  separate inner ring — it never replaces the azimuth readout, so the header
  number and the beads keep agreeing. An optional **virtual Earth**
  (`#virtual-earth`, off by default) adds a central globe lit by a seasonal
  beam: `web/static/js/solar_geometry.js` computes the solar declination
  (Meeus ch. 25, matching `core.meeus_algorithms.apparent_declination`), and
  `canvas_renderer.js` draws the **Sun as a lightbulb (flood light)**: a soft
  glow disc around the Sun bead (`#sun-glow`), a soft gradient wedge flooding
  from the Sun to the Earth (`#light-flood`, gradient follows the Sun→Earth
  line) and the Earth's lit half (`#earth-lit`, a half-disc clip rotated
  toward the Sun). Opacity maps day / civil / nautical / night (×0.5 glow,
  ×0.2 flood, ×1 lit half) and during an eclipse the light turns red (the
  existing detection — azimuth + altitude aligned + node). Toggle: ⚙️
  Configure → 🌍 Show Sun Light (`kairos_light_beam`). The Gregorian clock
  lives inside the globe.
  90° = the zenith at the centre); bodies below the horizon clamp to the
  wheel edge as dimmed ghost beads. A **twilight glow** (`#twilight-glow`)
  fades around the horizon while the sun is between −12° and 0° altitude —
  civil (−6…0°) up to 0.25 alpha, nautical (−12…−6°) up to 0.15 alpha,
  both linear in altitude — and a **sunrise countdown**
  (`#sunrise-countdown`) shows the real minutes until the next sunrise
  (SunCalc `getTimes` at the observer's location, with a ~0.25°/min
  vertical-rate fallback — that rate is exact only at the equator, so the
  fallback undercounts minutes at higher latitudes).
- **Eclipse detection** — when the beads share azimuth (≤ ~1.7°), altitude
  (≤ 5°) and the Moon is near a lunar node (≤ ~19°), the beads glow and the
  `#eclipse-status` line lights up — tolerances cover partial eclipses
  (validated against the 2026-08-12 Wergea 89% partial eclipse).
- **Solar-position display** — the primary line reads `HH:MM (DDD.D°)`
  (`web/static/js/solar_time.js`): **true solar time** — 12:00 = solar
  noon, via SunCalc — with the Sun's real azimuth as the degree, so the
  number and the bead always agree.
- **Lens selectors (calendar + energy)** — the old single tradition dropdown
  is replaced by two lenses (`web/static/js/lens_manager.js` +
  `energy_data.js`): a **📅 Calendar Lens** (`#calendar-lens`, persisted as
  `kairos_calendar_lens`) rebuilds the primary line's date
  (`web/static/js/unified_display.js`) for Kairos, Tartarian, Celtic,
  Chinese, Vedic or Mystical, and a **🌿 Energy Lens** (`#energy-lens`,
  persisted as `kairos_energy_lens`) reinterprets the energy card (archetype,
  moon mood, element, festival, in-season food) through one of seven
  traditions — Curanderismo, Taoist, Vedic, Pagan/Wiccan, Mesopotamian,
  Egyptian, Mayan — or **None** for pure Kairos. All labels are i18n keys in
  the 7-language catalog.
- **Month-name style + Earth Era year** — ⚙️ Configure → 📅 Month Names
  (`#month-style`, persisted as `kairos_month_style`, driven by
  `web/static/js/calendar_style.js`): the same 13 Kairos months read as the
  canonical Root Moon…Star Moon names or as the 13 true zodiac constellations
  (Capricornus…Sagittarius, incl. Ophiuchus). While the zodiac style is
  active the header (`web/kst_display.js`) replaces the `4.54B / 2026.624`
  year slot with the **Earth Era year** (`EE 4.540.002.026`) and shows a
  short civil-year badge (`EE 26`). The style applies to the Kairos/Rhythm
  lens; other calendar lenses keep their own month names.
- **Manual observer location** — ⚙️ Configure → 📍 Your location: lat/lon
  fields + "Use my GPS". Saved to `kairos_location`; the dial reads it
  live (no GPS required).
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
- **Honest phytochemical inventory** — produce detail modals also carry a
  compound list (approximate values from the USDA FoodData Central database
  and other public references), a clickable source link, per-item user notes,
  and a **data disclaimer** at the bottom (ℹ️, small and low-contrast): the
  values are approximations, not lab-verified measurements for your specific
  plant. Everything lives in `data/phytochemical_data.json`, bundled by
  `tools/sync_phytochemical.py` and rendered by `web/phytochemical_display.js`.
- **Offline planets** — the five naked-eye planets' tropical zodiac signs are
  computed in the browser (`web/planets.js`, compact orbital elements,
  verified against the Skyfield engine) when no backend is reachable.
- **Share this moment** — the current Kairos line as text, copy to clipboard,
  or a canvas-rendered image; **📸 Capture Moment** lets you take (or pick) a
  photo, stamps it with the Kairos line, and shares it via the native share
  sheet (or downloads it as a PNG).
- **Tidy, mobile-first layout** — the energy and In-season cards collapse
  (tap their headers), the **🌅 Now / ⚙️ Configure** tab bar sits right
  below the seasonal card on Now (and below the config content on
  Configure) with only the inactive tab's button visible, the precession
  self-check line sits below the community footer, the observation matrix
  scales to 90% width, and the shared
  action buttons (Capture · Share) form one segmented toolbar.
- **Wearable watch face** — a fully isolated sibling page
  (`web/watch.html`, linked as *⌚ Wearable watch face* in the footer).
  It loads ONLY the shared engine (`lib/suncalc.js` +
  `static/js/solar_time.js` + `static/js/kairos_calendar.js`) — never the
  main app scripts — so it can't break the app. It renders only the clock:
  true solar time large, a tiny ☀ azimuth + 🌙 phase caption, and the
  compact Kairos date line (`web/static/js/watch.js`, `static/css/watch.css`).
  `?min=1` hides the captions for a pure clock; `?lat=&lon=` fixes a
  location (persisted to the shared `kairos_location`). Installs as a
  fullscreen PWA (`watch.webmanifest`) and is cached by the service worker
  for offline use.
- **Natural Time layers** — optional reading modes over the same true-solar
  day: the 13h / 28m / 13s dial (`web/static/js/natural_time.js`, 13 × 28 ×
  13 = 4732 natural seconds, so the day's fraction maps 1:1 onto the sun's
  position — natural 06:14 is solar noon) and its 26-hour sibling
  (`web/static/js/kairos_natural_time.js`, 26h / 28m / 7s = 5,096 s/day: 13
  light + 13 dark hours, natural 13:00 is solar noon). The header's ☀️ / 🌙
  icon and `isLight` follow the real sun altitude. Selected in ⚙️ Configure →
  ⏱️ Time System (`kairos_time_system`); `primaryTime()` in `kst_display.js`
  uses `getNaturalTimeDisplay()` / `getKairosNaturalTimeDisplay()` while
  active, so the header keeps the Sun's azimuth — the number and the bead
  still agree. The equation-of-time sibling (`web/static/js/kairos_time.js`)
  reads the same day as **26 strides / 28 beats / 7 pulses** with a **variable
  pulse length** (`getPulseLength()` = apparent solar day ÷ 5,096, ≈ 16.955 s)
  derived from Meeus ch. 28 — ported 1:1 from `core/meeus_algorithms.py` so
  the browser and the CLI agree — and anchored at apparent solar midnight
  (01:01:01). While it is active, `kst_display.js` renders the compact
  `SS:BB:PP · Month Day · shortYear (azimuth°)` header (via
  `web/static/js/kairos_kepler_display.js`, which reuses the calendar-style
  month names / Earth Era year) and an info panel with the full Earth Era
  date, the short civil date, the pulse length and the **VISUAL dial
  position** (`Dial: SS:BB:PP`). The **Dual-Time logic**
  (`web/static/js/kairos_dual_time.js`) formalises the separation: the text
  is the global ORBITAL time (a pure pulse count via `getOrbitalTimestamp`),
  while the dial/Sun hand always points to the real Sun azimuth for the
  observer (`getPhysicalSunAzimuth` / live `getSolarAzimuth`); the azimuth is
  mapped back onto the 26 × 28 × 7 grid with `getVisualDialTime`. All three
  layers fall back to the wall clock only without the solar engine; the watch
  face stays a pure solar clock.
