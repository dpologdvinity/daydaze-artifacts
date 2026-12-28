# [#1670 feat(avatar): any skin color, not only the catalog tones](https://github.com/dpologdvinity/daydaze/pull/1670)

https://github.com/dpologdvinity/daydaze/pull/1670

Merged 2026-12-28 18:07 UTC as `9ec04ba`. [All weeks](../../../README.md)

Issues: [#1193](https://github.com/dpologdvinity/daydaze/issues/1193), [#1669](https://github.com/dpologdvinity/daydaze/issues/1669)

Previous: [#1673 feat(avatar): heterochromia, a right eye with its own color](../../2026-W53/pr-1673-feat-avatar-heterochromia-a-right-eye-wi/README.md) | Next: [#1680 feat(catwalk): offline fashion show in the Runway Walk](../../2026-W53/pr-1680-feat-catwalk-offline-fashion-show-in-the/README.md)

## What this PR did

From [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) (face likeness): the skin tone was one of 35 catalog swatches while every other color in the mirror accepts any RGB value. A real tone sits between swatches, and the undertone is part of a likeness.

- `validateLook` accepts a `#rrggbb` skin like hair, lips, shadow and outfit colors (the face painter and the doll material already took any hex).
- The mirror's Skin tone picker is now the color picker with the catalog as presets, so a player can type or pick any tone.
- Starter looks, crowds and the lab's select keep using the catalog.

Stacked on [#1668](https://github.com/dpologdvinity/daydaze/issues/1668) (base `feat/skin-texture`); GitHub retargets as the stack merges.

Closes [#1669](https://github.com/dpologdvinity/daydaze/issues/1669). Refs [#1193](https://github.com/dpologdvinity/daydaze/issues/1193).

Shots: closet-mirror

## Screenshots

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |
