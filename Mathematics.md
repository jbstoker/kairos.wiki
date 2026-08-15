## The Mathematics of Kairos

Every value Kairos shows is computed locally from the formulas below — no
ephemeris tables, no network. Two independent engines (Meeus and SunCalc)
cross-check each other, and the Skyfield/JPL layer validates the celestial
side; where they disagree by more than a tolerance, Kairos says so instead
of hiding it. And always, per the constitution: **your observations
override the math.**

### 1. Day length

$$
D = \frac{2}{15}\cdot\arccos\!\big(-\tan\varphi\cdot\tan\delta\big) \quad[\text{hours}]
$$

φ = latitude, δ = solar declination. The arccos argument is clamped to
[−1, 1] (polar day/night).

- Source: `core/solar.py → estimate_day_length(lat_deg, declination_deg)`
- `estimate_day_length(0, 0)` → **12.0 h** (equator, equinox)
- `estimate_day_length(90 − 23.44, 23.44)` → **24.0 h** (Arctic Circle, solstice)
- `estimate_day_length(51.5, 20)` → **15.63 h** (London, declination 20°)

### 2. Solar time (observation-based)

$$
T_{solar} = (\text{now} - \text{last observed solar noon}) \bmod 24\ \text{h}
$$

Solar noon is the moment your shadow is shortest; Kairos measures hours
since then. With lat/lon known, the cross-referenced engine predicts noon,
but a recorded observation always wins.

- Source: `core/solar.py → current_solar_time()`; `core/timekeeper.py → _solar_time_and_noon()`
- `format_solar_time(14.53)` → `"14:31"`

### 3. The Moon

Synodic month: S = 29.53058867 days. Phase index i (0–7, 🌑…🌘) → age:

$$
A = \frac{i}{8}\cdot S
$$

- Source: `core/lunar.py → moon_age_from_phase()`
- `moon_age_from_phase(4)` → **14.77 d** (Full Moon); phase 0 → 0.0 d (New Moon)

The celestial engine computes the true fraction from the Sun–Moon
ecliptic-longitude difference: fraction = Δλ / 360°.

### 4. Julian Day & the Sun (Meeus engine)

*"Astronomical Algorithms"* — implemented in `core/meeus_algorithms.py`.

**Julian Day** (Gregorian, year ≥ 1582), D = day, h = decimal hours UT:

$$
JD = \lfloor 365.25(Y{+}4716)\rfloor + \lfloor 30.6001(M{+}1)\rfloor + D + B - 1524.5 + \frac{h}{24}
$$

where Y, M are year/month (M ≤ 2 → Y−1, M+12) and B = 2 − ⌊Y/100⌋ + ⌊⌊Y/100⌋/4⌋.

- `julian_day(2000,1,1,12)` → **2451545.0** (the J2000 epoch)
- `julian_day(2024,1,1)` → **2460310.5**

**Julian centuries since J2000:**

$$
T = \frac{JD - 2451545.0}{36525}
$$

- `T(2024-08-15 12h)` → **0.246215**

**Sun position (degrees):**

$$
\begin{aligned}
L_0 &= 280.46646 + 36000.76983\,T + 0.0003032\,T^2 && \text{(mean longitude)}\\
M &= 357.52911 + 35999.05029\,T - 0.0001537\,T^2 && \text{(mean anomaly)}\\
e &= 0.016708634 - 0.000042037\,T - 0.0000001267\,T^2 && \text{(eccentricity)}\\
C &= (1.914602 - 0.004817\,T - 0.000014\,T^2)\sin M\\
   &+ (0.019993 - 0.000101\,T)\sin 2M + 0.000289\sin 3M && \text{(equation of centre)}\\
\lambda &= L_0 + C - 0.00569 - 0.00478\sin\Omega,\quad \Omega = 125.04 - 1934.136\,T && \text{(apparent longitude)}\\
\varepsilon_0 &= 23.43929111 - 0.013004167\,T - 0.00000016389\,T^2 + 0.0000005036\,T^3\\
\varepsilon &= \varepsilon_0 + 0.00256\cos\Omega && \text{(true obliquity)}\\
\delta &= \arcsin(\sin\varepsilon\cdot\sin\lambda) && \text{(apparent declination)}
\end{aligned}
$$

