## FAQ

**Do I need the internet?** No. The core is pure math. The celestial
engine downloads one ephemeris file once, then runs offline.

**Do I need GPS or a location?** No — Kairos is observation-based. A
location only enables *predictions* (and the offline web engine).

**What is "4.54B / 2026.624"?** The Earth-Age year: ~4.54 billion years
plus the current year. The scale `4.54B` is the Earth's age; the
precision `2026.624` is where we are now within that era.

**Why does the checksum say "phase offset documented"?** Because the
round 4.54-billion epoch was never meant to be aligned with the
25,772-year precession cycle. The checksum's job is to confirm the offset
stays *constant* over time.

**What is the difference between the observed and tropical seasons?** The
tropical seasons (Spring…) come from solar longitude; the observed names
(Emergence…) are Kairos's rendering of the same four qualities.

**Can I use my own names?** Yes — everything is JSON constants, and it's
GPLv3. Rename anything.
