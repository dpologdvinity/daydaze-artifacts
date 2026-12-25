# [#1380 feat(city): add textured street food carts and vans](https://github.com/dpologdvinity/daydaze/pull/1380)

https://github.com/dpologdvinity/daydaze/pull/1380

Merged 2026-12-24 20:54 UTC as `fc3f1d5`. [All weeks](../../../README.md)

Issues: [#1378](https://github.com/dpologdvinity/daydaze/issues/1378), [#1430](https://github.com/dpologdvinity/daydaze/issues/1430)

Previous: [#1457 feat(audio): add recorded transit and night market sounds](../../2026-W52/pr-1457-feat-audio-add-recorded-transit-and-nigh/README.md) | Next: [#1496 feat(minigames): add on-foot field games in Uptown Park](../../2026-W52/pr-1496-feat-minigames-add-on-foot-field-games-i/README.md)

## What this PR did

Closes [#1378](https://github.com/dpologdvinity/daydaze/issues/1378). Closes [#1430](https://github.com/dpologdvinity/daydaze/issues/1430).

- Add nine licensed Sketchfab street-food vendor models and four individual pavement menu boards at 38 decorative street and boardwalk locations. Replace the orderable downtown hot dog cart as well.
- Add red sidewalk stools, open ice coolers and two individual wooden produce-crate variants at 18 additional street positions.
- Add seven Sketchfab bakery/produce/food models, a four-dish Asian food pack from local assets, and six authored market tables. The displays, crates and food dishes occupy 30 additional vendor-side placements, with tabletop food positioned on the actual table surface.
- Preserve the existing food purchase mechanics and ice-cream route. Add newly sourced Freesound recordings for distance-faded grill ambience, espresso steam and popcorn pops via the shared sound effects bus. Replace the moving ice cream truck’s synthesized jingle with the owner-selected original recording from Freesound by morgantj (CC BY 4.0). Re-encode the other three street sounds from the owner-downloaded full-resolution originals. Add occasional vegetable chopping, alternated ice clinks and drink pouring, and checkout and packaging sounds for successful food purchases.
- Stream full source geometry and higher-resolution textures close to the player in High and Ultra graphics. Give complex food displays enough Performance-tier geometry and 512px textures to preserve recognizable ingredients, within the overall city budget. Use individually budgeted lighter distance models, preserving glass and translucent covers in shared atlases, and retain the existing Performance-tier city caps.
- Archive all 22 untouched model downloads and nine source audio recordings, license details and checksums on the [original-assets branch](https://github.com/dpologdvinity/daydaze/tree/original-assets/sketchfab). Keep the model import and optimization reproducible.

## Screenshots

![street-food-coffee](street-food-coffee.jpg)

*street-food-coffee*

![street-food-grill](street-food-grill.jpg)

*street-food-grill*

![street-food-hotdog-van](street-food-hotdog-van.jpg)

*street-food-hotdog-van*

![street-food-icecream-van](street-food-icecream-van.jpg)

*street-food-icecream-van*

![street-food-kokorec](street-food-kokorec.jpg)

*street-food-kokorec*

![street-food-vietnam](street-food-vietnam.jpg)

*street-food-vietnam*
