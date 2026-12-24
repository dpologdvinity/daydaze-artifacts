# [#1466 fix(city): preserve driving position through page reload](https://github.com/dpologdvinity/daydaze/pull/1466)

https://github.com/dpologdvinity/daydaze/pull/1466

Merged 2026-12-24 02:31 UTC as `850265b`. [All weeks](../../../README.md)

Issues: [#1398](https://github.com/dpologdvinity/daydaze/issues/1398)

Previous: [#1443 fix(driving): detect glancing vehicle contacts continuously](../../2026-W52/pr-1443-fix-driving-detect-glancing-vehicle-cont/README.md) | Next: [#1444 fix(avatar): keep feet visible on the city pavement](../../2026-W52/pr-1444-fix-avatar-keep-feet-visible-on-the-city/README.md)

## What this PR did

Closes [#1398](https://github.com/dpologdvinity/daydaze/issues/1398)

#### Summary
- Added pure helpers in `src/game/city/carCheckpoint.ts`:
  - `shouldSaveCarCheckpoint(last, next, elapsedMs)`: throttles periodic driving saves (`CHECKPOINT_INTERVAL_MS = 2000`) and skips invalid/stationary updates; triggers on movement (`>= 1.5 m`), turn (`>= 0.15 rad`), fuel, or damage deltas (`>= 0.02`).
  - `courierResumeSpawn(car, area, fallback)`: validates saved car state and clamps the exit point safely into `CITY_AREA` when resuming a timed courier contract.
- Added unit tests in `src/game/city/carCheckpoint.test.ts` (**4/4 passed**).
- Wired throttled driving checkpoints + `pagehide` / `beforeunload` / `visibilitychange` flush in `src/client/city/PlayerCar.tsx` (no per-frame writes).
- Wired `courierResumeSpawn` on initial mount in `src/client/App.tsx` when resuming an active courier run in the city (without overriding explicit `?at=` links, jail, or normal room spawns).

#### Verification
- `node --experimental-strip-types --test src/game/city/carCheckpoint.test.ts`: 4/4 passed.
- `./node_modules/.bin/prettier --write`: passed.
- `./node_modules/.bin/cspell --no-progress`: passed (0 issues).
- `./node_modules/.bin/eslint`: passed (0 errors; 2 pre-existing complexity warnings).
- `gitleaks` pre-commit hook passed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1466-fix-driving-checkpoint-1398/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
