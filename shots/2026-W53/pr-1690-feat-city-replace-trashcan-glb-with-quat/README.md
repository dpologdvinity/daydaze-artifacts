# [#1690 feat(city): replace trashcan.glb with Quaternius CC0 model](https://github.com/dpologdvinity/daydaze/pull/1690)

https://github.com/dpologdvinity/daydaze/pull/1690

Merged 2026-12-28 20:18 UTC as `7afd570`. [All weeks](../../../README.md)

Issues: [#766](https://github.com/dpologdvinity/daydaze/issues/766)

Previous: [#1680 feat(catwalk): offline fashion show in the Runway Walk](../../2026-W53/pr-1680-feat-catwalk-offline-fashion-show-in-the/README.md) | Next: [#1691 feat(dialogue): Sloane's runway-theme lines and a {theme} token](../../2026-W53/pr-1691-feat-dialogue-sloane-s-runway-theme-line/README.md)

## What this PR did

Closes [#766](https://github.com/dpologdvinity/daydaze/issues/766)

Shots: city-day

Replace `public/models/street/trashcan.glb` (previously Poly Haven `metal_trash_can` decimated to 249 tris) with Quaternius's CC0 **Trashcan** (`polypizza:XSwahu252t`, 739 tris, 2 materials, normalized to 0.95 m tall).

- Single instanced mesh keeps `CityFurniture.tsx` at 1 draw call.
- Updated `art/street/build_street.py`, `src/game/city/budget.ts`, `src/game/city/solidDimensions.ts` (+ test), `src/game/city/traffic/carRoute.test.ts`, `src/game/core/credits.ts`, and `docs/assets.md`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1690-feat-trashcan-quaternius/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
