# [#810 feat(city): plan-box stand-ins beyond the low tier's facade radius](https://github.com/dpologdvinity/daydaze/pull/810)

https://github.com/dpologdvinity/daydaze/pull/810

Merged 2026-12-17 01:20 UTC as `4266eee`. [All weeks](../../../README.md)

Issues: [#666](https://github.com/dpologdvinity/daydaze/issues/666), [#797](https://github.com/dpologdvinity/daydaze/issues/797)

Previous: [#825 fix(camera): keep the city's wide shot on the player, not the plaza](../../2026-W51/pr-825-fix-camera-keep-the-city-s-wide-shot-on/README.md) | Next: [#869 fix(city): give each storefront bay its own shop interior photo](../../2026-W51/pr-869-fix-city-give-each-storefront-bay-its-ow/README.md)

## What this PR did

On the low tier real facades stop at 192 m (PR [#768](https://github.com/dpologdvinity/daydaze/issues/768)), and nothing stood in for the buildings past it, so any low-tier view whose nearby buildings are out of range drew a bare plain to a far skyline card. Every building beyond the radius now draws as its plan massing: the footprint extruded to its height, colored from its recipe's wall scan and tint with baked directional shading, and a 64x64 tiled window pattern on a single-texture `MeshBasicMaterial` that swaps to a lit-window tile after dark. Buildings are merged per 320 m sector (8 draw calls total, 6,040 triangles) so Three.js frustum-culls sectors outside the view and empty sectors hide completely. `RealBuildings` hides the chunks whose real facades are standing, in the same effect that builds them, so there is no pop. The high tier never creates it.

`lowTierCost` prices it (`parts.standIn`, `standInSectorCount(BUILDINGS)` draw calls, every building counted). Draw calls and triangles stay within the 250 draw-call and 300k triangle low-tier budget (229 draw calls and 252k triangles at the park gate, 147 calls and 151k at the beach).

Note on the issue's four `boardwalk-beach` shots: the camera in those frames was still at the spawn downtown. In still mode the default camera flies toward the player and a 10-frame shot never arrives from 280 m away, while the city plan had already streamed for the beach. With `view=full` the same position renders sand, boardwalk, sea and umbrellas. So the shot setup, not the beach, caused the brown plain; the stand-in is the fix for the far skyline the handoff listed. The camera snap is in PR [#825](https://github.com/dpologdvinity/daydaze/issues/825).

Closes [#797](https://github.com/dpologdvinity/daydaze/issues/797). Refs [#666](https://github.com/dpologdvinity/daydaze/issues/666).

## Screenshots

![city-day](city-day.jpg)

*city-day*
