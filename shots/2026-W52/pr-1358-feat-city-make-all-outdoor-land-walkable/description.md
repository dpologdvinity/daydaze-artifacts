#### Summary
- Adds `rect(WEST_EDGE, NORTH_EDGE, EAST_EDGE, WATER_Z)` to `CITY_AREA.surfaces` so players can walk on grass, medians, and open ground outdoors down to the shoreline instead of hitting invisible edges between `CITY_SURFACES` polygons.
- Keeps `CITY_SURFACES` unchanged so roads, sidewalks, yards, and traffic queries stay intact.
- Keeps `CITY_BLOCKERS` unchanged so buildings, fences, props, and pools still block movement.
- Adds a unit test in `src/game/city/layout.test.ts` confirming open grass is walkable and open ocean past `WATER_Z` is not.

#### Test plan

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1358-feat-walkable-outdoors/README.md)

Closes [#1366](https://github.com/dpologdvinity/daydaze/issues/1366)