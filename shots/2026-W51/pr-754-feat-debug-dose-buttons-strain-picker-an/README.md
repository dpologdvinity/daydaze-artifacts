# [#754 feat(debug): dose buttons, strain picker and clear in the debug panel](https://github.com/dpologdvinity/daydaze/pull/754)

https://github.com/dpologdvinity/daydaze/pull/754

Merged 2026-12-15 03:10 UTC as `9dac42b`. [All weeks](../../../README.md)

Previous: [#768 feat(city): real city facades, rebuilt rooms and walk-in interiors](../../2026-W50/pr-768-feat-city-real-city-facades-rebuilt-room/README.md) | Next: [#750 feat(graphics): add height fog, light shafts, splashes, dust, and film camera](../../2026-W51/pr-750-feat-graphics-add-height-fog-light-shaft/README.md)

## What this PR did

With `?debug=1&adult=1` the debug panel gets a take button for every dose, a strain picker for the weed doses, and a clear-doses button (`clearDoses()` in `high.ts`), so effects can be tried in any room. Dev-only: the panel mounts only with `?debug=1`, and doses still go through `take()`'s tier check.

## Screenshots

![hud-city](hud-city.jpg)

*hud-city*
