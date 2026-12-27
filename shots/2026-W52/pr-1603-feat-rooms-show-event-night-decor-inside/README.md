# [#1603 feat(rooms): show event-night decor inside walk-in venues](https://github.com/dpologdvinity/daydaze/pull/1603)

https://github.com/dpologdvinity/daydaze/pull/1603

Merged 2026-12-27 21:30 UTC as `80a63ac`. [All weeks](../../../README.md)

Issues: [#1084](https://github.com/dpologdvinity/daydaze/issues/1084)

Previous: [#1544 fix(wanted): re-dispatch a foot officer stalled on an obstacle](../../2026-W52/pr-1544-fix-wanted-re-dispatch-a-foot-officer-st/README.md) | Next: [#1610 perf(city): disable transmission pass on instanced city props](../../2026-W52/pr-1610-perf-city-disable-transmission-pass-on-i/README.md)

## What this PR did

Closes [#1084](https://github.com/dpologdvinity/daydaze/issues/1084)

##### Summary
- Mount `NightDecor` lazily inside the active walk-in interior group in `WalkInInteriors.tsx` (room-local coordinates, keyed by `useWalkInVenue()` derived from `walkInVenueAt`) in its own `AssetBoundary` + `Suspense` boundary so loading decor never suspends the room or hides `RoomReady`.
- Add pure helpers in `src/game/venues/nightlife/nightLook.ts` (`DEFAULT_DECOR_AIR`, `decorBox`, `embeddedDecorAllowed`, `activeWalkInDecorVenue`) to clamp embedded decor beneath each walk-in's shell ceiling and exclude outdoor star domes / missing decor.
- Make `NightDecor` embedded-safe via `useEmbedded()`: skips `<hemisphereLight>` (0 extra real lights, leaving the city's light rig untouched), skips `<NightGrade>` (avoids mutating city sky/fog/lights/skyline or leaking `uvGlow`), skips `<StarDome>`, keeps `Beams` within `box.air`, and disposes `Beams`'s cone geometry and material on unmount.
- Add unit tests in `src/game/venues/nightlife/nightLook.test.ts` covering standalone and walk-in bounds across all `WALK_INS`, `embeddedDecorAllowed`, and `activeWalkInDecorVenue`.

##### Verification
- `nice -n 19 node --experimental-strip-types --test src/game/venues/nightlife/nightLook.test.ts src/client/city/walkInVisibility.test.ts src/game/city/walkIns.test.ts src/game/events/events.test.ts` — 40/40 passed
- `nice -n 19 npx eslint` on touched files — passed
- `nice -n 19 npx prettier --write` on touched files — passed
- `nice -n 19 npm run lint:deps` — 0 violations (1462 modules, 8524 dependencies)

##### Visual checks (low tier)
Shots: room=city&quality=low&time=23:30&night=karaoke-battle&at=122.5,66&cam=125,2.2,66,119,1.6,66 room=city&quality=low&time=23:30&night=karaoke-battle&at=126.5,66&cam=128.5,1.8,66,119,1.6,66 room=city&quality=low&time=23:30&night=karaoke-battle&at=129,66&cam=132,2.0,66,122,1.6,66 room=city&quality=low&time=23:30&night=jpop-night&at=333.5,50.3&cam=331,1.8,50.3,336,1.2,50.3

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1603-feat-walkin-night-decor-1084/README.md)

## Screenshots

![room-city-quality-low-time-23-30-night-jpop-night-at-333-5-50-3-cam-331-1-8-50-3-336-1-2-50-3](room-city-quality-low-time-23-30-night-jpop-night-at-333-5-50-3-cam-331-1-8-50-3-336-1-2-50-3.jpg)

*room-city-quality-low-time-23-30-night-jpop-night-at-333-5-50-3-cam-331-1-8-50-3-336-1-2-50-3*

![room-city-quality-low-time-23-30-night-karaoke-battle-at-122-5-66-cam-125-2-2-66-119-1-6-66](room-city-quality-low-time-23-30-night-karaoke-battle-at-122-5-66-cam-125-2-2-66-119-1-6-66.jpg)

*room-city-quality-low-time-23-30-night-karaoke-battle-at-122-5-66-cam-125-2-2-66-119-1-6-66*

![room-city-quality-low-time-23-30-night-karaoke-battle-at-126-5-66-cam-128-5-1-8-66-119-1-6-66](room-city-quality-low-time-23-30-night-karaoke-battle-at-126-5-66-cam-128-5-1-8-66-119-1-6-66.jpg)

*room-city-quality-low-time-23-30-night-karaoke-battle-at-126-5-66-cam-128-5-1-8-66-119-1-6-66*

![room-city-quality-low-time-23-30-night-karaoke-battle-at-129-66-cam-132-2-0-66-122-1-6-66](room-city-quality-low-time-23-30-night-karaoke-battle-at-129-66-cam-132-2-0-66-122-1-6-66.jpg)

*room-city-quality-low-time-23-30-night-karaoke-battle-at-129-66-cam-132-2-0-66-122-1-6-66*
