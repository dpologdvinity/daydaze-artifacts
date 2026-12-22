Closes [#934](https://github.com/dpologdvinity/daydaze/issues/934)

Skipped street furniture slots in `src/game/city/dressing.ts` and street tree rows in `src/game/city/layout.ts` when they sit in the corridor directly in front of a building door.

Removed `arts-2`, `arts-11`, and `food-drive-in-skate-diner` from `KNOWN_BLOCKED` in `src/game/city/spots.test.ts` (leaving `food-bistro-rue` for [#1044](https://github.com/dpologdvinity/daydaze/issues/1044)).

Verification:
- `node --experimental-strip-types --test src/game/city/spots.test.ts` (10/10 pass)

#### Summary by Sourcery

Keep building entrances clear by skipping street furniture and tree placements in front of doors.

Bug Fixes:
- Keep street furniture and street trees out of the corridor directly in front of building doors.

Tests:
- Update blocked-door test cases to reflect doors now cleared of furniture and trees, retaining the known street-pole exception.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1202-fix-door-clearance/README.md)