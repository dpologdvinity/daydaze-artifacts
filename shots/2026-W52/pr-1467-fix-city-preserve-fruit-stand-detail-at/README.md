# [#1467 fix(city): preserve fruit stand detail at distance](https://github.com/dpologdvinity/daydaze/pull/1467)

https://github.com/dpologdvinity/daydaze/pull/1467

Merged 2026-12-24 02:14 UTC as `7237754`. [All weeks](../../../README.md)

Issues: [#1413](https://github.com/dpologdvinity/daydaze/issues/1413)

Previous: [#1456 build(avatar): bake archived hair on CI runners](../../2026-W52/pr-1456-build-avatar-bake-archived-hair-on-ci-ru/README.md) | Next: [#1439 fix(ui): prevent farm seed picker and garden bed grid overflowing panel](../../2026-W52/pr-1439-fix-ui-prevent-farm-seed-picker-and-gard/README.md)

## What this PR did

Refs [#1413](https://github.com/dpologdvinity/daydaze/issues/1413).

The generic Meshy distance pass reduced the existing sidewalk fruit stand to 359 triangles, removing its canopy poles, scaffold and recognizable produce. Repack the existing 4,107-triangle model with a dedicated 1,766-triangle distance mesh, 512px textures and a tighter simplification error. The model still uses one draw call. Add a regression for its geometry budget and dedicated low and high street captures.

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

![fruit-stand-detail-high](fruit-stand-detail-high.jpg)

*fruit-stand-detail-high*

![fruit-stand-detail](fruit-stand-detail.jpg)

*fruit-stand-detail*
