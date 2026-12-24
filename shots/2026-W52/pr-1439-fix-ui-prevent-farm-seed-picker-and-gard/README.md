# [#1439 fix(ui): prevent farm seed picker and garden bed grid overflowing panel](https://github.com/dpologdvinity/daydaze/pull/1439)

https://github.com/dpologdvinity/daydaze/pull/1439

Merged 2026-12-24 02:18 UTC as `db203e9`. [All weeks](../../../README.md)

Issues: [#1428](https://github.com/dpologdvinity/daydaze/issues/1428)

Previous: [#1467 fix(city): preserve fruit stand detail at distance](../../2026-W52/pr-1467-fix-city-preserve-fruit-stand-detail-at/README.md) | Next: [#1443 fix(driving): detect glancing vehicle contacts continuously](../../2026-W52/pr-1443-fix-driving-detect-glancing-vehicle-cont/README.md)

## What this PR did

Closes [#1428](https://github.com/dpologdvinity/daydaze/issues/1428)

#### Summary
- **`src/client/rooms/farm/FarmPanel.tsx`**:
  - Wrapped `.farm-tabs` and `.seed-selector` with `flexWrap: "wrap"` so tabs and seed buttons stay inside the 320px `.room-game-panel`.
  - Changed `.plots-grid` from `repeat(3, 1fr)` to `repeat(2, minmax(0, 1fr))` and added `minWidth: 0` on `.farm-plot-card`.
- **`src/client/rooms/garden/GardenPanel.tsx`**:
  - Changed `.plots-grid` from `repeat(4, 1fr)` to `repeat(2, minmax(0, 1fr))` and added `minWidth: 0` on `.garden-plot-card` so beds 4 and 8 no longer clip at the panel edge (per owner comment on [#1428](https://github.com/dpologdvinity/daydaze/issues/1428)).

#### Verification
- `./node_modules/.bin/prettier --write` passed.
- `./node_modules/.bin/cspell --no-progress` passed (0 issues).
- `./node_modules/.bin/eslint` passed (0 errors).
- `gitleaks` pre-commit hook passed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1439-fix-farm-seed-overflow-1428/README.md)

## Screenshots

**farm**

| Before | After |
| --- | --- |
| <a href="farm-before.jpg"><img src="farm-before.jpg" width="320" alt="farm"></a> | <a href="farm.jpg"><img src="farm.jpg" width="320" alt="farm"></a> |

**garden**

| Before | After |
| --- | --- |
| <a href="garden-before.jpg"><img src="garden-before.jpg" width="320" alt="garden"></a> | <a href="garden.jpg"><img src="garden.jpg" width="320" alt="garden"></a> |
