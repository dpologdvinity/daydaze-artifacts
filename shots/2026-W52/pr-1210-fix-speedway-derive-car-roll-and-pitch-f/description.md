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