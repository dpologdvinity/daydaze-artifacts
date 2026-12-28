# [#1665 feat(avatar): under-eye circles and bags, dimples and smile lines](https://github.com/dpologdvinity/daydaze/pull/1665)

https://github.com/dpologdvinity/daydaze/pull/1665

Merged 2026-12-28 14:49 UTC as `b5d0f1c`. [All weeks](../../../README.md)

Issues: [#1193](https://github.com/dpologdvinity/daydaze/issues/1193), [#1664](https://github.com/dpologdvinity/daydaze/issues/1664)

Previous: [#1652 fix(avatar): blush as broad washes on every skin tone, more placements and shades, softer highlighter](../../2026-W53/pr-1652-fix-avatar-blush-as-broad-washes-on-ever/README.md) | Next: [#1671 fix(avatar): paint brows as hair, not scribbles](../../2026-W53/pr-1671-fix-avatar-paint-brows-as-hair-not-scrib/README.md)

## What this PR did

From [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) (face likeness): real faces carry under-eye shadows, some eye bags, dimples and smile lines, and none could be chosen. Three new paint choices in the Makeup tab's new **Skin details** group:

- **Under-eye**: soft circles, deep circles, or eye bags (a shadowed pouch with its crease and a lit ridge; the aegyo sal choice stays the lit puff alone).
- **Dimples**: cheek dimples, a chin dimple, or both (a soft shadow dot with a lit lower lip).
- **Smile lines**: soft or defined folds from the nose wings around the mouth.

All are multiplied into the skin so they read on every tone. Each is a makeup part appended to the code (index 0 = none), so saved codes decode unchanged.

Stacked on [#1662](https://github.com/dpologdvinity/daydaze/issues/1662) (base `feat/dressing-room-tidy`) for the mirror's grouped layout; GitHub retargets it to main when [#1662](https://github.com/dpologdvinity/daydaze/issues/1662) merges.

Closes [#1664](https://github.com/dpologdvinity/daydaze/issues/1664). Refs [#1193](https://github.com/dpologdvinity/daydaze/issues/1193).

Shots: shot=face&skin=3&makeup=01000400000000000000000000200&hair=bald&lineup=1 shot=face&skin=34&makeup=01000400000000000000000000200&hair=bald&lineup=1 shot=face&skin=3&makeup=01000400000000000000000000300&hair=bald&lineup=1 shot=face&skin=3&makeup=01000400000000000000000000030&hair=bald&lineup=1 shot=face&skin=34&makeup=01000400000000000000000000030&hair=bald&lineup=1 shot=face&skin=3&makeup=01000400000000000000000000002&hair=bald&lineup=1 shot=eyetile&skin=3&makeup=01000400000000000000000000300&hair=bald&lineup=1

## Screenshots

![shot-eyetile-skin-3-makeup-01000400000000000000000000300-hair-bald](shot-eyetile-skin-3-makeup-01000400000000000000000000300-hair-bald.jpg)

*shot-eyetile-skin-3-makeup-01000400000000000000000000300-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000002-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000002-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000002-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000030-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000030-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000030-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000200-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000200-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000200-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000300-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000300-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000300-hair-bald*

![shot-face-skin-34-makeup-01000400000000000000000000030-hair-bald](shot-face-skin-34-makeup-01000400000000000000000000030-hair-bald.jpg)

*shot-face-skin-34-makeup-01000400000000000000000000030-hair-bald*

![shot-face-skin-34-makeup-01000400000000000000000000200-hair-bald](shot-face-skin-34-makeup-01000400000000000000000000200-hair-bald.jpg)

*shot-face-skin-34-makeup-01000400000000000000000000200-hair-bald*
