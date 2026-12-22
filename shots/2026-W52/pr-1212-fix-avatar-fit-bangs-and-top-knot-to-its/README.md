# [#1212 fix(avatar): fit bangs and top knot to its source mannequin](https://github.com/dpologdvinity/daydaze/pull/1212)

https://github.com/dpologdvinity/daydaze/pull/1212

Merged 2026-12-22 04:26 UTC as `42d43b7`. [All weeks](../../../README.md)

Issues: [#1128](https://github.com/dpologdvinity/daydaze/issues/1128)

Previous: [#1211 fix(rooms): keep seal show active across Aquarium remounts](../../2026-W52/pr-1211-fix-rooms-keep-seal-show-active-across-a/README.md) | Next: [#1213 fix(avatar): keep source hair geometry uncapped by default](../../2026-W52/pr-1213-fix-avatar-keep-source-hair-geometry-unc/README.md)

## What this PR did

Refit Bangs and top knot to the mannequin it was sculpted on, rather than using the bun as the crown center. Lift local hair vertices off the skin while preserving the source geometry. The source has no image maps; retain the combed strand material. Both body variants carry the original 9,901 triangles plus a 680-triangle root cap. The separate distance models are 2,116 triangles each. The closet tile and accessory anchors follow the new fit.

Refs [#1128](https://github.com/dpologdvinity/daydaze/issues/1128)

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
