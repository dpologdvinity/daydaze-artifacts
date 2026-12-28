Closes [#766](https://github.com/dpologdvinity/daydaze/issues/766)

Shots: city-day

Replace `public/models/street/trashcan.glb` (previously Poly Haven `metal_trash_can` decimated to 249 tris) with Quaternius's CC0 **Trashcan** (`polypizza:XSwahu252t`, 739 tris, 2 materials, normalized to 0.95 m tall).

- Single instanced mesh keeps `CityFurniture.tsx` at 1 draw call.
- Updated `art/street/build_street.py`, `src/game/city/budget.ts`, `src/game/city/solidDimensions.ts` (+ test), `src/game/city/traffic/carRoute.test.ts`, `src/game/core/credits.ts`, and `docs/assets.md`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1690-feat-trashcan-quaternius/README.md)