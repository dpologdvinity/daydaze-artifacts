# [#979 feat(avatar): save and restore named character looks](https://github.com/dpologdvinity/daydaze/pull/979)

https://github.com/dpologdvinity/daydaze/pull/979

Merged 2026-12-21 07:13 UTC as `8bdebeb`. [All weeks](../../../README.md)

Previous: [#1083 feat(net): Go to friend lands inside walk-in venues, with a two-player online test](../../2026-W52/pr-1083-feat-net-go-to-friend-lands-inside-walk/README.md) | Next: [#827 feat(ui): adopt shared panel, sheet and card frames](../../2026-W52/pr-827-feat-ui-adopt-shared-panel-sheet-and-car/README.md)

## What this PR did

The dressing room saved garments but could not keep a complete character. Add Saved looks on every customization tab, with named snapshots covering face, hair, makeup, accessories, body sliders, clothing and swimwear. Players can load, replace or delete up to 12 looks, and snapshots survive reloads. Loading respects wardrobe ownership.

Existing clothing-only outfits and older saves continue to work. Stored snapshots are validated individually so a corrupt entry does not discard other closet data.

## Screenshots

![closet-glasses](closet-glasses.jpg)

*closet-glasses*

![closet-hair-pieces](closet-hair-pieces.jpg)

*closet-hair-pieces*

![closet-jewelry](closet-jewelry.jpg)

*closet-jewelry*

**closet-makeup-find**

| Before | After |
| --- | --- |
| <a href="closet-makeup-find-before.jpg"><img src="closet-makeup-find-before.jpg" width="320" alt="closet-makeup-find"></a> | <a href="closet-makeup-find.jpg"><img src="closet-makeup-find.jpg" width="320" alt="closet-makeup-find"></a> |

![closet-mirror](closet-mirror.jpg)

*closet-mirror*

![hud-city](hud-city.jpg)

*hud-city*
