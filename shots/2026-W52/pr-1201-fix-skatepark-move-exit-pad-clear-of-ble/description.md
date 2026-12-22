Closes [#998](https://github.com/dpologdvinity/daydaze/issues/998)

Moved `EXIT` in `src/game/skatepark.ts` from `[0, 8.6]` to `[6.2, 8.6]` so walking from spawn `[0, 5.6]` reaches the exit pad without hitting the bleachers' back rows.

Removed the `VIA` workaround from `src/game/trophyDisplays.test.ts`.

Verification:
- `node --experimental-strip-types --test src/game/trophyDisplays.test.ts` (17/17 pass)

#### Summary by Sourcery

Move the skatepark exit clear of the bleachers and verify the exit route from spawn.

Bug Fixes:
- Move the skatepark exit to [6.2, 8.6] so the spawn-to-exit route avoids the bleachers.

Tests:
- Remove the skatepark-specific VIA workaround and test portal reachability directly from each room's spawn.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1201-fix-skatepark-exit/README.md)