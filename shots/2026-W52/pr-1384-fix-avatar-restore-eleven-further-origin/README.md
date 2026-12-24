# [#1384 fix(avatar): restore eleven further original MakeHuman hair textures](https://github.com/dpologdvinity/daydaze/pull/1384)

https://github.com/dpologdvinity/daydaze/pull/1384

Merged 2026-12-24 01:59 UTC as `81bc1b2`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126)

Previous: [#1395 feat(ui): photo booth and apartment polaroid gallery](../../2026-W52/pr-1395-feat-ui-photo-booth-and-apartment-polaro/README.md) | Next: [#1449 fix(net): use performance.now() when broadcasting player jump state](../../2026-W52/pr-1449-fix-net-use-performance-now-when-broadca/README.md)

## What this PR did

Refs [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

Restore the authored diffuse images for eleven further MakeHuman hairstyles: quiff, shag, layered-long, side-fringe, italian-bob, claw-clip, messy-top-bun, messy-fringe, french-bob, collarbone-lob and half-up-pony. All fitted near models already retained their original triangle counts. Their source meshes, UVs, rig weights and morphs remain intact; source diffuse bytes and material properties carry through to the near models, and the far twins use the source pattern at 128 px.

This has the same original-color and recolor runtime as [#1369](https://github.com/dpologdvinity/daydaze/issues/1369) and [#1379](https://github.com/dpologdvinity/daydaze/issues/1379). All three independently include the required runtime so the PRs can merge in either order. The MakeHuman material builder in [#1369](https://github.com/dpologdvinity/daydaze/issues/1369) also reproduces these source materials.

## Screenshots

![hair-claw-clip-far-both-bodies](hair-claw-clip-far-both-bodies.jpg)

*hair-claw-clip-far-both-bodies*

![hair-claw-clip-near-both-bodies](hair-claw-clip-near-both-bodies.jpg)

*hair-claw-clip-near-both-bodies*

![hair-collarbone-lob-far-both-bodies](hair-collarbone-lob-far-both-bodies.jpg)

*hair-collarbone-lob-far-both-bodies*

![hair-collarbone-lob-near-both-bodies](hair-collarbone-lob-near-both-bodies.jpg)

*hair-collarbone-lob-near-both-bodies*

![hair-french-bob-far-both-bodies](hair-french-bob-far-both-bodies.jpg)

*hair-french-bob-far-both-bodies*

![hair-french-bob-near-both-bodies](hair-french-bob-near-both-bodies.jpg)

*hair-french-bob-near-both-bodies*

![hair-half-up-pony-far-both-bodies](hair-half-up-pony-far-both-bodies.jpg)

*hair-half-up-pony-far-both-bodies*

![hair-half-up-pony-near-both-bodies](hair-half-up-pony-near-both-bodies.jpg)

*hair-half-up-pony-near-both-bodies*

![hair-italian-bob-far-both-bodies](hair-italian-bob-far-both-bodies.jpg)

*hair-italian-bob-far-both-bodies*

![hair-italian-bob-near-both-bodies](hair-italian-bob-near-both-bodies.jpg)

*hair-italian-bob-near-both-bodies*

![hair-layered-long-far-both-bodies](hair-layered-long-far-both-bodies.jpg)

*hair-layered-long-far-both-bodies*

![hair-layered-long-near-both-bodies](hair-layered-long-near-both-bodies.jpg)

*hair-layered-long-near-both-bodies*

**hair-men-1**

| Before | After |
| --- | --- |
| <a href="hair-men-1-before.jpg"><img src="hair-men-1-before.jpg" width="320" alt="hair-men-1"></a> | <a href="hair-men-1.jpg"><img src="hair-men-1.jpg" width="320" alt="hair-men-1"></a> |

![hair-messy-fringe-far-both-bodies](hair-messy-fringe-far-both-bodies.jpg)

*hair-messy-fringe-far-both-bodies*

![hair-messy-fringe-near-both-bodies](hair-messy-fringe-near-both-bodies.jpg)

*hair-messy-fringe-near-both-bodies*

![hair-messy-top-bun-far-both-bodies](hair-messy-top-bun-far-both-bodies.jpg)

*hair-messy-top-bun-far-both-bodies*

![hair-messy-top-bun-near-both-bodies](hair-messy-top-bun-near-both-bodies.jpg)

*hair-messy-top-bun-near-both-bodies*

![hair-quiff-far-both-bodies](hair-quiff-far-both-bodies.jpg)

*hair-quiff-far-both-bodies*

![hair-quiff-near-both-bodies](hair-quiff-near-both-bodies.jpg)

*hair-quiff-near-both-bodies*

![hair-shag-far-both-bodies](hair-shag-far-both-bodies.jpg)

*hair-shag-far-both-bodies*

![hair-shag-near-both-bodies](hair-shag-near-both-bodies.jpg)

*hair-shag-near-both-bodies*

![hair-side-fringe-far-both-bodies](hair-side-fringe-far-both-bodies.jpg)

*hair-side-fringe-far-both-bodies*

![hair-side-fringe-near-both-bodies](hair-side-fringe-near-both-bodies.jpg)

*hair-side-fringe-near-both-bodies*

**hair-women-1**

| Before | After |
| --- | --- |
| <a href="hair-women-1-before.jpg"><img src="hair-women-1-before.jpg" width="320" alt="hair-women-1"></a> | <a href="hair-women-1.jpg"><img src="hair-women-1.jpg" width="320" alt="hair-women-1"></a> |

![item-hair-claw-clip-front](item-hair-claw-clip-front.jpg)

*item-hair-claw-clip-front*

![item-hair-claw-clip-m-front](item-hair-claw-clip-m-front.jpg)

*item-hair-claw-clip-m-front*

![item-hair-collarbone-lob-front](item-hair-collarbone-lob-front.jpg)

*item-hair-collarbone-lob-front*

![item-hair-collarbone-lob-m-front](item-hair-collarbone-lob-m-front.jpg)

*item-hair-collarbone-lob-m-front*
