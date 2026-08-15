## Modules

Optional, additive layers that read the same moment:

- **food** — `food_for_moon(phase)`, `food_for_season(season)`,
  `food_for_tradition(tradition)`.
- **energy** — `mood_for_moon(phase)`, `festival_for_season(season)`,
  `ritual_for_archetype(archetype)`.
- **ritual** — `ritual_for_solar_time(hours)`, `ritual_for_weekday(day)`,
  `ritual_for_season(season)`.

The web app surfaces these as the "Today's energy" card (archetype, moon
mood, element, festival, seasonal food) and inside the help panel.
