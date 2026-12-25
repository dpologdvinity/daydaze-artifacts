# [#1470 feat(audio): play recorded footsteps by surface and footwear](https://github.com/dpologdvinity/daydaze/pull/1470)

https://github.com/dpologdvinity/daydaze/pull/1470

Merged 2026-12-25 08:10 UTC as `f1473c8`. [All weeks](../../../README.md)

Issues: [#1390](https://github.com/dpologdvinity/daydaze/issues/1390), [#1460](https://github.com/dpologdvinity/daydaze/issues/1460)

Previous: [#1458 feat(city): add a red food truck and pani puri cart](../../2026-W52/pr-1458-feat-city-add-a-red-food-truck-and-pani/README.md) | Next: [#1400 feat(game): add boxing venue, combat rules and source assets](../../2026-W52/pr-1400-feat-game-add-boxing-venue-combat-rules/README.md)

## What this PR did

Closes [#1460](https://github.com/dpologdvinity/daydaze/issues/1460). Part of [#1390](https://github.com/dpologdvinity/daydaze/issues/1390). Replace the previous footstep playback with twenty recorded cues (two per material, including heel clicks on hard floors). Use the current room or walk-in venue and city ground material. Alternating recordings and pitch reduce repetition. Preload after the first audio gesture, with an MP3 fallback for every Ogg. Newly downloaded original archives are preserved in `original-assets` at `74a63062c`; the other original recordings were already archived under `audio/city`.

## Screenshots

![city-day](city-day.jpg)

*city-day*
