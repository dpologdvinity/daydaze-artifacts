# [#1110 fix(avatar): hold the dressing-room doll still](https://github.com/dpologdvinity/daydaze/pull/1110)

https://github.com/dpologdvinity/daydaze/pull/1110

Merged 2026-12-21 10:48 UTC as `ab19336`. [All weeks](../../../README.md)

Previous: [#827 feat(ui): adopt shared panel, sheet and card frames](../../2026-W52/pr-827-feat-ui-adopt-shared-panel-sheet-and-car/README.md) | Next: [#945 perf(city): price the Meshy street props in the low-tier budget and give them lighter twins](../../2026-W52/pr-945-perf-city-price-the-meshy-street-props-i/README.md)

## What this PR did

The dressing-room doll fidgeted (look-around, arms folded) and turned its head to follow the orbiting camera. Adds a `still` prop to `HumanDoll`: calm idles only, no camera gaze. Set by `DressingStudio`; nothing else changes.

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
