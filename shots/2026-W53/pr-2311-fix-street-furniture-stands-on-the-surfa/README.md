# [#2311 fix(street): furniture stands on the surface and its contact pad hugs the same base](https://github.com/dpologdvinity/daydaze/pull/2311)

https://github.com/dpologdvinity/daydaze/pull/2311

Merged 2027-01-01 01:26 UTC as `6bc70ec`. [All weeks](../../../README.md)

Issues: [#1869](https://github.com/dpologdvinity/daydaze/issues/1869)

Previous: [#2310 chore(deps): upgrade three and @types/three to 0.188 and postprocessing to 6.39.7](../../2026-W53/pr-2310-chore-deps-upgrade-three-and-types-three/README.md) | Next: [#2319 feat(avatar): add Tousled Flow hairstyle](../../2026-W53/pr-2319-feat-avatar-add-tousled-flow-hairstyle/README.md)

## What this PR did

Every furniture GLB has its base at y = 0 (checked from the files' POSITION bounds: lamp, hydrant, trashcan, bench, mailbox, newsbox, vending, meter, bikerack, planter, trafficlight, busstop, fare-kiosk, ticket-terminal, utilitypole, trashbags, bicycle all start at 0.000), so none bakes in the sidewalk lift. Spots without a `y` were drawn at y = 0, 0.14 m inside the sidewalk, while the pad sat at 0.14 + lift. Both now use `furnitureBaseY` (`src/game/city/street/furnitureBase.ts`, tested): the spot's own `y`, else the drawn surface under it (`surfaceHeightAt`). Lamp bulbs ride up with their posts.

## Screenshots

![room-city-at-28-5-10-5-yaw-2-36-quality-low-time-12-00](room-city-at-28-5-10-5-yaw-2-36-quality-low-time-12-00.jpg)

*room-city-at-28-5-10-5-yaw-2-36-quality-low-time-12-00*
