# Kairos — Natural Time System

**Time you observe, not time you obey.**

[![CI](https://github.com/jbstoker/kairos/actions/workflows/ci.yml/badge.svg)](https://github.com/jbstoker/kairos/actions)
[![License: GPLv3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)

Kairos is an open-source, offline-first, observation-based time system. It
works without GPS, internet, or precomputed tables, and it anchors itself
to what you can actually see: the sun, the moon, the stars, and the
seasons. It is a companion to conventional calendars, not a replacement
for them — a different way to *feel* time.


## Overview

Kairos rests on two commitments, and everything else follows from them:

1. **The sky is the clock.** Solar longitude, lunar age, sidereal time,
   the dawn stars, and the positions of the planets are computed locally
   from astronomy's own formulas — no ephemeris service, no network clock,
   no external authority. Your own observations (the shortest shadow, the
   shape of the moon) are the final authority over any calculation.
2. **The deep time is checked.** The Earth-Age year (`4.54B / 2026.624`)
   is continuously validated against the observed precession of the
   equinox. If the epoch, the display format, or the math ever drift, a
   tracked checksum notices and reports it — Kairos does not silently
   correct; it notifies.

The system is organised in three layers:

- **`core/`** — the engines: observation storage, solar/lunar/seasonal
  math, the Meeus and SunCalc algorithms, the Skyfield-based celestial
  engine, cross-referencing, and the precession checksum.
- **`traditions/` + `modules/`** — seven calendars to read the same sky
  through, and optional food / energy / ritual layers.
- **`web/` + `hardware/`** — an offline-first progressive web app and
  firmware for physical Kairos clocks.

## Features

- **Observation-first time** — record solar noon, the moon's phase, and
  season events; they override any calculation.
- **Cross-referenced solar noon** — three independent methods (Meeus,
  SunCalc, optional Skyfield) agree before Kairos trusts a prediction.
- **Seven traditions** — Rhythm (the observed calendar), Tartarian,
  Celtic, Chinese, Vedic, Mesopotamian, and Mystical.
- **Celestial engine (KST)** — solar longitude, lunar age, sidereal time,
  dawn stars, heliacal-rising hints, and planet positions.
- **Sky-dome observation matrix** — the web app places the Sun and Moon by
  their real altitude/azimuth on a circular degree wheel (0–360°, N/E/S/W),
  and detects solar eclipses (including partial ones) as overlapping beads.
- **Solar-position display** — `HH:MM (DDD.D°)` — true solar time (12:00 =
  solar noon) with the Sun's real azimuth as the degree.
- **Manual observer location** — no GPS? Set it in ⚙️ Configure.
- **Continuous self-check** — a tracked precession checksum with a trend
  that reports drift instead of hiding it.
- **Offline-first PWA** — runs with no server at all (SunCalc in the
  browser), installable, fully local.
- **Hardware clocks** — Raspberry Pi Pico and ESP32 firmware.
- **GPLv3** — free to use, modify, and share; derivatives must stay open.

## Philosophy

- No dependency on satellites or cloud services
- Usable by anyone, anywhere, of any age
- Modular: use time, food, and energy modules as you wish
- Transparent: all calculations are verifiable and open
- Observation over authority — the sky you see is the final word


## Browse the wiki

- **[Home](Home)**
- **[The Rhythm of Kairos](The-Rhythm-of-Kairos)**
- **[Getting Started](Getting-Started)**
- **[The Kairos Calendar](Kairos-Calendar)**
- **[Traditions](Traditions)**
- **[Modules](Modules)**
- **[Celestial Engine (KST)](Celestial-Engine)**
- **[Precession Checksum](Precession-Checksum)**
- **[Web App](Web-App)**
- **[Hardware](Hardware)**
- **[Data & Formats](Data-and-Formats)**
- **[API Reference](API-Reference)**
- **[Configuration](Configuration)**
- **[Mathematics](Mathematics)**
- **[Extending Kairos](Extending-Kairos)**
- **[Project Structure](Project-Structure)**
- **[FAQ](FAQ)**
- **[Testing](Testing)**
- **[License](License)**
