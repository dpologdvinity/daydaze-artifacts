Closes [#1418](https://github.com/dpologdvinity/daydaze/issues/1418)

#### Root cause
`surfaceStyle` in `src/game/city/plan.ts` raises city sidewalks, squares, boardwalk, sand, and lawns to `y = 0.14 m` (and roads to `y = 0.04 m`), while `PlayerController.tsx` positioned the rendered avatar group at `y = 0.00 m`, sinking the avatar's shoes into the pavement.

#### Summary
- Added `ROAD_HEIGHT`, `SIDEWALK_HEIGHT`, and pure `surfaceHeightAt(x, z)` in `src/game/city/ground.ts` matching `plan.ts`.
- Added unit tests in `src/game/city/ground.test.ts` verifying road, sidewalk, boardwalk, sand, and off-surface heights.
- Applied `cityLift` strictly to the rendered avatar group (`g.current.position.y += lift + cityLift`) in `src/client/world/PlayerController.tsx` when walking in the city without a seat/ride, leaving physics/camera/network coordinates untouched.

#### Verification
- `node --experimental-strip-types --test src/game/city/ground.test.ts`: 5/5 passed.
- `./node_modules/.bin/prettier --write`: passed (unchanged).
- `./node_modules/.bin/cspell --no-progress`: passed (0 issues).
- `./node_modules/.bin/eslint`: passed (0 errors; 1 pre-existing complexity warning in `PlayerController.tsx`).
- `gitleaks` pre-commit hook passed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1444-fix-feet-pavement-1418/README.md)