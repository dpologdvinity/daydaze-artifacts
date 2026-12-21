# [#1178 fix(avatar): hide the skin a garment covers instead of sinking the body](https://github.com/dpologdvinity/daydaze/pull/1178)

https://github.com/dpologdvinity/daydaze/pull/1178

Merged 2026-12-21 22:33 UTC as `b38f87f`. [All weeks](../../../README.md)

Issues: [#1100](https://github.com/dpologdvinity/daydaze/issues/1100)

Previous: [#1175 fix(avatar): level the dressing-room doll's head so the face shows](../../2026-W52/pr-1175-fix-avatar-level-the-dressing-room-doll/README.md) | Next: [#1181 feat(shop): list every shoe in the dev dressing room](../../2026-W52/pr-1181-feat-shop-list-every-shoe-in-the-dev-dre/README.md)

## What this PR did

The owner's rule: **clothes fit the body, never the other way around.** Until now every worn garment reshaped the doll: its `tuck_<garment>` body key sank the covered skin up to 3 cm (45% of the body's thickness) and collapsed covered leg skin onto the leg axis, so the body came out disfigured wherever the cloth did not hide the sunk skin (hems, necklines, waistbands, poses, the far LOD).

The skin shader now reads the same per-garment tuck as a **cover mask**: a vertex whose summed tuck offset is at least `TUCK_HIDE` (4 mm) is discarded in the fragment shader (color, depth and distance passes, like the prosthetic-leg hide). The body's vertices never move. No doll rebuild: the keys already fade to zero over the centimeter inside each garment's edge, so the skin at the edge stays. Sheer and fishnet tights already carry no tuck, so the legs show through them as before.

The rule is now in `AGENTS.md` (Rules). Follow-ups for [#1100](https://github.com/dpologdvinity/daydaze/issues/1100) change direction: the Blender side should compute the mask directly and fit cloth outward (ease, skin weights), not deepen any sink.

Refs [#1100](https://github.com/dpologdvinity/daydaze/issues/1100). The remaining shortcut (a depth threshold instead of a true cover mask, so a few mm of bare skin past a hem that touches the body can be hidden) is [#1182](https://github.com/dpologdvinity/daydaze/issues/1182).

## Screenshots

**doll-straight-jeans-boots**

| Before | After |
| --- | --- |
| <a href="doll-straight-jeans-boots-before.jpg"><img src="doll-straight-jeans-boots-before.jpg" width="320" alt="doll-straight-jeans-boots"></a> | <a href="doll-straight-jeans-boots.jpg"><img src="doll-straight-jeans-boots.jpg" width="320" alt="doll-straight-jeans-boots"></a> |

![doll-wear-men](doll-wear-men.jpg)

*doll-wear-men*

![doll-wear-mix](doll-wear-mix.jpg)

*doll-wear-mix*

![jewelry-sets-men](jewelry-sets-men.jpg)

*jewelry-sets-men*

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
