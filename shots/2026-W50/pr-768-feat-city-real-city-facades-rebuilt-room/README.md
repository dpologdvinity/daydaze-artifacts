# [#768 feat(city): real city facades, rebuilt rooms and walk-in interiors](https://github.com/dpologdvinity/daydaze/pull/768)

https://github.com/dpologdvinity/daydaze/pull/768

Merged 2026-12-13 08:29 UTC as `b7ca984`. [All weeks](../../../README.md)

Issues: [#663](https://github.com/dpologdvinity/daydaze/issues/663), [#665](https://github.com/dpologdvinity/daydaze/issues/665), [#666](https://github.com/dpologdvinity/daydaze/issues/666), [#667](https://github.com/dpologdvinity/daydaze/issues/667), [#669](https://github.com/dpologdvinity/daydaze/issues/669), [#670](https://github.com/dpologdvinity/daydaze/issues/670), [#674](https://github.com/dpologdvinity/daydaze/issues/674)

Next: [#754 feat(debug): dose buttons, strain picker and clear in the debug panel](../../2026-W51/pr-754-feat-debug-dose-buttons-strain-picker-an/README.md)

## What this PR did

The real-city branch: the city made to read like a street view, every room rebuilt from real references and the food shops and clubs entered through real storefronts. Plans and handoff: `docs/plans/2026-12-10-real-city-handoff.md`, `docs/plans/2026-12-12-rooms-realism-plan.md`, `docs/plans/2026-12-12-room-references.md`.

- **City**: procedural NYC facades (`src/client/city/realFacade.ts`, `RealBuildings.tsx`) with venue names on the sign band, cornices, door trim, awnings, utility poles and wires, gas stations, worn lane paint, film grain, daylight HDRI fill; Meshy and CC0 street props; real trees and cars; the park rebuilt (mown lawn, banked pond, stone fountain, textured meadow horizon).
- **Dolls**: hair roots and 18 styles with sun-safe shading, fabric tiling by UV density, the fit rework, 60 fitted garments, 400 pedestrians dressed from the wardrobe.
- **Rooms**: 56 rooms rebuilt on shared helpers (`src/client/rooms/food/real/`, `food/wave3/`, `real/shop.ts`, `real/bar.ts`, `real/outdoor.ts`, `real/stands.ts`, `real/civic.ts`, `real/RoofSky.tsx`, `shared/seaWater.ts`, `shared/DaySky.tsx`): all 12 food rooms, 16 shops, 16 bars and clubs, 8 sport rooms, plaza, garden, farm, forest, the four water rooms, apartment, studio, hospital, jail and haunted house. Matte floors via `Floor`'s `matte` prop (the high tier always drew the mirror). Rooftops follow the city clock.
- **Walk-ins**: the seven food shops and six clubs are entered from the sidewalk through real doorways (`src/game/city/walkIns.ts`, `WalkInShells.tsx`, `WalkInInteriors.tsx`); their rooms mount inside the shells, seats move with them, windows read as glass, and the storefronts glow by the hour with light spilling onto the pavement.
- **Merge gate**: the El's girder detail is high-tier only, parked cars draw to 50 m and NPC dolls stay low-poly at any distance on the low tier (worst low-tier views 271k/283k, park gate 248k against its 270k guard); the real facades build within 192 m on the low tier (520 m above); `RealBuildings` sets the `data-architecture` readiness flags the screenshots and specs wait on; `realFacade.test.ts` builds every facade (coverage 96.2%); the morph pruner keeps still `tuck_*` keys.

Closes [#665](https://github.com/dpologdvinity/daydaze/issues/665), [#667](https://github.com/dpologdvinity/daydaze/issues/667), [#669](https://github.com/dpologdvinity/daydaze/issues/669), [#670](https://github.com/dpologdvinity/daydaze/issues/670). Refs [#663](https://github.com/dpologdvinity/daydaze/issues/663), [#666](https://github.com/dpologdvinity/daydaze/issues/666), [#674](https://github.com/dpologdvinity/daydaze/issues/674).

Every downloaded asset is in `docs/assets.md` and `src/game/credits.ts` (the credits test checks they match). Alcohol and 18+ venues stay behind `ADULT_OK`; Green Haze changed look only.

## Screenshots

![arcade-bar](arcade-bar.jpg)

*arcade-bar*

![back-room](back-room.jpg)

*back-room*

![city-day](city-day.jpg)

*city-day*

![doll-straight-jeans-boots-pose](doll-straight-jeans-boots-pose.jpg)

*doll-straight-jeans-boots-pose*

![doll-straight-jeans-boots](doll-straight-jeans-boots.jpg)

*doll-straight-jeans-boots*

![plaza](plaza.jpg)

*plaza*
