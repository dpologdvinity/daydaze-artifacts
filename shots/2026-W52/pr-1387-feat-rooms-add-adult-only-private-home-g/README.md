# [#1387 feat(rooms): add adult-only private home grow hobby](https://github.com/dpologdvinity/daydaze/pull/1387)

https://github.com/dpologdvinity/daydaze/pull/1387

Merged 2026-12-23 18:02 UTC as `981c45b`. [All weeks](../../../README.md)

Issues: [#280](https://github.com/dpologdvinity/daydaze/issues/280)

Previous: [#1382 feat(fishing): add species journal and rare catches](../../2026-W52/pr-1382-feat-fishing-add-species-journal-and-rar/README.md) | Next: [#1385 feat(city): pedestrians keep daily schedules](../../2026-W52/pr-1385-feat-city-pedestrians-keep-daily-schedul/README.md)

## What this PR did

Adds the owner-approved private apartment grow hobby for the adult development tier. The player can plant, water, wait, recover a wilted plant and harvest the chosen strain into the pouch. Seed costs and harvests update save state atomically.

The station uses licensed young and mature Sketchfab plants. The young model keeps 3,440 original triangles. The mature model uses a compact 12,508-triangle variant and the full 40,780-triangle variant with 2K textures on Balanced, Realistic and close to the camera on Performance. The original archives and licenses are in [original-assets/home-grow](https://github.com/dpologdvinity/daydaze/tree/original-assets/home-grow).

Adds three fresh CC0 recorded soil, watering and foliage-cutting sounds through the shared farm chore actions. The original lossless WAVs, model archives, licenses and checksums are on the original-assets branch; the game uses stereo Opus files.

Closes [#280](https://github.com/dpologdvinity/daydaze/issues/280)

## Screenshots

![apartment-grow-close](apartment-grow-close.jpg)

*apartment-grow-close*

![apartment-grow-high](apartment-grow-high.jpg)

*apartment-grow-high*

![apartment-grow](apartment-grow.jpg)

*apartment-grow*

**apartment**

| Before | After |
| --- | --- |
| <a href="apartment-before.jpg"><img src="apartment-before.jpg" width="320" alt="apartment"></a> | <a href="apartment.jpg"><img src="apartment.jpg" width="320" alt="apartment"></a> |

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**weed-shop-panel**

| Before | After |
| --- | --- |
| <a href="weed-shop-panel-before.jpg"><img src="weed-shop-panel-before.jpg" width="320" alt="weed-shop-panel"></a> | <a href="weed-shop-panel.jpg"><img src="weed-shop-panel.jpg" width="320" alt="weed-shop-panel"></a> |