- `apparent_longitude(2024-06-21 12h)` → **90.60°** (June solstice)
- `apparent_declination(2024-06-21 12h)` → **+23.44°**

**Equation of time** (minutes):

$$
y = \tan^2\!\tfrac{\varepsilon}{2}, \qquad
E = y\sin 2L_0 - 2e\sin M + 4ey\sin M\cos 2L_0 - \tfrac{1}{2}y^2\sin 4L_0 - 1.25\,e^2\sin 2M
$$
$$ \mathrm{EoT} = \deg(E)\times 4 $$

Positive = apparent sun ahead → solar noon before 12:00 mean time.

- 2024-02-11 → **−14.23 min** · 2024-11-03 → **+16.49 min**

**Solar noon (UTC)** at longitude λ:

$$
\text{noon}_{UTC} = 12{:}00 - \mathrm{EoT} - \frac{\lambda}{15}
$$

- `solar_noon_utc(0.0, 2024-08-15)` → **2024-08-15T12:04:24 UTC**

### 5. Precession & the equinox of date

Skyfield's ecliptic longitude is referenced to the J2000 frame. The
traditional *equinox-of-date* longitude (0° = vernal equinox) adds the IAU
general precession in longitude:

$$
p = \frac{5028.796195\,T + 1.1054348\,T^2 + 0.00007964\,T^3}{3600} \quad[\text{degrees}]
$$

- Source: `core/celestial.py → solar_longitude()`
- With this correction the Skyfield value and the independent Meeus engine
  agree to **~0.005°** across all dates (enforced by the test suite).

### 6. SunCalc (independent cross-check)

Classic SunCalc formulas — vendored at `web/lib/suncalc.js` and ported in
`core/suncalc_bridge.py`. d = days since J2000.

$$
\begin{aligned}
M &= 357.5291 + 0.98560028\,d && \text{(mean anomaly)}\\
C &= 1.9148\sin M + 0.02\sin 2M + 0.0003\sin 3M && \text{(equation of centre)}\\
L &= M + C + 102.9372^\circ + 180^\circ && \text{(ecliptic longitude)}\\
\alpha &= \operatorname{atan2}\big(\sin L\cos\varepsilon,\ \cos L\big) && \text{(right ascension, }\varepsilon=23.4397^\circ\text{)}\\
\delta &= \arcsin(\sin\varepsilon\sin L) && \text{(declination)}\\
H &= \theta_{sidereal} - \alpha && \text{(hour angle)}\\
h &= \arcsin(\sin\varphi\sin\delta + \cos\varphi\cos\delta\cos H) && \text{(altitude)}\\
A &= \operatorname{atan2}\big(\sin H,\ \cos H\sin\varphi - \tan\delta\cos\varphi\big) && \text{(azimuth)}
\end{aligned}
$$

Kairos solar noon = the moment H = 0 within the UTC day (scan + refine).
SunCalc and Meeus agree on solar noon to **~26 seconds**.

### 7. Sidereal time

Greenwich mean sidereal time (hours) at days-since-J2000 d:

$$
GMST = \frac{280.46061837 + 360.98564736629\,d}{15} \bmod 24
$$

Local sidereal time: $\;LST = (GMST_{hours} + \lambda/15) \bmod 24$

- Source: `core/celestial.py → local_sidereal_time()`; `web/kst_display.js → siderealHours()`
- GMST at J2000 → **18.6975 h** (exact); London 2024-08-15 12:00 UTC → **09h37m**

### 8. Seasons

Tropical seasons from solar longitude (Northern frame):

$$
\text{Spring }[0,90^\circ),\ \text{Summer }[90,180^\circ),\ \text{Autumn }[180,270^\circ),\ \text{Winter }[270,360^\circ)
$$

From the Gregorian month (approximation):
`season = SEASONS[((month+9) mod 12) // 3]`

- Source: `core/season.py`
- `season_for_month(4)` → **Spring**

