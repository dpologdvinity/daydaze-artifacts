# [#955 feat(marina): add Meshy decor to Starboard Marina](https://github.com/dpologdvinity/daydaze/pull/955)

https://github.com/dpologdvinity/daydaze/pull/955

Merged 2026-12-20 07:35 UTC as `80a55de`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#885](https://github.com/dpologdvinity/daydaze/issues/885)

Previous: [#940 fix(speedway): ride cars and the chase camera on the banked road](../../2026-W51/pr-940-fix-speedway-ride-cars-and-the-chase-cam/README.md) | Next: [#996 feat(art): add Meshy decor to trophy displays](../../2026-W51/pr-996-feat-art-add-meshy-decor-to-trophy-displ/README.md)

## What this PR did

Adds the archived Meshy decor to Starboard Marina (closes [#885](https://github.com/dpologdvinity/daydaze/issues/885), part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)), with zero Meshy credits:

- Boardwalk gateway at the landing exit, sail monument at the first promenade junction, tide gauge on the long dock rail, and the inshore catch trophy on a pedestal by the fishing spot.
- Optional decor behind `AssetBoundary` + `Suspense`; the dock plays without it. Loaded with `Prop` via `meshyDir`, registered in `MESHY_PROPS`.
- Solid footprints in `MARINA_BLOCKERS` come from the same `MARINA_DECOR` numbers as the models. The gateway's two pillar bases are measured from the GLB (opening 1.76 m); the monument and gauge are octagons, the pedestal a square.
- The `STARBOARD MARINA` sign moved up so the gateway does not cover it.
- Scene decor only: no change to prizes or fishing rewards.

## Screenshots

![marina-dock-decor](marina-dock-decor.jpg)

*marina-dock-decor*

![marina-gateway](marina-gateway.jpg)

*marina-gateway*

![marina-monument](marina-monument.jpg)

*marina-monument*

**marina**

| Before | After |
| --- | --- |
| <a href="marina-before.jpg"><img src="marina-before.jpg" width="320" alt="marina"></a> | <a href="marina.jpg"><img src="marina.jpg" width="320" alt="marina"></a> |
