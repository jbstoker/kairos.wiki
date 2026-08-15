## The celestial engine (KST)

Kairos Time is *computed, not looked up*. The celestial engine
(`core/celestial.py`) gives you, for any moment and location:

- **Solar longitude** — the Sun's position along its yearly path,
  equinox-of-date (cross-checked against the Meeus engine to ~0.005°).
- **Lunar phase & age** — the Moon's lit fraction and days since new.
- **Sidereal time** — the sky's own clock (which stars are on your
  meridian).
- **Dawn stars** — which key stars are above the horizon at sunrise
  (most prominent first), and which star is *next* to appear.
- **Planet positions** — the five naked-eye planets, with the zodiac sign
  their ecliptic longitude falls in.
- **Season** — from solar longitude, in both tropical and Kairos names.

### How it runs

- **Backend**: Skyfield + a JPL ephemeris (first call downloads ~17 MB,
  then fully offline). `pip install skyfield` to enable.
- **Offline web**: the PWA computes solar longitude, lunar age, sidereal
  time, season, and the dawn-star check itself with the vendored SunCalc
  library — no server, no internet, no GPS.

Your observations always override the calculations: record the moon's
shape or a season event and the display shows what you saw.

> **Honesty notes:** the planet "sign" is the *tropical* zodiac sign, not
> the IAU constellation (precession has shifted the star field by roughly
> a sign). And the KST layer's ephemeris file is technically a precomputed
> table — a local one, downloaded once, never queried online.
