# [#1718 feat(city): build Little Manila plaza paving, seating, lights and stage props](https://github.com/dpologdvinity/daydaze/pull/1718)

https://github.com/dpologdvinity/daydaze/pull/1718

Merged 2026-12-29 00:27 UTC as `b2346d8`. [All weeks](../../../README.md)

Issues: [#1024](https://github.com/dpologdvinity/daydaze/issues/1024)

Previous: [#1722 feat(crafting): restore a vintage cabinet at the apartment workbench](../../2026-W53/pr-1722-feat-crafting-restore-a-vintage-cabinet/README.md) | Next: [#1698 feat(avatar): iris size and limbal ring sliders](../../2026-W53/pr-1698-feat-avatar-iris-size-and-limbal-ring-sl/README.md)

## What this PR did

Closes [#1024](https://github.com/dpologdvinity/daydaze/issues/1024)

Slice 2 of the Little Manila plaza and performance nook (Slice 1 landed in [#1617](https://github.com/dpologdvinity/daydaze/issues/1617)):

- **Pure layout & data** (`src/game/city/events/littleManilaPlaza.ts` + `littleManilaPlaza.test.ts`):
  - Adds `LITTLE_MANILA_PLAZA` (`x: -216..-193, z: 11..38`, strictly inside Little Manila `x < -192`) to `CITY_SURFACES` as a `kind: "square"` surface so it meets the south avenue sidewalk (`z = 7..11`) flush at `PLAZA_Y = 0.14`.
  - Raises `little-manila-plaza-capiz-luminaire` and `little-manila-mango-leaf-bandstand` in `src/game/city/street/meshyDecor.ts` from `y = 0` to `PLAZA_Y = 0.14` so both sit flush on the paving.
  - Adds `PLAZA_FURNITURE` to `FURNITURE` in `src/game/city/street/dressing.ts` (3 benches angled toward the bandstand producing 6 interactive sittable seats in `CITY_ALL_SEATS`, 4 planters, 2 flower boxes, 4 corner palms, all at `y = 0.14` using existing instanced `CityFurniture` meshes and low-tier LODs).
  - Adds 4 perimeter bronze pole solids (`PLAZA_POLE_BLOCKERS`) to `BASE_SOLIDS`, 4 overhead sagging festival strings with swaying capiz lanterns (`>= 3.5 m` clearance above paving), and rear-arc acoustic stage props (`PLAZA_STAGE_PROPS`).
  - Regenerates `src/game/city/buildings/infill.generated.ts` via `scripts/assets/gen-infill.ts` (4-line diff).
- **Streamed renderer** (`src/client/city/events/LittleManilaPlaza.tsx`, mounted in `src/client/city/CityScene.tsx`):
  - Culled outside 70 m on low tier (120 m high tier).
  - Merges terracotta border inlays, limestone promenade runner, forecourt diamond motif, octagonal heritage mosaic medallion under the bandstand, low west/east/south masonry curbs with jade/brass corner caps, and 4 bronze lantern poles into **1 batched mesh** (`MeshStandardMaterial`, `vertexColors: true`, `receiveShadow`).
  - Adds **2 instanced draw calls** for the perimeter wires and swaying capiz lanterns (brightness scaled by `day.neon`, motion respects `useReducedMotion`).
  - Adds **2 additive night glow pools** under the luminaire and bandstand (`visible={neon > 0.05}`, **0 extra real lights**).
  - Streams `band-drum.glb` and `band-stand.glb` from `public/models/park/` via `usePreloadNear` inside `Suspense` + `AssetSlot`, grounded with `fitOf(scene).floor`. The existing Uptown park `BandShell` music event is unchanged.
- **Docs**: Updates `docs/specs/2026-12-27-little-manila-plaza.md` and `src/client/city/README.md`.

Shots: room=city&quality=low&time=14:00&at=-204,13&cam=-204,2.6,10,-204,1.6,29 room=city&quality=low&time=14:00&at=-204,25&cam=-204,2.0,22.5,-204,1.8,30.5 room=city&quality=low&time=21:30&at=-208,16&cam=-212.5,2.4,13.5,-205,1.8,26

#### Verification

- Targeted unit tests passed (65/65): `littleManilaPlaza.test.ts`, `meshyDecor.test.ts`, `infill.test.ts`, `yards.test.ts`, `ground.test.ts`, `citySeats.test.ts`, `citySolids.test.ts`.
- Additional city tests passed (103/103): `dressing.test.ts`, `plan.test.ts`, `budget.test.ts`, `pr-shots.test.ts`, `src/client/city/street/meshyDecor.test.ts`.
- `npx prettier --check`, `npx eslint` on touched files, `npm run lint:deps` (0 violations), and `npx markdownlint-cli2` (0 issues) passed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1718-feat-little-manila-plaza-slice2/README.md)

## Screenshots

![room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29](room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29.jpg)

*room-city-quality-low-time-14-00-at-204-13-cam-204-2-6-10-204-1-6-29*

![room-city-quality-low-time-14-00-at-204-25-cam-204-2-0-22-5-204-1-8-30-5](room-city-quality-low-time-14-00-at-204-25-cam-204-2-0-22-5-204-1-8-30-5.jpg)

*room-city-quality-low-time-14-00-at-204-25-cam-204-2-0-22-5-204-1-8-30-5*

![room-city-quality-low-time-21-30-at-208-16-cam-212-5-2-4-13-5-205-1-8-26](room-city-quality-low-time-21-30-at-208-16-cam-212-5-2-4-13-5-205-1-8-26.jpg)

*room-city-quality-low-time-21-30-at-208-16-cam-212-5-2-4-13-5-205-1-8-26*
