# [#1007 feat(art): add Meshy decor to East District streets (market street, plaza, gate, roofline)](https://github.com/dpologdvinity/daydaze/pull/1007)

https://github.com/dpologdvinity/daydaze/pull/1007

Merged 2026-12-20 14:55 UTC as `72c8032`. [All weeks](../../../README.md)

Issues: [#901](https://github.com/dpologdvinity/daydaze/issues/901), [#902](https://github.com/dpologdvinity/daydaze/issues/902), [#908](https://github.com/dpologdvinity/daydaze/issues/908), [#910](https://github.com/dpologdvinity/daydaze/issues/910)

Previous: [#1004 feat(art): add Meshy decor to Little Manila venues (Kamayan Hall, Halo-Halo Haus, Purple Pandesal)](../../2026-W51/pr-1004-feat-art-add-meshy-decor-to-little-manil/README.md) | Next: [#1010 feat(art): add Meshy decor to skyline A (Arcade Square, Glass Tower, Museum, Exchange Block)](../../2026-W51/pr-1010-feat-art-add-meshy-decor-to-skyline-a-ar/README.md)

## What this PR did

Dress the East District's streets with archived Meshy models (zero credits), one commit per venue. `src/game/city/meshyDecor.ts` places them and `src/client/city/MeshyDecor.tsx` draws them only near the player (60/80/140 m on the low tier, up to 320 m for the roof finial), each in its own `AssetSlot`, so a model that fails to load leaves the street as it was. File-to-archive mapping and sha256 sums: `art/east-district/README.md`. Every model is registered in `MESHY_PROPS`.

| Venue | Piece | Variant | Where | Tris / draws |
| --- | --- | --- | --- | --- |
| [#901](https://github.com/dpologdvinity/daydaze/issues/901) Little Manila market street | Capiz at Dawn canopy | creative | Carinderia Lola Ising front, foot on the cornice line above its sign (4.15 m), native 3 m wide | 8,170 / 2 |
| [#901](https://github.com/dpologdvinity/daydaze/issues/901) | Mango Street Awning | creative | Point and Eat Kitchen front over its south window, wall edge at the sign's foot, 3 m wide, lowest edge 2.0 m | 7,822 / 2 |
| [#908](https://github.com/dpologdvinity/daydaze/issues/908) East District gate | Reef Moon Gate | creative (built from the `geometry/` repaired-opening source: 1.4 m clear at the foot, 2 m at shoulder height) | Night market lane mouth (x 308.8, z 53) between the lantern poles, 1.12x | 9,500 / 1 |
| [#910](https://github.com/dpologdvinity/daydaze/issues/910) East District roofline | Jade Evening Tower finial | creative | Jade Tea House roof (22 m), 1.8x (7.2 m), clear of its AC, dish and water tank | 7,260 / 2 |
| [#902](https://github.com/dpologdvinity/daydaze/issues/902) Little Manila plaza | | | **Skipped**: Little Manila has no plaza, gathering area or performance nook on main. Issue left `status: to do` with a comment. | |

Notes:
- The issue's "corner storefront" and "stall bay" have no exact anchor on main. I used the food street's open-front stall (the carinderia) and its first shop (the Turo-Turo); the pieces hang overhead, so no blockers and the sidewalk is untouched.
- The gate is the only piece with a foot: two pillar blockers (inner edge exactly the model's 0.70 m opening at the foot, outer edge a hand inside the 2.24 m shoulder reach), kept in the same layout constant as the model. `layout.ts` folds them into the walk rules; the walk tests use the real `stepInArea`/`isBlocked` walker and pass a body at the axis and 0.3 m either side, and the lane round both pillars. `Footings` stands in while the GLB loads or fails.
- Shared code touched: `Prop.tsx` gets an optional `glow` (self-light by its own base color, used for the gate at night, 0.2); `layout.ts` adds `DECOR_BLOCKERS` to `BASE_SOLIDS`.
- `qa_glb.mjs` fails the canopy and the gate on its 8,000-triangle prop limit, a heuristic: each is drawn once, near the player, well inside the 300k-triangle budget.

Closes [#901](https://github.com/dpologdvinity/daydaze/issues/901)
Closes [#908](https://github.com/dpologdvinity/daydaze/issues/908)
Closes [#910](https://github.com/dpologdvinity/daydaze/issues/910)
Refs [#902](https://github.com/dpologdvinity/daydaze/issues/902) (skipped, see above)

## Screenshots

![east-district-finial-far](east-district-finial-far.jpg)

*east-district-finial-far*

![east-district-finial](east-district-finial.jpg)

*east-district-finial*

![little-manila-market-sidewalk](little-manila-market-sidewalk.jpg)

*little-manila-market-sidewalk*

![little-manila-market-street](little-manila-market-street.jpg)

*little-manila-market-street*

![night-market-gate-sidewalk](night-market-gate-sidewalk.jpg)

*night-market-gate-sidewalk*

![night-market-gate](night-market-gate.jpg)

*night-market-gate*
