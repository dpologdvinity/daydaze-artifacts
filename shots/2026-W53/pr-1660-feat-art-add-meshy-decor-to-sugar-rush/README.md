# [#1660 feat(art): add Meshy decor to Sugar Rush](https://github.com/dpologdvinity/daydaze/pull/1660)

https://github.com/dpologdvinity/daydaze/pull/1660

Merged 2026-12-28 10:27 UTC as `6a5a321`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#898](https://github.com/dpologdvinity/daydaze/issues/898)

Previous: [#1662 feat(wardrobe): a tidier dressing room: grouped, collapsible controls and compact chips](../../2026-W53/pr-1662-feat-wardrobe-a-tidier-dressing-room-gro/README.md) | Next: [#1648 feat(art): add Meshy decor to Pride parade float](../../2026-W53/pr-1648-feat-art-add-meshy-decor-to-pride-parade/README.md)

## What this PR did

Adds the archived Meshy Blackberry Sugar twisted ribbon tree (south-east corner past the bar, plinth blocks) and Peach Moon candy moon (on a glowing pink acrylic shelf on the back wall over the west podium, above the dancer and clear of the neon sign) to Sugar Rush. Placement lives in `src/game/venues/dining/sugarRush.ts` (`RIBBON_TREE`, `CANDY_MOON`, tested). Zero new Meshy credits; vendored under `public/models/meshy/sugar-rush/` with checksums in `art/sugar-rush/README.md`; `docs/assets.md` and `credits.ts` updated together. Each model loads in its own `AssetSlot`, so a failed load leaves the room intact. Dance floor, seating, bar and exit paths are untouched.

Closes [#898](https://github.com/dpologdvinity/daydaze/issues/898) (part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)).

## Screenshots

![sugar-rush-moon](sugar-rush-moon.jpg)

*sugar-rush-moon*

![sugar-rush-tree](sugar-rush-tree.jpg)

*sugar-rush-tree*

**sugar-rush**

| Before | After |
| --- | --- |
| <a href="sugar-rush-before.jpg"><img src="sugar-rush-before.jpg" width="320" alt="sugar-rush"></a> | <a href="sugar-rush.jpg"><img src="sugar-rush.jpg" width="320" alt="sugar-rush"></a> |
