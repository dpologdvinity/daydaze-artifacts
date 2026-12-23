# [#1358 feat(city): make all outdoor land walkable to shoreline](https://github.com/dpologdvinity/daydaze/pull/1358)

https://github.com/dpologdvinity/daydaze/pull/1358

Merged 2026-12-23 08:20 UTC as `c58b5b5`. [All weeks](../../../README.md)

Issues: [#1366](https://github.com/dpologdvinity/daydaze/issues/1366)

Previous: [#1340 refactor(game): move karaoke files into src/game/karaoke/](../../2026-W52/pr-1340-refactor-game-move-karaoke-files-into-sr/README.md) | Next: [#1356 feat(player): add stamina-backed Shift running, double-Shift sprint, and Space jump](../../2026-W52/pr-1356-feat-player-add-stamina-backed-shift-run/README.md)

## What this PR did

#### Summary
- Adds `rect(WEST_EDGE, NORTH_EDGE, EAST_EDGE, WATER_Z)` to `CITY_AREA.surfaces` so players can walk on grass, medians, and open ground outdoors down to the shoreline instead of hitting invisible edges between `CITY_SURFACES` polygons.
- Keeps `CITY_SURFACES` unchanged so roads, sidewalks, yards, and traffic queries stay intact.
- Keeps `CITY_BLOCKERS` unchanged so buildings, fences, props, and pools still block movement.
- Adds a unit test in `src/game/city/layout.test.ts` confirming open grass is walkable and open ocean past `WATER_Z` is not.

#### Test plan

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1358-feat-walkable-outdoors/README.md)

Closes [#1366](https://github.com/dpologdvinity/daydaze/issues/1366)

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
