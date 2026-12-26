# [#1527 fix(city): stop ?still=1 scenes redrawing nonstop in dev, unblock car meet tests](https://github.com/dpologdvinity/daydaze/pull/1527)

https://github.com/dpologdvinity/daydaze/pull/1527

Merged 2026-12-26 02:18 UTC as `64eb690`. [All weeks](../../../README.md)

Issues: [#1510](https://github.com/dpologdvinity/daydaze/issues/1510)

Previous: [#1408 feat(crafting): assemble and keep handmade crafts](../../2026-W52/pr-1408-feat-crafting-assemble-and-keep-handmade/README.md) | Next: [#1500 feat(garden): arrange harvested flowers into home bouquets](../../2026-W52/pr-1500-feat-garden-arrange-harvested-flowers-in/README.md)

## What this PR did

Fixes the browser tests that fail on most open PRs (car meet, courier map, drive-and-park, trainer sparring).

- **Root cause (car meet, courier map, [#1510](https://github.com/dpologdvinity/daydaze/issues/1510)):** in development the dev probe (`DevProbe.tsx`) set the canvas frameloop to `"always"` when it mounted. Every dev and Playwright run then drew `?still=1` scenes, and frame-capped ones, without stopping. On SwiftShader one city frame takes 1 to 3 s, so Playwright's actionability checks waited 80 to 170 s for a stable frame. The car meet test used up its 330 s timeout on three clicks. A local CPU profile showed 98% of main-thread time in `bindVertexArray`. The probe now overrides the loop only while it is paused, and puts back the scene's own choice afterward. Still mode now asks for the 10 frames that `data-frames` counts, because tests and shots wait for that number (it used to stop at 4 and only reached 10 because of the forced loop). Locally the car meet test went from 4.4 min to 55 s.
- **Drive test:** a pedestrian bumped her on the way to the car, and the "They walk away." note stayed on screen over the in-car controls, which blocked the horn click. The fight panel now clears its note and prompt once she is in a car.
- **Still-mode draw stats:** a still scene draws only on demand now, so `FrameCount` records calls and triangles on every frame it draws (it used to wait for every 30th frame). The real-city budget test (`dream-city.spec.ts`) asks the dev probe for two frames and reads the second sample.
- **Courier map test:** the test now waits for `data-frames` 10 before it opens the lazy City map. On a cold runner the city's first load blocked the main thread for about 50 s, which was most of the minute the map assertion allowed.
- **Sparring test:** the trainer punches on the wall clock. On a slow runner the bout ended before the jab click landed (the button was disabled, then removed from the page). The test now pauses the Playwright clock, jabs, and fast-forwards past the wind-up. No waits.

Closes [#1510](https://github.com/dpologdvinity/daydaze/issues/1510)

## Screenshots

![boxing-gym-door](boxing-gym-door.jpg)

*boxing-gym-door*

![boxing-gym](boxing-gym.jpg)

*boxing-gym*

![boxing-sparring](boxing-sparring.jpg)

*boxing-sparring*

![city-day](city-day.jpg)

*city-day*
