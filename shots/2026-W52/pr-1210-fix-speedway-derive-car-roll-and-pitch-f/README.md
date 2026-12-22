# [#1210 fix(speedway): derive car roll and pitch from full bankHeight gradient](https://github.com/dpologdvinity/daydaze/pull/1210)

https://github.com/dpologdvinity/daydaze/pull/1210

Merged 2026-12-22 05:45 UTC as `cc65f83`. [All weeks](../../../README.md)

Issues: [#1013](https://github.com/dpologdvinity/daydaze/issues/1013)

Previous: [#1227 fix(client): prevent DressingStudio data-studio from staying stuck on loading](../../2026-W52/pr-1227-fix-client-prevent-dressingstudio-data-s/README.md) | Next: [#1221 test(art): self-check refit\_hair thin and in\_boxes, tidy option notes](../../2026-W52/pr-1221-test-art-self-check-refit-hair-thin-and/README.md)

## What this PR did

Closes [#1013](https://github.com/dpologdvinity/daydaze/issues/1013)

Derived both `bankRoll` and `bankPitch` from the full `bankHeight` gradient (including the easing ramp `50 < |x| < 75`) in `src/game/speedway/track.ts`, and applied `-bankPitch` to `group.rotation.x` in `src/client/rooms/Speedway.tsx`.

Tightened `src/game/speedway/track.test.ts` to check the exact expected bank angle, pitch on the easing ramp, and unbanked tracks in a turn region.

Verification:
- `node --experimental-strip-types --test src/game/speedway/track.test.ts` (16/16 pass)

#### Summary by Sourcery

Correct how speedway cars follow the track’s banking.

Bug Fixes:
- Align speedway car roll and pitch with the banked road, including across the banking easing ramp.

Tests:
- Strengthen speedway track tests to verify expected bank roll, pitch on the easing ramp, and level behavior on unbanked tracks.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1210-fix-speedway-bank-roll/README.md)

## Screenshots

**speedway-trophy**

| Before | After |
| --- | --- |
| <a href="speedway-trophy-before.jpg"><img src="speedway-trophy-before.jpg" width="320" alt="speedway-trophy"></a> | <a href="speedway-trophy.jpg"><img src="speedway-trophy.jpg" width="320" alt="speedway-trophy"></a> |
