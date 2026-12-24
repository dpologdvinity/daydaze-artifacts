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