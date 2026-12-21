# [#945 perf(city): price the Meshy street props in the low-tier budget and give them lighter twins](https://github.com/dpologdvinity/daydaze/pull/945)

https://github.com/dpologdvinity/daydaze/pull/945

Merged 2026-12-21 11:01 UTC as `1f1a5e4`. [All weeks](../../../README.md)

Issues: [#772](https://github.com/dpologdvinity/daydaze/issues/772)

Previous: [#1110 fix(avatar): hold the dressing-room doll still](../../2026-W52/pr-1110-fix-avatar-hold-the-dressing-room-doll-s/README.md) | Next: [#943 feat(city): mount walk-in interiors by what the camera can see](../../2026-W52/pr-943-feat-city-mount-walk-in-interiors-by-wha/README.md)

## What this PR did

The Meshy street props were not priced by `lowTierCost`, so the real city's beach drew 2.9M triangles on the low tier while the budget test stayed green (#772).

- The layout-derived prop spots move to `src/game/city/meshyStreet.ts`. `lowTierCost` now tallies each spot within `LOW_RANGE` (50 m) with its twin's triangles. The facade-derived ones (water tanks, roof clutter, cornices, doors) stay in `src/client` and are priced on top in `meshyFacadeProps.test.ts`.
- 32 `-lo` twins (about 250-800 triangles, 256 px textures) built by `art/meshy/street-lo.sh` with gltf-transform simplify. The low tier draws only twins; the high tier draws the full model within 50 m and the twin beyond.
- The budget caught real overruns (250 draw-call limit), so pigeons, roof clutter, construction clutter, fire alarm boxes, e-bikes, bike racks, trash bags, standpipes and cellar doors are high-tier only. The park gate's draw cap went 235 to 245 and its triangle grid cap 290k to 294k, both with the 300k/250 budget unchanged.

Closes [#772](https://github.com/dpologdvinity/daydaze/issues/772)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
