# [#1523 refactor(city): remove the unreachable painted water tower](https://github.com/dpologdvinity/daydaze/pull/1523)

https://github.com/dpologdvinity/daydaze/pull/1523

Merged 2026-12-26 03:16 UTC as `036ed5c`. [All weeks](../../../README.md)

Previous: [#1500 feat(garden): arrange harvested flowers into home bouquets](../../2026-W52/pr-1500-feat-garden-arrange-harvested-flowers-in/README.md) | Next: [#1501 feat(graphics): optimize LOD distances from perceptual testing and add Distance detail setting](../../2026-W52/pr-1501-feat-graphics-optimize-lod-distances-fro/README.md)

## What this PR did

`MESHY_TANKS` is a constant `true`, so the painted water tower in `buildingGeometry` (about 100 lines) could never run: the Meshy tank in `MeshyStreet.tsx` is placed from `waterTowerSpots()`, which is unchanged. Found while raising coverage; this is the one uncovered block left in `realFacade.ts`. Building geometry is unchanged (the existing `realFacade` tests pass).

## Screenshots

![city-day](city-day.jpg)

*city-day*

![storefront-galleria](storefront-galleria.jpg)

*storefront-galleria*

![storefront-skylark](storefront-skylark.jpg)

*storefront-skylark*
