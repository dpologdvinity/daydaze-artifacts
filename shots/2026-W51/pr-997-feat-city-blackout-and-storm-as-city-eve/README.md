# [#997 feat(city): blackout and storm as city events](https://github.com/dpologdvinity/daydaze/pull/997)

https://github.com/dpologdvinity/daydaze/pull/997

Merged 2026-12-20 11:30 UTC as `8ba31bd`. [All weeks](../../../README.md)

Issues: [#514](https://github.com/dpologdvinity/daydaze/issues/514)

Previous: [#988 feat(art): add Meshy decor to nightlife A (Club Pulse, Orbit, Violet Hour, La Noche)](../../2026-W51/pr-988-feat-art-add-meshy-decor-to-nightlife-a/README.md) | Next: [#1004 feat(art): add Meshy decor to Little Manila venues (Kamayan Hall, Halo-Halo Haus, Purple Pandesal)](../../2026-W51/pr-1004-feat-art-add-meshy-decor-to-little-manil/README.md)

## What this PR did

Two new city events (kinds `storm` and `blackout`) for [#259](https://github.com/dpologdvinity/daydaze/issues/259), following the flash mob and celebrity pattern from [#863](https://github.com/dpologdvinity/daydaze/issues/863).

- **Storm**: rare (one chance in three per 3-hour slot, 4 minutes). While live, `useCityWeather` forces storm weather (rain and the dark storm sky build and clear over 20 s); lightning pulses the existing hemisphere light, so no new real lights. Reduced motion: steady storm lighting, no flashes. Join "Ride it out" at Downtown Plaza pays Street XP once per slot.
- **Blackout**: rare, only in the small hours (22:00 to 04:00 New York; one night in five, 5 minutes). A new `power` factor (0..1, separate from `neon` so the sky and fog do not change) scales only lit things: lit window, sign and lamp materials and glow (`dimForDay`), the sign point lights, and the Fleet's windows. The sign lights turn flickering blue-white emergency lights (same 4 real lights; steady under reduced motion), and a substation cabinet with a beacon marks where to "Help out" (Street XP once per night).
- Schedules are pure and shared (`storm.ts`, `blackout.ts`), so the server's `applyCityEvent` re-derives liveness from `cityEventAt` unchanged. Handwritten banks (`storm-watcher`, `grid-crew`, 10 lines per situation), `?storm=<s>` / `?blackout=<s>` flags, dev panel skips, docs, and `city-storm` / `city-blackout` shots.

Car headlamps stay on in a blackout on purpose (cars carry their own power), so `lampGain` is unchanged.

Closes [#514](https://github.com/dpologdvinity/daydaze/issues/514)

## Screenshots

![city-blackout](city-blackout.jpg)

*city-blackout*

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**city-flashmob**

| Before | After |
| --- | --- |
| <a href="city-flashmob-before.jpg"><img src="city-flashmob-before.jpg" width="320" alt="city-flashmob"></a> | <a href="city-flashmob.jpg"><img src="city-flashmob.jpg" width="320" alt="city-flashmob"></a> |

**city-heist-run**

| Before | After |
| --- | --- |
| <a href="city-heist-run-before.jpg"><img src="city-heist-run-before.jpg" width="320" alt="city-heist-run"></a> | <a href="city-heist-run.jpg"><img src="city-heist-run.jpg" width="320" alt="city-heist-run"></a> |

![city-storm](city-storm.jpg)

*city-storm*

**menu-ladders**

| Before | After |
| --- | --- |
| <a href="menu-ladders-before.jpg"><img src="menu-ladders-before.jpg" width="320" alt="menu-ladders"></a> | <a href="menu-ladders.jpg"><img src="menu-ladders.jpg" width="320" alt="menu-ladders"></a> |
