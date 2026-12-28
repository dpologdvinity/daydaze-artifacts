# [#1662 feat(wardrobe): a tidier dressing room: grouped, collapsible controls and compact chips](https://github.com/dpologdvinity/daydaze/pull/1662)

https://github.com/dpologdvinity/daydaze/pull/1662

Merged 2026-12-28 09:32 UTC as `817b389`. [All weeks](../../../README.md)

Previous: [#1661 feat(art): add Meshy decor to Haunted House](../../2026-W53/pr-1661-feat-art-add-meshy-decor-to-haunted-hous/README.md) | Next: [#1660 feat(art): add Meshy decor to Sugar Rush](../../2026-W53/pr-1660-feat-art-add-meshy-decor-to-sugar-rush/README.md)

## What this PR did

The owner found parts of the dressing room cluttered. The Makeup tab's Eyes and Cheeks sections had grown into long runs of picture-less tiles (liners, lashes, blush and highlighter placements, bronzer, contour, freckles each rendered as a grid of empty cards with a caption).

- Every titled section in the mirror is now a collapsible group: open by default, a tap on its title folds it, so a player keeps open only what they are working on. The title row keeps its heading and gets a chevron.
- Eyes is split into **Eyeshadow**, **Eyeliner** (upper, lower, color), **Lashes and under-eye** (lashes, lower lashes, mascara color, aegyo sal) and **Brows** (design, color, sliders). Cheeks is split into **Blush** (color, strength, placement), **Highlighter, bronzer and contour** and **Freckles**.
- Catalogs without pictures use compact chips instead of empty tiles. Picture tiles (eyeshadow styles, glasses, outfits, hair) are unchanged.

No behavior change: every control keeps its label and radio role, so the browser tests that pick freckles, vitiligo, birthmarks and brows still find them.

Shots: closet-mirror closet-makeup-find

## Screenshots

**closet-makeup-find**

| Before | After |
| --- | --- |
| <a href="closet-makeup-find-before.jpg"><img src="closet-makeup-find-before.jpg" width="320" alt="closet-makeup-find"></a> | <a href="closet-makeup-find.jpg"><img src="closet-makeup-find.jpg" width="320" alt="closet-makeup-find"></a> |

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |
