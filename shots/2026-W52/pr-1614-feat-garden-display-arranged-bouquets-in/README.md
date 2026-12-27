# [#1614 feat(garden): display arranged bouquets in placed apartment vases](https://github.com/dpologdvinity/daydaze/pull/1614)

https://github.com/dpologdvinity/daydaze/pull/1614

Merged 2026-12-27 21:40 UTC as `22289ec`. [All weeks](../../../README.md)

Issues: [#1489](https://github.com/dpologdvinity/daydaze/issues/1489)

Previous: [#1610 perf(city): disable transmission pass on instanced city props](../../2026-W52/pr-1610-perf-city-disable-transmission-pass-on-i/README.md) | Next: [#1613 feat(city): add upcoming rotating car meet schedule board](../../2026-W52/pr-1613-feat-city-add-upcoming-rotating-car-meet/README.md)

## What this PR did

Refs [#1489](https://github.com/dpologdvinity/daydaze/issues/1489)

#### Summary
- Added pure helper `bouquetDisplaySpot(items, defaultSpot)` in `src/game/gardenBouquets.ts` to place a saved bouquet inside the first placed apartment `vase` furniture piece (`y = 0.11`, matching `FURNITURE_CATALOG.vase.height` of `0.45 m` to `BouquetModel`'s stem anchor), falling back to the existing window sill spot when no `vase` is on the grid.
- Added `bare` mode to `BouquetModel` so stems render without a duplicate wrap, ribbon, or built-in vase when seated inside a placed furniture `vase`.
- Updated `Apartment.tsx` so `BouquetVase` reads `standing.furniture` (moving automatically when the vase is carried or removed) and preserves `data-bouquet-vase` while adding `data-bouquet-spot` (`"vase"` or `"sill"`).
- Added `bouquetHarmonyLabel(bouquet)` in `src/game/venues/dining/florist.ts` and `GARDEN_PAIRINGS` / `bouquetPairingNote(bouquet)` in `src/game/gardenBouquets.ts`, surfaced in `GardenBouquetPanel.tsx` so players see counted stem combinations and recipe pairing notes cleanly as they arrange.
- Deferred friend gifting and authoritative Hustle XP until PR [#1605](https://github.com/dpologdvinity/daydaze/issues/1605) merges.

#### Verification
- `node --experimental-strip-types --test src/game/gardenBouquets.test.ts src/game/venues/dining/florist.test.ts` (13/13 pass)
- `npx prettier --write` on touched files
- `npx eslint` on touched files (0 errors/warnings)
- `npm run lint:deps` (0 violations across 1462 modules)

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1614-feat-bouquet-placeable-vase-1489/README.md)

## Screenshots

**apartment-photos**

| Before | After |
| --- | --- |
| <a href="apartment-photos-before.jpg"><img src="apartment-photos-before.jpg" width="320" alt="apartment-photos"></a> | <a href="apartment-photos.jpg"><img src="apartment-photos.jpg" width="320" alt="apartment-photos"></a> |

![apartment](apartment.jpg)

*apartment*

![florist](florist.jpg)

*florist*
