# [#1458 feat(city): add a red food truck and pani puri cart](https://github.com/dpologdvinity/daydaze/pull/1458)

https://github.com/dpologdvinity/daydaze/pull/1458

Merged 2026-12-25 07:33 UTC as `b876418`. [All weeks](../../../README.md)

Issues: [#1415](https://github.com/dpologdvinity/daydaze/issues/1415)

Previous: [#1476 feat(audio): play recorded room and vehicle door sounds](../../2026-W52/pr-1476-feat-audio-play-recorded-room-and-vehicl/README.md) | Next: [#1470 feat(audio): play recorded footsteps by surface and footwear](../../2026-W52/pr-1470-feat-audio-play-recorded-footsteps-by-su/README.md)

## What this PR did

Closes [#1415](https://github.com/dpologdvinity/daydaze/issues/1415). Also contributes individual food models to issue [#1413](https://github.com/dpologdvinity/daydaze/issues/1413). The prerequisite [#1380](https://github.com/dpologdvinity/daydaze/issues/1380) has merged, and this PR now targets `main`.

- Replace one remaining generic food truck with the owner's downloaded red Sketchfab food truck. Add two pani puri tricycles on clear sidewalk locations.
- Stream close models with the source material factors and textures. The truck's distance model preserves its layered body panels while simplifying smaller mesh details and combining compatible materials. The tricycle retains its food containers, frame and wheel spokes at a reduced triangle count.
- Extract five source sushi plates for two sidewalk displays, with close and distance models. Archive the complete original Sushi & Ramen Booth GLB separately (a18eb2fb).
- Use the new street-food recordings for local cooking and water-pouring sounds.
- Record attribution in the asset ledger and in-game credits, and archive the original GLB and ZIP with SHA-256 manifests on `original-assets` (204fd4404).

## Screenshots

![city-day](city-day.jpg)

*city-day*

![street-food-panipuri-high](street-food-panipuri-high.jpg)

*street-food-panipuri-high*

![street-food-panipuri](street-food-panipuri.jpg)

*street-food-panipuri*

![street-food-sushi](street-food-sushi.jpg)

*street-food-sushi*

![street-food-truck-high](street-food-truck-high.jpg)

*street-food-truck-high*

![street-food-truck](street-food-truck.jpg)

*street-food-truck*
