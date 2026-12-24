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