# [#1465 fix(art): preserve fitted jacket seam precision in meshopt](https://github.com/dpologdvinity/daydaze/pull/1465)

https://github.com/dpologdvinity/daydaze/pull/1465

Merged 2026-12-24 06:55 UTC as `755af07`. [All weeks](../../../README.md)

Issues: [#1419](https://github.com/dpologdvinity/daydaze/issues/1419)

Previous: [#1468 refactor(game): group karaoke songbook under karaoke](../../2026-W52/pr-1468-refactor-game-group-karaoke-songbook-und/README.md) | Next: [#1440 feat(avatar): add wearable CC0 3D face mask mesh (#1363)](../../2026-W52/pr-1440-feat-avatar-add-wearable-cc0-3d-face-mas/README.md)

## What this PR did

The raw fitted motorcycle jacket has 4,726 valid triangles on each rig. Default 14-bit meshopt position quantization collapsed 13 triangles on the feminine rig and six on the masculine rig, repeated in the three repaint variants. Encode these near jackets at 16-bit positions, preserving their triangles, UVs, existing texture images, morph names, and joint counts. The distant variants already pass QA.

Closes [#1419](https://github.com/dpologdvinity/daydaze/issues/1419)

## Screenshots

![courier-jacket-men](courier-jacket-men.jpg)

*courier-jacket-men*

![courier-jacket](courier-jacket.jpg)

*courier-jacket*

![item-outer-bomber-front](item-outer-bomber-front.jpg)

*item-outer-bomber-front*

![item-outer-bomber-m-front](item-outer-bomber-m-front.jpg)

*item-outer-bomber-m-front*

![item-outer-moto-jacket-front](item-outer-moto-jacket-front.jpg)

*item-outer-moto-jacket-front*

![item-outer-moto-jacket-m-front](item-outer-moto-jacket-m-front.jpg)

*item-outer-moto-jacket-m-front*
