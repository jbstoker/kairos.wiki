## Precession checksum & self-check

The second fold of the project: continuously verify the deep-time year
and the display, and notice if they drift.

The vernal equinox drifts through the fixed stars at ~50.29″/year — one
full "Great Year" every 25,772 years. `core/checksum.py` compares the
phase implied by the Earth-age year with the phase observed today:

```text
⚠️ Precession Checksum: Phase offset documented (round-number epoch; not phase-locked to the Great Year)
   Calculated equinox position: 90.8887°
   Observed equinox position:   0.3718°
   Difference: 90.5168° (tolerance: 0.5°)
   Phase offset: ~+6,480 years vs. the observed equinox (expected for a round epoch; the checksum tracks its consistency)
   Trend: stable across 3 checks (difference spread 0.0°)
```

- `track_checksum()` appends every check to `data/checksums.json`
  (atomic writes).
- `checksum_trend()` reports whether the offset has stayed put —
  `stable` means the epoch, the format, and the math are holding
  constant. Drift means something changed and needs attention.

The absolute offset is expected to stay fixed; **stability over time is
the real signal.**

```bash
python core/timekeeper.py --checksum      # one check
curl http://127.0.0.1:8000/api/checksum   # check + track (server)
```
