# [#1658 feat(avatar): mesh eyelash styles from the MakeHuman packs](https://github.com/dpologdvinity/daydaze/pull/1658)

https://github.com/dpologdvinity/daydaze/pull/1658

Merged 2026-12-28 22:40 UTC as `45daf43`. [All weeks](../../../README.md)

Issues: [#238](https://github.com/dpologdvinity/daydaze/issues/238)

Previous: [#1703 fix(graphics): honor model detail across props and wardrobe](../../2026-W53/pr-1703-fix-graphics-honor-model-detail-across-p/README.md) | Next: [#1715 feat(city): add pizza and croissant displays from the food collection](../../2026-W53/pr-1715-feat-city-add-pizza-and-croissant-displa/README.md)

## What this PR did

Five real mesh eyelash looks beside the painted card ones: three strand meshes (natural, wispy, thick) from Mindfront's CC0 `eyelashes01` pack and two classic textured cards from MakeHuman's system assets. They are fitted to both bodies in Blender with the same proxy fit as the glasses (`art/doll/blender/eyelashes.py`), bound to the head, and keep the face shape keys, so they follow the eye-size and lid sliders. The strand styles are upper lashes only: the packs' lower lashes and lid strip hung off the lid once fitted, so Blender drops every face below the eye's midline and players keep the painted lower-lashes choice. The mascara color tints them. Choosing one hides the painted card. Natural stays at index 0.

The catalog now has 11 lash entries, so this branch includes the base-36 makeup code from [#1651](https://github.com/dpologdvinity/daydaze/issues/1651) (merge it first; this PR then shrinks to the lash work).

Refs [#238](https://github.com/dpologdvinity/daydaze/issues/238) [#1193](https://github.com/dpologdvinity/daydaze/issues/1193)

## Screenshots

![lashes-mh-default](lashes-mh-default.jpg)

*lashes-mh-default*

![lashes-mh-natural](lashes-mh-natural.jpg)

*lashes-mh-natural*

![lashes-mh-thick-men](lashes-mh-thick-men.jpg)

*lashes-mh-thick-men*

![lashes-mh-thick](lashes-mh-thick.jpg)

*lashes-mh-thick*

![lashes-mh-wispy-men](lashes-mh-wispy-men.jpg)

*lashes-mh-wispy-men*

![lashes-mh-wispy](lashes-mh-wispy.jpg)

*lashes-mh-wispy*

![lashes-natural-men](lashes-natural-men.jpg)

*lashes-natural-men*

![lashes-natural](lashes-natural.jpg)

*lashes-natural*
