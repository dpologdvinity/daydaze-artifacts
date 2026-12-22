# [#1196 feat(avatar): add brushed-up crop hairstyle](https://github.com/dpologdvinity/daydaze/pull/1196)

https://github.com/dpologdvinity/daydaze/pull/1196

Merged 2026-12-22 06:43 UTC as `dc0797d`. [All weeks](../../../README.md)

Issues: [#1132](https://github.com/dpologdvinity/daydaze/issues/1132)

Previous: [#1221 test(art): self-check refit\_hair thin and in\_boxes, tidy option notes](../../2026-W52/pr-1221-test-art-self-check-refit-hair-thin-and/README.md) | Next: [#1219 feat(avatar): eight more face sliders (width, lip corners, lips, eyes, forehead, cheeks)](../../2026-W52/pr-1219-feat-avatar-eight-more-face-sliders-widt/README.md)

## What this PR did

Adds Brushed-up crop from Vincent Page's CC-BY Male Fashion Hair collection 02 to both doll bodies, with far models, accessory anchors, a closet tile, and source credit. The source contains no image textures; the sculpt uses the existing tintable strand texture.

Refs [#1132](https://github.com/dpologdvinity/daydaze/issues/1132) (the remaining collection stays in progress).

The source contains 13,610 triangles, including 910 exact duplicate triangles (same positions, normals, UVs and winding). The optimized near sculpt contains 12,700 triangles, matching the number of unique source triangles, plus 680 generated root-cap triangles; each far model has 2,676 triangles including its cap.

## Screenshots

**doll-straight-jeans-boots**

| Before | After |
| --- | --- |
| <a href="doll-straight-jeans-boots-before.jpg"><img src="doll-straight-jeans-boots-before.jpg" width="320" alt="doll-straight-jeans-boots"></a> | <a href="doll-straight-jeans-boots.jpg"><img src="doll-straight-jeans-boots.jpg" width="320" alt="doll-straight-jeans-boots"></a> |

**doll-wear-men**

| Before | After |
| --- | --- |
| <a href="doll-wear-men-before.jpg"><img src="doll-wear-men-before.jpg" width="320" alt="doll-wear-men"></a> | <a href="doll-wear-men.jpg"><img src="doll-wear-men.jpg" width="320" alt="doll-wear-men"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

**jewelry-sets-men**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-men-before.jpg"><img src="jewelry-sets-men-before.jpg" width="320" alt="jewelry-sets-men"></a> | <a href="jewelry-sets-men.jpg"><img src="jewelry-sets-men.jpg" width="320" alt="jewelry-sets-men"></a> |
