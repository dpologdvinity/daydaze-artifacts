# [#1533 feat(cold): realistic cover range and lingering uncovered germ clouds](https://github.com/dpologdvinity/daydaze/pull/1533)

https://github.com/dpologdvinity/daydaze/pull/1533

Merged 2026-12-26 05:05 UTC as `e455e81`. [All weeks](../../../README.md)

Previous: [#1505 feat(home): add customizable freshwater aquarium](../../2026-W52/pr-1505-feat-home-add-customizable-freshwater-aq/README.md) | Next: [#1536 feat(dev): add scene type filters, solo, gizmo, texture info & edit ledger](../../2026-W52/pr-1536-feat-dev-add-scene-type-filters-solo-giz/README.md)

## What this PR did

#### Summary
- Replaced inverted covered-range multiplier with realistic forward-reach reduction in `src/game/cold.ts`:
  - `ELBOW_RANGE_MULT = 0.45` (sneeze ~1.17 m, cough ~0.81 m)
  - `TISSUE_RANGE_MULT = 0.2` (sneeze ~0.52 m, cough ~0.36 m)
  - Uncovered keeps full `SNEEZE_MAX_DIST` (`2.6 m`) and `COUGH_MAX_DIST` (`1.8 m`).
- Added lingering aerosol germ clouds (`GermCloud`, `createGermCloud`, `germCloudChance`, `pruneGermClouds`) for uncovered, unmasked sneezes and coughs:
  - Indoors lasts `45 s`, outdoors lasts `12 s`.
  - Decays linearly with age and distance; masks block infection; `fromId` skips self-infection.
  - Covered or masked sneezes/coughs leave no lingering cloud.
- Wired `spawnGermCloud` in `src/client/world/cold.ts`, `src/client/App.tsx` (player sneezes/coughs, NPC exposures, and player walking into active clouds), and `src/client/city/Pedestrians.tsx` (healthy pedestrians walking into active clouds, throttled to 1s per pedestrian).
- Updated `src/client/city/Pedestrians.tsx` so covered player sneezes pass `coverKind: "elbow"` instead of treating them as `sneezerMasked: true`.
- Added unit tests in `src/game/cold.test.ts` covering realistic cover reach reduction and lingering germ clouds.

#### Test plan

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1533-feat-covered-sneeze-range/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
