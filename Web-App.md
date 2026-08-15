## The web app

The PWA in `web/` is self-contained and installable (manifest + service
worker). Open it two ways:

```bash
python web/server.py               # http://127.0.0.1:8000 (+ /api/kst, /api/now, /api/checksum)
# or just open web/index.html directly — the offline SunCalc engine takes over
```

- **Visual leadership** — Kairos Time is the primary display; Gregorian is
  a small footnote; the tradition is an optional layer.
- **Observation buttons** — "Shadow Shortest", the season buttons, and the
  moon emojis store observations in `localStorage` and re-calibrate the
  display instantly.
- **Help panel (?)** — explains every number, the planets' positions and
  traditional meanings, today's energy (archetype, moon mood, element,
  festival, seasonal food), and the five elements.
- **Offline mode** uses browser geolocation (else `kairos_location` in
  localStorage, else 52°N 5°E) to run the SunCalc engine locally.
