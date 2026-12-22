# [#1214 fix(city): drop resolved food-bistro-rue exception from KNOWN\_BLOCKED](https://github.com/dpologdvinity/daydaze/pull/1214)

https://github.com/dpologdvinity/daydaze/pull/1214

Merged 2026-12-22 03:58 UTC as `128d3cf`. [All weeks](../../../README.md)

Issues: [#1087](https://github.com/dpologdvinity/daydaze/issues/1087)

Previous: [#1197 fix(rooms): map Clay Day wheel seat through room transform](../../2026-W52/pr-1197-fix-rooms-map-clay-day-wheel-seat-throug/README.md) | Next: [#1206 fix(ui): style mirror's Open Character Lab link and clear the tab bar](../../2026-W52/pr-1206-fix-ui-style-mirror-s-open-character-lab/README.md)

## What this PR did

Closes [#1087](https://github.com/dpologdvinity/daydaze/issues/1087)

`food-bistro-rue`'s door at `(328.5, -200)` and spot camera line are now clear of all props, furniture, signs, lights, and poles on `main`.

Removed `food-bistro-rue` from `KNOWN_BLOCKED` in `src/game/city/spots.test.ts`.

Verification:
- `node --experimental-strip-types --test src/game/city/spots.test.ts` (10/10 pass)

#### Summary by Sourcery

Enhancements:
- Remove `food-bistro-rue` from the known-blocked exceptions so it is checked by the city spot test.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1214-fix-bistro-rue-door/README.md)

## Screenshots

**spot-aquarium**

| Before | After |
| --- | --- |
| <a href="spot-aquarium-before.jpg"><img src="spot-aquarium-before.jpg" width="320" alt="spot-aquarium"></a> | <a href="spot-aquarium.jpg"><img src="spot-aquarium.jpg" width="320" alt="spot-aquarium"></a> |

**spot-arcade-square**

| Before | After |
| --- | --- |
| <a href="spot-arcade-square-before.jpg"><img src="spot-arcade-square-before.jpg" width="320" alt="spot-arcade-square"></a> | <a href="spot-arcade-square.jpg"><img src="spot-arcade-square.jpg" width="320" alt="spot-arcade-square"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |

**spot-pulse**

| Before | After |
| --- | --- |
| <a href="spot-pulse-before.jpg"><img src="spot-pulse-before.jpg" width="320" alt="spot-pulse"></a> | <a href="spot-pulse.jpg"><img src="spot-pulse.jpg" width="320" alt="spot-pulse"></a> |

**spot-velvet-room**

| Before | After |
| --- | --- |
| <a href="spot-velvet-room-before.jpg"><img src="spot-velvet-room-before.jpg" width="320" alt="spot-velvet-room"></a> | <a href="spot-velvet-room.jpg"><img src="spot-velvet-room.jpg" width="320" alt="spot-velvet-room"></a> |
