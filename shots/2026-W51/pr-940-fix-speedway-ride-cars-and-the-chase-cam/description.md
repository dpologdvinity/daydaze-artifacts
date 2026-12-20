The Neon Oval's turns are banked: the road mesh rises up to ~3 m toward the outer edge, but cars were placed at y 0 and the chase camera sat at an absolute y 2.5. Entering the first turn put the car and camera under the asphalt, so the racing shot was a blurred road with no car. One `bankHeight()` (`src/game/speedway/track.ts`) now feeds the road mesh, every car's placement and the camera's height.

Not done: cars don't roll with the bank, so wheels clip the surface by ~0.2 m at the edges of a turn.

Closes [#798](https://github.com/dpologdvinity/daydaze/issues/798)