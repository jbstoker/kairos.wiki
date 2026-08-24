## Time calculation & the Kepler second

Kairos's Kepler clock divides the apparent solar day into a **26 × 28 × 7**
grid — **26 Strides × 28 Beats × 7 Pulses = 5,096 Pulses** per day. The
**pulse is the heartbeat of the system**, and it *breathes*:

- One pulse is **1/5,096 of the apparent solar day** — on average
  **16.955 Gregorian seconds**, varying by a few milliseconds through the
  year (a **Kepler second** is one pulse: the fundamental unit that keeps
  Kairos honest to the sky).
- The length comes from the **equation of time** (Meeus, *Astronomical
  Algorithms*, ch. 28) — the difference between sundial (apparent) time and
  mean clock time, caused by Earth's elliptical orbit (**Kepler's law**) and
  the axial tilt.
- Because 5,096 pulses always span exactly **one apparent solar day**
  (≈ 86,400 s ± 30 s), the calendar stays aligned with the sky **without
  leap days** — instead of skipping a day, the pulse simply lengthens or
  shortens.

The web app shows this live: choose **🌿 Kairos Kepler** in ⚙️ Configure →
⏱️ Time System and a pulse panel under the clock displays the current
**pulse length**, the **apparent day length** (with its 📈 / 📉 trend against
a mean day) and the **equation of time** in minutes. The whole pulse grid is
anchored at apparent solar midnight — `01:01:01` — so the clock reads the
same sky the dial shows.

**Dual-Time** — the text and the dial are decoupled by design: the time you
read is the **global orbital time** (a pure pulse count, identical for every
observer), while the **Sun hand / sky-dome always points to the real Sun
azimuth for your location** (shown as `Dial: SS:BB:PP` in the Kepler info
panel). The hand obeys the sky you observe; the text keeps the shared epoch.

---