### 9. Kairos calendars

**13-month solar calendar:** 13 × 28 + 1 = 365 days (day 365 is the year day).

$$
m = \left\lfloor\frac{d-1}{28}\right\rfloor,\qquad \text{day} = (d-1)\bmod 28 + 1
$$

Weekday: `WEEKDAYS[(d−1) mod 7]`, WEEKDAYS = Sun, Moon, Fire, Water, Earth, Air, Star.

**12-month traditions:** 5 × 31 + 7 × 30 = 365 days.

- Source: `core/utils.py → month_day_from_doy()`; `traditions/tartarian/calendar.py → tartarian_date()`
- `tartarian_date(1)` → **Solaris 1 (Sun)** · `tartarian_date(29)` → **Lunaris 1**
- `month_day_from_doy(365, 13)` → year day, day 1

### 10. Chinese five elements

Year element (heavenly-stem cycle, two years per element):

$$
\text{element} = \text{ELEMENTS}\big[((\text{year}-4)\bmod 10) // 2\big],\quad \text{ELEMENTS} = \text{Wood, Fire, Earth, Metal, Water}
$$

- Source: `traditions/chinese/five_elements.py → element_for_year()`
- `element_for_year(2024)` → **Wood**

### 11. Cross-referenced consensus

When several methods predict solar noon, Kairos takes the **circular mean**
of their times-of-day (minutes mᵢ, 0–1440):

$$
\theta_i = \frac{2\pi\, m_i}{1440}, \qquad
\bar m = \frac{\arg\!\sum_i e^{\,j\theta_i}}{2\pi}\times 1440
$$

Circular difference (shortest way around the 24 h circle):

$$
\Delta(a,b) = \min\!\big(|a-b|,\ 1440-|a-b|\big)
$$

If the largest pairwise disagreement exceeds 30 s, a warning is emitted
instead of hiding it.

- Source: `core/cross_reference.py`
- Mean of [770, 790, 772] min → **777.33 min** (≈ 12:57)
- Δ(1430, 10) (23:50 vs 00:10) → **20 min**

### 12. Precession checksum

One "Great Year" = 25,772 tropical years; rate ≈ 50.29″/yr:

$$
r = \frac{360}{25772} \approx 0.01397\ \text{deg/yr}
$$

Phase implied by a deep-time year E, and the phase observed today
(precession accumulated since J2000):

$$
\text{pos} = \frac{E \bmod 25772}{25772}\times 360, \qquad
\text{expected} = (\text{year} - 2000 + \text{fraction}) \times r
$$

Checksum passes when the circular difference ≤ tolerance (default 0.5°).

- Source: `core/checksum.py`
- `calculate_precession_position(4540002026.624)` → **90.8887°**; observed → **0.3718°**;
  difference **90.5°** → `inconsistent` (the round 4.54 Ga epoch is ~6,480 yr out of
  phase — an expected property of a round-number epoch, documented rather than hidden).
- The phase-aligned epoch **≈ 4,539,995,547** flips the status to `consistent`.

### 13. Earth-Age year & display

$$
Y = 4{,}540{,}000{,}000 + \text{year} + \frac{\text{day\_of\_year}-1}{365.2422}
$$

Display split into scale + precision joined by `/`:

$$
\text{scale} = \left(\frac{Y}{10^9}\right)\text{ floored to 2 decimals} + \text{"B"}, \qquad
\text{precision} = Y - \left\lfloor\frac{Y}{10^9}\times 100\right\rfloor \div 100 \times 10^9
$$

- Source: `core/timekeeper.py → format_year()`; `web/kst_display.js → formatYear()`
- `format_year(4540002026.624)` → **`"4.54B / 2026.624"`**

### Verification

The test suite pins every formula above to real values — the Skyfield solar
longitude and the Meeus engine agree to **< 0.05°** across dates, GMST at
J2000 is exact, the Arctic-Circle day length is exactly 24 h, and the moon
age at new/full moon is exact to a day-fraction.

```bash
pip install -r requirements.txt
python -m pytest tests
```
