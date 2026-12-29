# [#1683 fix(avatar): mask the skin every garment covers instead of sinking it](https://github.com/dpologdvinity/daydaze/pull/1683)

https://github.com/dpologdvinity/daydaze/pull/1683

Merged 2026-12-29 00:16 UTC as `08c518c`. [All weeks](../../../README.md)

Issues: [#1100](https://github.com/dpologdvinity/daydaze/issues/1100), [#1182](https://github.com/dpologdvinity/daydaze/issues/1182)

Previous: [#1700 feat(avatar): MakeHuman iris textures as eye pattern options](../../2026-W53/pr-1700-feat-avatar-makehuman-iris-textures-as-e/README.md) | Next: [#1722 feat(crafting): restore a vintage cabinet at the apartment workbench](../../2026-W53/pr-1722-feat-crafting-restore-a-vintage-cabinet/README.md)

## What this PR did

Owner rule: **clothes fit the body, never the other way around.** Every garment without main's `cover` flag still wrote a `tuck_<garment>` body key. That key sank covered skin up to 3 cm and drew covered legs in to the leg bones (`leg_pull`). The doll was reshaped by its clothes, and MakeHuman's delete set left holes where it reached past a garment's hem.

- `doll_outfits.py` `tuck()` now gives **every** garment main's `cover_skin` mask. Five rays go out along each skin normal, starting 12 mm inside the skin. Skin is masked only when all five meet the garment, which leaves about 8 mm of skin inside each hem, strap and neckline. The sink, `leg_pull`, their constants and the `deleted` bookkeeping are gone.
- A closed shoe also casts rays from the foot's axis (`footwear.tuck_foot`, used only to place the ray origins). A foot poking out of a heeled boot's low toe box is masked. Skin over an open instep or collar is not, and open shoes never take this pass.
- The client only reads the mask. `TuckField` sets alpha, layers union, and the vertex shader no longer adds an offset. `bodyAssets.test.ts` now fails if a body ships any `tuck_` key.
- `skin_check.py` reads the mask and reports holes and skin through cloth.
- A closed shoe also casts horizontal rays from the leg's axis (`leg_rays`) through leg skin below its top, so an ankle standing out of a narrow heeled shaft is masked. The first CI shots showed exactly that on the knee-high boots.
- Both bodies are rebuilt, near and far LOD. Garment GLBs are unchanged, because no garment geometry code changed.

Closes [#1182](https://github.com/dpologdvinity/daydaze/issues/1182). Refs [#1100](https://github.com/dpologdvinity/daydaze/issues/1100).

Children: filled in after the shots below are reviewed.

## Screenshots

![body-swim-bikini](body-swim-bikini.jpg)

*body-swim-bikini*

**doll-straight-jeans-boots**

| Before | After |
| --- | --- |
| <a href="doll-straight-jeans-boots-before.jpg"><img src="doll-straight-jeans-boots-before.jpg" width="320" alt="doll-straight-jeans-boots"></a> | <a href="doll-straight-jeans-boots.jpg"><img src="doll-straight-jeans-boots.jpg" width="320" alt="doll-straight-jeans-boots"></a> |

![doll-wear-lo-men](doll-wear-lo-men.jpg)

*doll-wear-lo-men*

**doll-wear-men**

| Before | After |
| --- | --- |
| <a href="doll-wear-men-before.jpg"><img src="doll-wear-men-before.jpg" width="320" alt="doll-wear-men"></a> | <a href="doll-wear-men.jpg"><img src="doll-wear-men.jpg" width="320" alt="doll-wear-men"></a> |

**doll-wear-pose**

| Before | After |
| --- | --- |
| <a href="doll-wear-pose-before.jpg"><img src="doll-wear-pose-before.jpg" width="320" alt="doll-wear-pose"></a> | <a href="doll-wear-pose.jpg"><img src="doll-wear-pose.jpg" width="320" alt="doll-wear-pose"></a> |

![doll-wear-skirt-poses](doll-wear-skirt-poses.jpg)

*doll-wear-skirt-poses*

**jewelry-sets-men**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-men-before.jpg"><img src="jewelry-sets-men-before.jpg" width="320" alt="jewelry-sets-men"></a> | <a href="jewelry-sets-men.jpg"><img src="jewelry-sets-men.jpg" width="320" alt="jewelry-sets-men"></a> |

![men-bh](men-bh.jpg)

*men-bh*
