# [#982 feat(avatar): add a visual character appearance editor](https://github.com/dpologdvinity/daydaze/pull/982)

https://github.com/dpologdvinity/daydaze/pull/982

Merged 2026-12-20 23:33 UTC as `05d7bb4`. [All weeks](../../../README.md)

Previous: [#864 feat(net): derive the venue from position for presence, visits and panels (#668)](../../2026-W51/pr-864-feat-net-derive-the-venue-from-position/README.md) | Next: [#981 fix(city): fix speckled shop glass and repeat photos from #869](../../2026-W51/pr-981-fix-city-fix-speckled-shop-glass-and-rep/README.md)

## What this PR did

Adds a development-only Character Lab linked from the wardrobe (`/?lab=character`). The standalone studio reuses the game's actual avatar and supports fitting hair, clothes, independent jewelry slots, and local GLBs with move/rotate/resize handles and numeric controls; color, transparency and material editing; body/face proportions and bone scaling; motion previews; undo/redo; named presets; settings import/export; and screenshots.

**Save to code** validates and writes only `src/client/avatar/appearance.json`, with revision checks. The game renderer consumes the asset overrides and proportion baselines. Imported files remain local, with fitting settings in exports, until they go through the normal asset pipeline. The studio UI and writer are excluded from production.

Instructions are in the lab's **How to use** panel and `docs/character-lab.md`.

## Screenshots

**closet-glasses**

| Before | After |
| --- | --- |
| <a href="closet-glasses-before.jpg"><img src="closet-glasses-before.jpg" width="320" alt="closet-glasses"></a> | <a href="closet-glasses.jpg"><img src="closet-glasses.jpg" width="320" alt="closet-glasses"></a> |

**closet-hair-pieces**

| Before | After |
| --- | --- |
| <a href="closet-hair-pieces-before.jpg"><img src="closet-hair-pieces-before.jpg" width="320" alt="closet-hair-pieces"></a> | <a href="closet-hair-pieces.jpg"><img src="closet-hair-pieces.jpg" width="320" alt="closet-hair-pieces"></a> |

**closet-jewelry**

| Before | After |
| --- | --- |
| <a href="closet-jewelry-before.jpg"><img src="closet-jewelry-before.jpg" width="320" alt="closet-jewelry"></a> | <a href="closet-jewelry.jpg"><img src="closet-jewelry.jpg" width="320" alt="closet-jewelry"></a> |

**closet-makeup-find**

| Before | After |
| --- | --- |
| <a href="closet-makeup-find-before.jpg"><img src="closet-makeup-find-before.jpg" width="320" alt="closet-makeup-find"></a> | <a href="closet-makeup-find.jpg"><img src="closet-makeup-find.jpg" width="320" alt="closet-makeup-find"></a> |

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
