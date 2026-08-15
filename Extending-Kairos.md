## Extending Kairos

Kairos is built to be forked and grown.

- **Add a tradition** — drop a JSON file in `data/traditions/`:
  `{name, months, month_names, year_day, season_names, weekdays?,
  elements?, archetypes?}`. It appears in the CLI and API, and after one
  line in `web/index.html` + `web/app.js` in the web app too.
- **Add a module** — a package under `modules/` with small pure functions
  that take strings/numbers and return suggestions.
- **Add an engine method** — a function in `core/`; write a test first.
- **Tests** — `python -m pytest tests`; every formula is pinned to a real
  value so regressions can't hide.
