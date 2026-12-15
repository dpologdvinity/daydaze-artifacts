# [#808 fix(city): draw cars' full bodies near the camera on the low tier](https://github.com/dpologdvinity/daydaze/pull/808)

https://github.com/dpologdvinity/daydaze/pull/808

Merged 2026-12-15 04:29 UTC as `5a5fcf9`. [All weeks](../../../README.md)

Issues: [#796](https://github.com/dpologdvinity/daydaze/issues/796)

Previous: [#750 feat(graphics): add height fog, light shafts, splashes, dust, and film camera](../../2026-W51/pr-750-feat-graphics-add-height-fog-light-shaft/README.md) | Next: [#804 feat(ui): tokens, webfonts, the kit primitives and the stylesheet split](../../2026-W51/pr-804-feat-ui-tokens-webfonts-the-kit-primitiv/README.md)

## What this PR did

Closes [#796](https://github.com/dpologdvinity/daydaze/issues/796). Parked and traffic cars drew as dark faceted blobs near the camera.

- **Root cause 1.** On the low tier `Traffic.tsx` and `ParkedCars.tsx` passed `tier === "low" || distance > NEAR_BODY` as the "far" flag, so every car on low drew its ~900-triangle distance twin at any range. The pick is now `carIsFar(tier, distance)` (`src/game/city/carDetail.ts`): a full body within 8 m on low, 35 m on high.
- **Root cause 2.** The `spot=` camera stood in the curb lane over the parked row, often inside a car. `spots.ts` now keeps the spot and its camera at least 1 m from every parked car's body, nudging along the sidewalk in half-meter steps and judging the camera at the yaw the nudged spot really has (before, a nudge changed the yaw but the camera was checked at the old one).
- **Budget.** `budget.ts` prices the near bodies for parked cars (exact) and traffic (bounded). To pay for them the low-tier parked range goes 50 to 44 m, and the fine-grid triangle cap in `budget.test.ts` moves 270k to 285k (about 15k of near bodies at the dearest view; 300k stays the budget and its test is unchanged). Say if you would rather hold 270k and shrink the near range instead.

## Screenshots

![city-day](city-day.jpg)

*city-day*
