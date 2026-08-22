## Data & file formats

Everything is plain JSON — auditable by hand.

| File | Contents |
| --- | --- |
| `data/observations.json` | your solar-noon, moon, and season observations (the anchor) |
| `data/traditions/*.json` | the seven traditions (names, months, seasons, weekdays, elements, archetypes) |
| `data/star_data.json` | the key stars and their seasonal meanings |
| `data/checksums.json` | the running precession-checksum log |
| `data/seasonal_data.json` | the user-editable seasonal produce & festivals (web + CLI) |
| `data/phytochemical_data.json` | the honest phytochemical inventory: compound lists, the USDA source link, and the data disclaimer |
| `data/phytochemical_notes.json` | per-item user notes added in the web app |
| `data/ephemeris/` | where local JPL ephemeris files can live |

Observation entry shape:
`{"timestamp": "2026-08-15T12:00:00", "value": "🌕"}`
