# [#1379 fix(avatar): retain original Miccall hair textures](https://github.com/dpologdvinity/daydaze/pull/1379)

https://github.com/dpologdvinity/daydaze/pull/1379

Merged 2026-12-24 01:35 UTC as `97e98f0`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126)

Previous: [#1381 feat(game): add fictional weed strain collection](../../2026-W52/pr-1381-feat-game-add-fictional-weed-strain-coll/README.md) | Next: [#1384 fix(avatar): restore eleven further original MakeHuman hair textures](../../2026-W52/pr-1384-fix-avatar-restore-eleven-further-origin/README.md)

## What this PR did

Refs [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

Restore the authored Miccall materials on seven already-fitted hairstyles: swept-waves, face-frame, curl-updo, side-pony, hime-cut, high-bun-pony, and straight-bangs. The fitted hair retains all distinct original triangles, skin weights, UVs, and morphs. The authored base images are embedded byte-for-byte at their source resolution, with the source alpha mode, roughness and sampler. Their existing far twins use a source-derived 128 px diffuse.

The client uses the original source material with editable hair dye and an Original color option. The same shared runtime is present in [#1369](https://github.com/dpologdvinity/daydaze/issues/1369); either independent PR can use it. The source material import option is also enabled for subsequent Miccall builds.

## Screenshots

![hair-curl-updo-far-both-bodies](hair-curl-updo-far-both-bodies.jpg)

*hair-curl-updo-far-both-bodies*

![hair-curl-updo-near-both-bodies](hair-curl-updo-near-both-bodies.jpg)

*hair-curl-updo-near-both-bodies*

![hair-face-frame-far-both-bodies](hair-face-frame-far-both-bodies.jpg)

*hair-face-frame-far-both-bodies*

![hair-face-frame-near-both-bodies](hair-face-frame-near-both-bodies.jpg)

*hair-face-frame-near-both-bodies*

![hair-high-bun-pony-far-both-bodies](hair-high-bun-pony-far-both-bodies.jpg)

*hair-high-bun-pony-far-both-bodies*

![hair-high-bun-pony-near-both-bodies](hair-high-bun-pony-near-both-bodies.jpg)

*hair-high-bun-pony-near-both-bodies*

![hair-hime-cut-far-both-bodies](hair-hime-cut-far-both-bodies.jpg)

*hair-hime-cut-far-both-bodies*

![hair-hime-cut-near-both-bodies](hair-hime-cut-near-both-bodies.jpg)

*hair-hime-cut-near-both-bodies*

**hair-men-1**

| Before | After |
| --- | --- |
| <a href="hair-men-1-before.jpg"><img src="hair-men-1-before.jpg" width="320" alt="hair-men-1"></a> | <a href="hair-men-1.jpg"><img src="hair-men-1.jpg" width="320" alt="hair-men-1"></a> |

![hair-side-pony-far-both-bodies](hair-side-pony-far-both-bodies.jpg)

*hair-side-pony-far-both-bodies*

![hair-side-pony-near-both-bodies](hair-side-pony-near-both-bodies.jpg)

*hair-side-pony-near-both-bodies*

![hair-straight-bangs-far-both-bodies](hair-straight-bangs-far-both-bodies.jpg)

*hair-straight-bangs-far-both-bodies*

![hair-straight-bangs-near-both-bodies](hair-straight-bangs-near-both-bodies.jpg)

*hair-straight-bangs-near-both-bodies*

![hair-swept-waves-far-both-bodies](hair-swept-waves-far-both-bodies.jpg)

*hair-swept-waves-far-both-bodies*

![hair-swept-waves-near-both-bodies](hair-swept-waves-near-both-bodies.jpg)

*hair-swept-waves-near-both-bodies*

![hair-women-1](hair-women-1.jpg)

*hair-women-1*

![item-hair-curl-updo-front](item-hair-curl-updo-front.jpg)

*item-hair-curl-updo-front*

![item-hair-curl-updo-m-front](item-hair-curl-updo-m-front.jpg)

*item-hair-curl-updo-m-front*

![item-hair-face-frame-front](item-hair-face-frame-front.jpg)

*item-hair-face-frame-front*

![item-hair-face-frame-m-front](item-hair-face-frame-m-front.jpg)

*item-hair-face-frame-m-front*
