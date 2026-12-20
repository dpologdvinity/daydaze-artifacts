# [#940 fix(speedway): ride cars and the chase camera on the banked road](https://github.com/dpologdvinity/daydaze/pull/940)

https://github.com/dpologdvinity/daydaze/pull/940

Merged 2026-12-20 07:05 UTC as `e38ae51`. [All weeks](../../../README.md)

Issues: [#798](https://github.com/dpologdvinity/daydaze/issues/798)

Previous: [#863 feat(city): flash mob and celebrity sighting as joinable city events](../../2026-W51/pr-863-feat-city-flash-mob-and-celebrity-sighti/README.md) | Next: [#955 feat(marina): add Meshy decor to Starboard Marina](../../2026-W51/pr-955-feat-marina-add-meshy-decor-to-starboard/README.md)

## What this PR did

The Neon Oval's turns are banked: the road mesh rises up to ~3 m toward the outer edge, but cars were placed at y 0 and the chase camera sat at an absolute y 2.5. Entering the first turn put the car and camera under the asphalt, so the racing shot was a blurred road with no car. One `bankHeight()` (`src/game/speedway/track.ts`) now feeds the road mesh, every car's placement and the camera's height.

Not done: cars don't roll with the bank, so wheels clip the surface by ~0.2 m at the edges of a turn.

Closes [#798](https://github.com/dpologdvinity/daydaze/issues/798)

## Screenshots

**speedway-grid**

| Before | After |
| --- | --- |
| <a href="speedway-grid-before.jpg"><img src="speedway-grid-before.jpg" width="320" alt="speedway-grid"></a> | <a href="speedway-grid.jpg"><img src="speedway-grid.jpg" width="320" alt="speedway-grid"></a> |
