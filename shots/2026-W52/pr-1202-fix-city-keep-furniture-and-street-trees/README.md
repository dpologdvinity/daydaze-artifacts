# [#1202 fix(city): keep furniture and street trees clear of doors](https://github.com/dpologdvinity/daydaze/pull/1202)

https://github.com/dpologdvinity/daydaze/pull/1202

Merged 2026-12-22 04:55 UTC as `3b4e95e`. [All weeks](../../../README.md)

Issues: [#934](https://github.com/dpologdvinity/daydaze/issues/934)

Previous: [#1191 fix(avatar): keep black hair's own hue instead of lifting it to brown](../../2026-W52/pr-1191-fix-avatar-keep-black-hair-s-own-hue-ins/README.md) | Next: [#1192 feat(avatar): more eyeliner, lash, lip, cheek, brow and skin tone choices](../../2026-W52/pr-1192-feat-avatar-more-eyeliner-lash-lip-cheek/README.md)

## What this PR did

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

## Screenshots

**spot-aquarium**

| Before | After |
| --- | --- |
| <a href="spot-aquarium-before.jpg"><img src="spot-aquarium-before.jpg" width="320" alt="spot-aquarium"></a> | <a href="spot-aquarium.jpg"><img src="spot-aquarium.jpg" width="320" alt="spot-aquarium"></a> |

**spot-arcade-square**

| Before | After |
| --- | --- |
| <a href="spot-arcade-square-before.jpg"><img src="spot-arcade-square-before.jpg" width="320" alt="spot-arcade-square"></a> | <a href="spot-arcade-square.jpg"><img src="spot-arcade-square.jpg" width="320" alt="spot-arcade-square"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |

**spot-pulse**

| Before | After |
| --- | --- |
| <a href="spot-pulse-before.jpg"><img src="spot-pulse-before.jpg" width="320" alt="spot-pulse"></a> | <a href="spot-pulse.jpg"><img src="spot-pulse.jpg" width="320" alt="spot-pulse"></a> |

**spot-velvet-room**

| Before | After |
| --- | --- |
| <a href="spot-velvet-room-before.jpg"><img src="spot-velvet-room-before.jpg" width="320" alt="spot-velvet-room"></a> | <a href="spot-velvet-room.jpg"><img src="spot-velvet-room.jpg" width="320" alt="spot-velvet-room"></a> |
