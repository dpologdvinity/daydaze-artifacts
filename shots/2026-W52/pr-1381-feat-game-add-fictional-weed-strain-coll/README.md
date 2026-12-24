# [#1381 feat(game): add fictional weed strain collection](https://github.com/dpologdvinity/daydaze/pull/1381)

https://github.com/dpologdvinity/daydaze/pull/1381

Merged 2026-12-23 21:52 UTC as `d25d307`. [All weeks](../../../README.md)

Issues: [#279](https://github.com/dpologdvinity/daydaze/issues/279)

Previous: [#1389 feat(city): add timed smuggling courier contracts](../../2026-W52/pr-1389-feat-city-add-timed-smuggling-courier-co/README.md) | Next: [#1379 fix(avatar): retain original Miccall hair textures](../../2026-W52/pr-1379-fix-avatar-retain-original-miccall-hair/README.md)

## What this PR did

Closes [#279](https://github.com/dpologdvinity/daydaze/issues/279). Adds four fictional named varieties based on the existing hybrid, sativa, indica and hemp styles, with small gameplay effect differences. Green Haze and the daily street dealer stock sell the varieties through the existing pouch. A purchase discovers its entry, which persists after use and reload and is hidden behind the existing 18+ gate. Same-player discoveries survive competing tab/device writes and a cloud restore following an interrupted upload. On account switches only discoveries made during the fetch are added to the account’s collection. Shop interactions respect daily service hours, and home-grown base strains remain distinct from the four collectible varieties.

At the owner's request, the dispensary now has three downloaded CC-BY Sketchfab stock models (plant, bud and pre-rolls), instanced on its grow wall and in the glass case. All source triangles and texture pixels are retained at every quality tier. Original source archives are in [original-assets/green-haze](https://github.com/dpologdvinity/daydaze/tree/original-assets/green-haze).

Successful purchases, first discoveries, gifts and use play six new CC0 or CC-BY Freesound recordings through the SFX bus. The game prefers the owner-downloaded original WAV and MP3 masters, with the high-quality source Ogg previews as a fallback. All original downloaded bytes and licenses are archived in original-assets/green-haze/audio; SHA-256 hashes match the supplied originals. The spec covers the catalog, effects, stock, persistence and model conversion.

## Screenshots

![city-day](city-day.jpg)

*city-day*

![city-night](city-night.jpg)

*city-night*

![city-walk-in-karaoke](city-walk-in-karaoke.jpg)

*city-walk-in-karaoke*

![friends-panel](friends-panel.jpg)

*friends-panel*

![green-haze-stock](green-haze-stock.jpg)

*green-haze-stock*

![weed-shop-panel](weed-shop-panel.jpg)

*weed-shop-panel*
