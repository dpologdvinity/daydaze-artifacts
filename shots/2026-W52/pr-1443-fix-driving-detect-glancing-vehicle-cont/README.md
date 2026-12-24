# [#1443 fix(driving): detect glancing vehicle contacts continuously](https://github.com/dpologdvinity/daydaze/pull/1443)

https://github.com/dpologdvinity/daydaze/pull/1443

Merged 2026-12-24 02:20 UTC as `748a7a8`. [All weeks](../../../README.md)

Issues: [#1403](https://github.com/dpologdvinity/daydaze/issues/1403)

Previous: [#1439 fix(ui): prevent farm seed picker and garden bed grid overflowing panel](../../2026-W52/pr-1439-fix-ui-prevent-farm-seed-picker-and-gard/README.md) | Next: [#1466 fix(city): preserve driving position through page reload](../../2026-W52/pr-1466-fix-city-preserve-driving-position-throu/README.md)

## What this PR did

Closes [#1403](https://github.com/dpologdvinity/daydaze/issues/1403)

Replaces fixed substep sampling for disjoint parked-car contacts with continuous conservative advancement across both translation and yaw, eliminating missed shallow diagonal corner grazes between sampled poses while preserving legacy-overlap escape behavior and arcade driving feel.

##### Changes
- `src/game/driving/crash.ts`: add zero-allocation `boxDistance(a, b, normal?)` (exact Euclidean OBB-vs-OBB distance and outward normal from `a` toward `b`) and `sweepBoxHits(from, dx, dz, yawDelta, obstacle, normal?)` (conservative advancement projected onto the separating normal, checking separating velocity before `CONTACT_EPS` so reversing off a touching bumper works cleanly).
- `src/game/city/drive.ts`: use `sweepBoxHits` in `parkedMoveFits` when starting disjoint; keep the existing bounded-substep escape check when starting inside a legacy saved overlap.
- `src/game/driving/crash.test.ts`, `src/game/city/drive.test.ts`: cover exact distance/normal, rotational corner clips with disjoint endpoints, parallel near misses, shallow diagonal corner grazes between old substeps, and clean 2 cm near misses.

##### Verification
- `prettier --write` clean on all 4 touched files
- `ESLINT_NO_TYPES=1 eslint` 0 errors / 0 warnings on all 4 touched files
- `node --experimental-strip-types --test src/game/driving/crash.test.ts src/game/city/drive.test.ts`: 30/30 passed

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1443-fix-continuous-car-collision-1403/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
