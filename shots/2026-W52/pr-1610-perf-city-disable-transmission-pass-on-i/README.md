# [#1610 perf(city): disable transmission pass on instanced city props](https://github.com/dpologdvinity/daydaze/pull/1610)

https://github.com/dpologdvinity/daydaze/pull/1610

Merged 2026-12-27 21:30 UTC as `36c4146`. [All weeks](../../../README.md)

Issues: [#1432](https://github.com/dpologdvinity/daydaze/issues/1432)

Previous: [#1603 feat(rooms): show event-night decor inside walk-in venues](../../2026-W52/pr-1603-feat-rooms-show-event-night-decor-inside/README.md) | Next: [#1614 feat(garden): display arranged bouquets in placed apartment vases](../../2026-W52/pr-1614-feat-garden-display-arranged-bouquets-in/README.md)

## What this PR did

Closes [#1432](https://github.com/dpologdvinity/daydaze/issues/1432)

Shots: street-food-vietnam

#### Root cause

Both `public/models/meshy/street/vietnam-drinks-cart.glb` and `public/models/meshy/street/vietnam-drinks-cart-lo.glb` ship material `PaletteMaterial002` with `KHR_materials_transmission` (`transmissionFactor: 1`, 52 tris).

Because Three.js runs a full-scene `transmissionRenderTarget` pass whenever any visible `MeshPhysicalMaterial` has `transmission > 0`, the Beachside vendor view (`?quality=low&room=city&time=12:00&at=261,276.8&cam=264,2.8,279,261,1.2,275`) rendered the entire opaque city scene **twice** per frame:

- **Before** (live Chromium, hooked `gl.renderBufferDirect` on `origin/main` `53447ad49`):
  - `gl.info.render`: **319 calls / 539,958 triangles** (370 calls / 631,908 tris on an earlier frame)
  - `rt=true` transmission pass: **213** `renderBufferDirect` calls / **270,711 triangles**
  - `rt=false` main pass: **243** `renderBufferDirect` calls (**171** with `count > 0`) / **274,807 triangles**
- **After** (same URL & Chromium, settled with `furniture=ready`, `architecture=ready`, `streetFood=ready`):
  - `gl.info.render`: **205 calls / 323,754 triangles** (`dataset.calls`: **202**, `dataset.triangles`: **323,069**)
  - `rt=true` transmission pass: **0 calls**
  - `anyTransmission`: `[]` (`PaletteMaterial002` renders with `transmission: 0`, `transparent: true`, `opacity: 0.3`, `depthWrite: false`)

This also explains why PR [#1380](https://github.com/dpologdvinity/daydaze/issues/1380) jumped from 313 to 366 calls after merging unrelated `main` changes: every additional opaque object in the city was drawn twice when `vietnam-drinks-cart-lo` was in view.

#### Changes

- `src/client/city/CityFurniture.tsx` (`collectParts`): disable `transmission` on cloned `MeshPhysicalMaterial` instances (`transmission = 0`, `transparent = true`, `opacity = Math.min(material.opacity, 0.3)`, `depthWrite = false`), matching the existing pattern in `src/client/rooms/amusementpark/InstancedModel.tsx:40`. The shipped GLB files remain unmodified.
- `src/client/city/streetFoodModels.test.ts`: regression test asserting `partsOf` converts transmissive glass to plain alpha blending without mutating the source material.
- `src/client/city/meshyFacadeProps.test.ts`: targeted check that `lowTierCost([261, 276.8], true, FACADE)` prices `meshy/street/vietnam-drinks-cart-lo` and stays within 250 draw calls / 600k triangles.

#### Note on static `lowTierCost()` accounting

`lowTierCost([261, 276.8], true, facadeStreetProps())` reports **165 calls / 207,458 triangles**. After removing the transmission pass, the remaining gap to the measured **202–205 calls / 323k triangles** comes from city layers omitted from `lowTierCost()` (`real-city` 10 chunks × 6 groups = 60 calls / 137k tris, `walk-in-shells` = 18 calls, `regulation-signs` = 2, `street-signs` = 2, `tree-pits` = 3, `curb-ramps` = 1, `city-outskirts` = 1, `city-ground` = 1, `player-doll` = 6), partially offset by frustum culling. Adding those layers unconditionally to `lowTierCost()` would require a separate budget re-baseline (Uptown already sits at 228 calls in the static model), so `src/game/city/budget.ts` is left unchanged in this PR.

#### Verification

- Targeted unit tests (`node --experimental-strip-types --import ./scripts/register-tsx.mjs --test src/game/city/budget.test.ts src/client/city/meshyFacadeProps.test.ts src/client/city/streetFoodModels.test.ts`): 35/35 pass
- Prettier & ESLint on touched files: clean
- `npm run lint:deps`: clean (1462 modules, 8519 dependencies)
- Visually inspected `street-food-vietnam` before and after in headless Chromium; glass display case remains clear and artwork is preserved.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1610-perf-beachside-draw-calls-1432/README.md)

## Screenshots

**street-food-vietnam**

| Before | After |
| --- | --- |
| <a href="street-food-vietnam-before.jpg"><img src="street-food-vietnam-before.jpg" width="320" alt="street-food-vietnam"></a> | <a href="street-food-vietnam.jpg"><img src="street-food-vietnam.jpg" width="320" alt="street-food-vietnam"></a> |
