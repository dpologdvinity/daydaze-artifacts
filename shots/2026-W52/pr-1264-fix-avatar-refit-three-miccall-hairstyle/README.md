# [#1264 fix(avatar): refit three miccall hairstyles with original textures](https://github.com/dpologdvinity/daydaze/pull/1264)

https://github.com/dpologdvinity/daydaze/pull/1264

Merged 2026-12-23 05:04 UTC as `054f91c`. [All weeks](../../../README.md)

Issues: [#1109](https://github.com/dpologdvinity/daydaze/issues/1109), [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)

Previous: [#1245 feat(dev): redesign dev panel with tabs, budget strip, and player tools](../../2026-W52/pr-1245-feat-dev-redesign-dev-panel-with-tabs-bu/README.md) | Next: [#1340 refactor(game): move karaoke files into src/game/karaoke/](../../2026-W52/pr-1340-refactor-game-move-karaoke-files-into-sr/README.md)

## What this PR did

Refits three existing Miccall hairstyles (swept waves, curled half updo, side ponytail) to both dolls, with original baked color textures converted to tintable gray, full distinct source geometry at near distance, and separate crowd LODs. Localized crown easing preserves the sculpt, and fringe/eye clearance keeps the face readable. Updates closet previews, accessory anchors and source credits.

Source triangle counts: 6,394 swept waves, 12,638 curled half updo, 4,971 side ponytail, plus fitted scalp geometry. Exported near/far triangle counts per body: 7,074/1,408 swept waves, 13,318/2,663 curled half updo, 5,651/1,130 side ponytail. No triangle cap or near-model decimation. Three remaining Miccall styles need more visual fit work.

Refs [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)
Refs [#1109](https://github.com/dpologdvinity/daydaze/issues/1109)

## Screenshots

**closet-hair-tiles**

| Before | After |
| --- | --- |
| <a href="closet-hair-tiles-before.jpg"><img src="closet-hair-tiles-before.jpg" width="320" alt="closet-hair-tiles"></a> | <a href="closet-hair-tiles.jpg"><img src="closet-hair-tiles.jpg" width="320" alt="closet-hair-tiles"></a> |

**hair-men-1**

| Before | After |
| --- | --- |
| <a href="hair-men-1-before.jpg"><img src="hair-men-1-before.jpg" width="320" alt="hair-men-1"></a> | <a href="hair-men-1.jpg"><img src="hair-men-1.jpg" width="320" alt="hair-men-1"></a> |

**hair-women-1**

| Before | After |
| --- | --- |
| <a href="hair-women-1-before.jpg"><img src="hair-women-1-before.jpg" width="320" alt="hair-women-1"></a> | <a href="hair-women-1.jpg"><img src="hair-women-1.jpg" width="320" alt="hair-women-1"></a> |

![item-hair-curl-updo-front](item-hair-curl-updo-front.jpg)

*item-hair-curl-updo-front*

![item-hair-curl-updo-m-front](item-hair-curl-updo-m-front.jpg)

*item-hair-curl-updo-m-front*

![item-hair-side-pony-m-front](item-hair-side-pony-m-front.jpg)

*item-hair-side-pony-m-front*
