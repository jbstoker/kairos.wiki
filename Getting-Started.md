## Installation

Requirements: **Python 3.11+**. The core runs on the standard library
alone; Skyfield (for the celestial KST engine) is optional.

```bash
# 1. clone the repository
git clone git@github.com:jbstoker/kairos.git
cd kairos

# 2. (recommended) create a virtual environment
python -m venv .venv
.venv\Scripts\activate            # Windows
source .venv/bin/activate         # macOS / Linux

# 3. install the base requirements
pip install -r requirements.txt

# 4. optional — power the celestial KST engine
pip install skyfield              # first KST call downloads a ~17 MB ephemeris
```

What you get and what needs it:

| Dependency | Needed for |
| --- | --- |
| standard library | everything except the celestial engine |
| `pytest` | the test suite |
| `flask` | the optional web server |
| `skyfield` (+ `numpy`, `jplephem`) | the KST celestial engine, planet positions |

> **Honesty note:** the pure-math engines (Meeus, SunCalc) need nothing
> and fully satisfy the constitution's "no tables" rule. The KST layer
> downloads a JPL ephemeris file *once* (a local table), then works fully
> offline. Kairos never phones home.

## Quickstart
1. Install Python 3.11+
2. `pip install -r requirements.txt`
3. Run `python core/timekeeper.py`
4. Open `web/index.html` in your browser (or serve it)

## In the web app
- The **sky-dome** shows the Sun and Moon by their real altitude/azimuth on
  a circular degree wheel (0–360°, N/E/S/W); real solar eclipses light up
  as overlapping beads.
- Set your location in **⚙️ Configure → 📍 Your location** if the browser
  geolocation prompt is denied (no GPS required).
- The primary line reads `HH:MM (DDD.D°) · day · month · season · year` —
  true solar time (12:00 = solar noon) and the Sun's azimuth in degrees.

## CLI
```
python core/timekeeper.py                          # show now
python core/timekeeper.py --tradition vedic        # show now in another tradition
python core/timekeeper.py --lat 51.5 --lon -0.1    # cross-referenced solar noon
python core/timekeeper.py --observe-noon           # record solar noon
python core/timekeeper.py --moon 🌕               # record moon phase
python core/timekeeper.py --season Summer          # record a season event
```
