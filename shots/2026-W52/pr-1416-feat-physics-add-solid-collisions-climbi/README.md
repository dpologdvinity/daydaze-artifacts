# [#1416 feat(physics): add solid collisions, climbing, multi-tier cars, and auto-sit](https://github.com/dpologdvinity/daydaze/pull/1416)

https://github.com/dpologdvinity/daydaze/pull/1416

Merged 2026-12-24 08:05 UTC as `a751f03`. [All weeks](../../../README.md)

Issues: [#765](https://github.com/dpologdvinity/daydaze/issues/765)

Previous: [#1454 fix(net): version account progress responses across endpoint writes](../../2026-W52/pr-1454-fix-net-version-account-progress-respons/README.md) | Next: [#1445 feat(audio): play recorded vehicle impact and scrape sounds](../../2026-W52/pr-1445-feat-audio-play-recorded-vehicle-impact/README.md)

## What this PR did

Closes [#765](https://github.com/dpologdvinity/daydaze/issues/765)

Implements the design in `docs/specs/2026-12-23-solid-physics-design.md` (plan in `docs/plans/2026-12-23-solid-physics-plan.md`), Tasks 1–9:

##### Summary
- **Pure 3D solid solver** (`src/game/solids.ts`, `src/game/walker.ts`): 8 m WeakMap-cached spatial grid, zero-allocation circle vs OBB/cylinder/polygon MTV push-out, `supportAt`, `climbTarget`, `autoSitCandidate`, `unstickFromSolids`, and `stepWalker3D` (gravity, knee-high `<= 0.50 m` auto step-up, waist-high `0.50–1.50 m` jump/climb, `> 1.50 m` solid wall, `STEP_DOWN_SNAP = 0.20`, `SEAT_EXIT_GRACE = 0.65`, subdivided anti-tunneling steps).
- **Measured GLB bounds & ground heights** (`scripts/measure-solid-bounds.mjs`, `src/game/city/solidDimensions.ts`, `src/game/city/ground.ts`, `src/game/city/furniture.ts`): dequantized/meshopt-decoded bounds for all 60 `FURNITURE_KINDS` and 10 vehicle bodies; `groundHeightAt` (`0.14 m` sidewalk/boardwalk, `0.04 m` road, `0 m` open ground); `FURNITURE_RANGE.bicycle` promoted to Low tier (`[22, 50]` using `bicycle-lo.glb`).
- **City solids & parked/traffic car OBBs** (`src/game/city/carSolids.ts`, `src/game/city/citySolids.ts`, `src/game/city/carRoute.ts`, `src/client/city/carSolidStore.ts`, `src/client/city/Traffic.tsx`): multi-tier hood/cabin/trunk car colliders, untouched `CITY_AREA.blockers`, `FURNITURE` + `CLUTTER` + ground `STREET_FURNITURE` (filtering elevated/wall props & arch centers, offsetting `hedge.glb`), slow/halted traffic (`|speed| < MIN_HIT_SPEED = 0.5 m/s`) blocking + support carry/knock-off (`stepSupportMotion`).
- **Client verticality, climbing & auto-sit** (`src/client/world/PlayerController.tsx`, `src/client/world/Seats.tsx`, `src/game/city/citySeats.ts`, `src/game/seats.ts`, `src/game/seatMove.ts`, `src/game/home/decor.ts`): `Space` (city) + `JUMP_CODES` (`KeyQ`/`Slash`, matching unmerged PR [#1356](https://github.com/dpologdvinity/daydaze/issues/1356)); visual curb/step damping; front-side auto-sit/auto-lie on city benches, chaises, picnic tables, and apartment furniture (ground `BLANKET_SEATS` stay walkable; backrests remain solid; `fromY` prevents 14 cm sidewalk drop); `placeSeq` teleport reset; `data-player-y`, `data-grounded`, `data-support`, `data-climbing` canvas attributes.
- **Driving parity** (`src/game/city/drive.ts`): reuses `carObb` for `PARKED_CARS` collision (with escape handling for `HOME_PARKING` overlapping curb hatch).

##### Follow-ups (out of scope for this PR)
- Task 10: server-validated online `y` sync (`src/net/` + `server/`).
- Non-apartment standalone room and walk-in venue furniture heights.
- Pre-existing city-data overlaps discovered by audit: `clutter-279-newsbox` at `[36.02, -247.10]` (`gallery` doorway exit) and curb `hatch` at `[14.8, 5.8]` overlapping `HOME_PARKING.at` (`[14, 5.4]`).
- Downloaded CC0 physics sounds are staged in `~/Downloads/daydaze/` for a separate audio PR.

##### Verification
- Targeted unit tests: 126/126 passed + `solids.test.ts` 18/18 re-run after final lint edit.
- Direct ESLint on all 34 added/modified files: **0 errors** (6 pre-existing complexity warnings).
- Direct Prettier check, `cspell`, `gitleaks`, and `cspell-words` passed.
- Watch CI `perf:budget` (city solid modules imported via `PlayerController.tsx`, `Seats.tsx`, and `drive.ts`) and check `bench.glb`/`boardbench.glb` backrest facing in PR screenshots.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1416-feat-solid-physics/README.md)

## Screenshots

**apartment-photos**

| Before | After |
| --- | --- |
| <a href="apartment-photos-before.jpg"><img src="apartment-photos-before.jpg" width="320" alt="apartment-photos"></a> | <a href="apartment-photos.jpg"><img src="apartment-photos.jpg" width="320" alt="apartment-photos"></a> |

![apartment](apartment.jpg)

*apartment*

![city-day](city-day.jpg)

*city-day*

![spot-patisserie](spot-patisserie.jpg)

*spot-patisserie*

![spot-pulse](spot-pulse.jpg)

*spot-pulse*

**spot-velvet-room**

| Before | After |
| --- | --- |
| <a href="spot-velvet-room-before.jpg"><img src="spot-velvet-room-before.jpg" width="320" alt="spot-velvet-room"></a> | <a href="spot-velvet-room.jpg"><img src="spot-velvet-room.jpg" width="320" alt="spot-velvet-room"></a> |
