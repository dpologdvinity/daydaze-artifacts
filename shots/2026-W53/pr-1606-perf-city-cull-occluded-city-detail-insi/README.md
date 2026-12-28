# [#1606 perf(city): cull occluded city detail inside walk-ins on low tier](https://github.com/dpologdvinity/daydaze/pull/1606)

https://github.com/dpologdvinity/daydaze/pull/1606

Merged 2026-12-28 03:28 UTC as `e3d986f`. [All weeks](../../../README.md)

Issues: [#1091](https://github.com/dpologdvinity/daydaze/issues/1091)

Previous: [#1616 fix(avatar): improve tall boot clearance under existing garments](../../2026-W53/pr-1616-fix-avatar-improve-tall-boot-clearance-u/README.md) | Next: [#1631 perf(city): merge WalkInShells proxy meshes and drop unused cityDream.set](../../2026-W53/pr-1631-perf-city-merge-walkinshells-proxy-meshe/README.md)

## What this PR did

Refs [#1091](https://github.com/dpologdvinity/daydaze/issues/1091)
Shots: auto

#### Summary
When the player stands inside a walk-in venue on the **low** tier (`walkInAt(x, z) !== null`), the city now drops exterior detail occluded by the venue's walls while keeping street sightlines straight outside the doorway and front windows intact.

- **Pure helpers (`src/game/city/walkIns.ts`)**: added `INDOOR_SIGHTLINE_RANGE = 18`, `walkInAt(x, z)`, and `inWalkInSightline(w, x, z, range)` (front half-space of the facade within `range` meters of the doorway center). `walkInVenueAt` delegates to `walkInAt`.
- **Budget parity (`src/game/city/budget.ts`)**: `lowTierCost` mirrors the indoor low-tier cull whenever `bays && walkInAt(at[0], at[1])` is non-null (overview mode and all outside/doorway/sidewalk views stay untouched).
- **Client culling (zero unmount/remount, no edits to `WalkInInteriors.tsx`)**:
  - Added `useIndoorWalkIn(active)` in `src/client/city/here.ts`.
  - Hid `farStandIn` in `src/client/city/RealBuildings.tsx` while real nearby facades stay visible across the street.
  - Wrapped `Fleet`, `SeasonalDressing`, `ParkButterflies`, `DogPark`, `BandShell`, `ParkWildlife`, and `ChatGroups` in `<group visible={!indoorLow}>` inside `src/client/city/CityScene.tsx` (keeps simulations running and avoids GLTF reloads on doorway crossing).
  - Filtered `CityTrees`, `CityFurniture` (and contact pads), `ParkedCars`, `QueueCrowd` (meshes, sneezes, labels), and `MeshyStreet` by `inWalkInSightline` when inside on the low tier.
- **Ceilings & tests**: added `INSIDE_CEILING` in `src/game/city/interiorBudget.ts`, updated `src/game/city/interiorBudget.test.ts` to assert both `INSIDE_CEILING` and `inside < doorway`, and added unit tests in `src/game/city/walkIns.test.ts` and `src/game/city/budget.test.ts`.

#### Modeled Low-Tier Before vs After (3 m inside, `lowTierCost`)

| Venue | City Before (C / T) | City After (C / T) | City Delta (C / T) | Inside + Room Before | Inside + Room After | Meets <=250 / 300k? |
|---|---:|---:|---:|---:|---:|:---:|
| filipino-joint | 109 / 219.2k | 72 / 147.8k | -37 / -71.4k | 173 / 350.1k | 136 / 278.6k | YES |
| ube-bakery | 105 / 223.1k | 77 / 149.3k | -28 / -73.8k | 186 / 374.9k | 158 / 301.1k | no |
| boba-matcha | 117 / 219.5k | 72 / 131.6k | -45 / -87.9k | 176 / 326.1k | 131 / 238.2k | YES |
| ramen-shop | 142 / 269.9k | 96 / 190.1k | -46 / -79.8k | 206 / 434.8k | 160 / 355.0k | no |
| sushi-bar | 140 / 275.2k | 97 / 186.7k | -43 / -88.5k | 206 / 391.1k | 163 / 302.6k | no |
| kamayan-hall | 106 / 225.0k | 70 / 140.1k | -36 / -84.9k | 208 / 410.5k | 172 / 325.5k | no |
| halo-halo-cafe | 120 / 243.3k | 75 / 154.6k | -45 / -88.7k | 197 / 393.7k | 152 / 305.0k | no |
| boxing-gym | 105 / 131.1k | 77 / 104.5k | -28 / -26.6k | 160 / 226.1k | 132 / 199.5k | YES |
| velvet-room | 146 / 319.1k | 100 / 123.7k | -46 / -195.4k | 234 / 476.7k | 188 / 281.3k | YES |
| pulse | 171 / 339.8k | 116 / 163.5k | -55 / -176.3k | 296 / 451.4k | 241 / 275.1k | YES |
| la-noche | 153 / 275.4k | 89 / 143.0k | -64 / -132.4k | 335 / 521.0k | 271 / 388.7k | no |
| karaoke | 114 / 177.0k | 72 / 83.3k | -42 / -93.7k | 191 / 235.1k | 149 / 141.4k | YES |
| bowling | 100 / 240.1k | 74 / 143.2k | -26 / -96.9k | 199 / 331.6k | 173 / 234.6k | YES |
| warehouse | 114 / 188.1k | 72 / 91.1k | -42 / -97.0k | 322 / 458.7k | 280 / 361.6k | no |
| salon* | 120 / 151.4k | 82 / 92.8k | -38 / -58.6k | 328 / 421.9k | 290 / 363.3k | no |
| pottery* | 141 / 203.7k | 93 / 108.0k | -48 / -95.7k | 349 / 474.2k | 301 / 378.5k | no |
| gallery* | 126 / 237.6k | 89 / 126.3k | -37 / -111.3k | 334 / 508.1k | 297 / 396.8k | no |
| bookshop* | 132 / 177.4k | 97 / 112.4k | -35 / -65.0k | 340 / 447.9k | 305 / 382.9k | no |
| dealership* | 112 / 123.9k | 84 / 87.8k | -28 / -36.1k | 320 / 394.4k | 292 / 358.3k | no |
| aquarium* | 209 / 296.6k | 98 / 126.9k | -111 / -169.7k | 417 / 567.1k | 306 / 397.4k | no |
| museum* | 120 / 199.9k | 85 / 111.7k | -35 / -88.2k | 328 / 470.4k | 293 / 382.2k | no |

\* The 7 Arts District rooms are still priced at `warehouse`'s standalone cost (201 / 270.5k) in `ROOM_COST`.

#### Remaining Follow-ups for [#1091](https://github.com/dpologdvinity/daydaze/issues/1091)
- `la-noche`'s own room geometry still adds +287 calls / +651k tris in the real city (needs room-side merging/instancing, not city culling).
- Replace the 7 Arts District placeholder `ROOM_COST` rows with their measured standalone costs, and re-run `scripts/walkin-cost.ts` to retire/tighten `PINNED_CEILING`.

#### Verification
- `node --experimental-strip-types --test src/game/city/interiorBudget.test.ts src/game/city/budget.test.ts src/game/city/walkIns.test.ts` — 48/48 pass.
- `npx prettier --write` and `npx eslint` on all 14 touched files — 0 errors (2 pre-existing complexity warnings in `CityScene.tsx` and `budget.ts`).
- `npm run lint:deps` — 0 violations (1462 modules, 8531 dependencies cruised).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1606-perf-walkin-city-cull-1091/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |

**spot-pulse**

| Before | After |
| --- | --- |
| <a href="spot-pulse-before.jpg"><img src="spot-pulse-before.jpg" width="320" alt="spot-pulse"></a> | <a href="spot-pulse.jpg"><img src="spot-pulse.jpg" width="320" alt="spot-pulse"></a> |

**storefront-skylark**

| Before | After |
| --- | --- |
| <a href="storefront-skylark-before.jpg"><img src="storefront-skylark-before.jpg" width="320" alt="storefront-skylark"></a> | <a href="storefront-skylark.jpg"><img src="storefront-skylark.jpg" width="320" alt="storefront-skylark"></a> |
