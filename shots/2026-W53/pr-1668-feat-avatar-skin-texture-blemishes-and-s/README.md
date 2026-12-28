# [#1668 feat(avatar): skin texture, blemishes and scars](https://github.com/dpologdvinity/daydaze/pull/1668)

https://github.com/dpologdvinity/daydaze/pull/1668

Merged 2026-12-28 14:34 UTC as `05b4d38`. [All weeks](../../../README.md)

Issues: [#1193](https://github.com/dpologdvinity/daydaze/issues/1193), [#1666](https://github.com/dpologdvinity/daydaze/issues/1666)

Previous: [#1648 feat(art): add Meshy decor to Pride parade float](../../2026-W53/pr-1648-feat-art-add-meshy-decor-to-pride-parade/README.md) | Next: [#1676 feat(avatar): 1024 px hair texture twins for the low model detail](../../2026-W53/pr-1676-feat-avatar-1024-px-hair-texture-twins-f/README.md)

## What this PR did

From [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) (face likeness): every doll's skin was equally smooth. Three more paint choices in the Makeup tab's Skin details group:

- **Skin texture**: smooth, soft pores, visible pores (more of the baked pore detail plus a fine grain on the nose, the cheeks beside it, the forehead and the chin).
- **Blemishes**: a few, some, or a breakout of small reddened spots on the forehead, cheeks and chin, the same scatter for the same face, bigger ones with a paler head.
- **Scar**: a thin pale line with a faint shadow, through one brow, on a cheek, on the chin or through the upper lip.

Each is a makeup part appended to the code (index 0 = the current look), so saved codes decode unchanged.

Stacked on [#1665](https://github.com/dpologdvinity/daydaze/issues/1665) (base `feat/skin-details`), which is stacked on [#1662](https://github.com/dpologdvinity/daydaze/issues/1662); GitHub retargets as each merges.

Closes [#1666](https://github.com/dpologdvinity/daydaze/issues/1666). Refs [#1193](https://github.com/dpologdvinity/daydaze/issues/1193).

Shots: shot=face&skin=3&makeup=01000400000000000000000000000200&hair=bald&lineup=1 shot=face&skin=34&makeup=01000400000000000000000000000200&hair=bald&lineup=1 shot=face&skin=3&makeup=01000400000000000000000000000030&hair=bald&lineup=1 shot=face&skin=34&makeup=01000400000000000000000000000030&hair=bald&lineup=1 shot=face&skin=3&makeup=01000400000000000000000000000002&hair=bald&lineup=1 shot=eyetile&skin=3&makeup=01000400000000000000000000000001&hair=bald&lineup=1 shot=eyetile&skin=34&makeup=01000400000000000000000000000200&hair=bald&lineup=1

## Screenshots

![shot-eyetile-skin-3-makeup-01000400000000000000000000000001-hair-bald](shot-eyetile-skin-3-makeup-01000400000000000000000000000001-hair-bald.jpg)

*shot-eyetile-skin-3-makeup-01000400000000000000000000000001-hair-bald*

![shot-eyetile-skin-34-makeup-01000400000000000000000000000200-hair-bald](shot-eyetile-skin-34-makeup-01000400000000000000000000000200-hair-bald.jpg)

*shot-eyetile-skin-34-makeup-01000400000000000000000000000200-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000002-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000002-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000002-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000030-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000030-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000030-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000200-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000200-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000200-hair-bald*

![shot-face-skin-34-makeup-01000400000000000000000000000030-hair-bald](shot-face-skin-34-makeup-01000400000000000000000000000030-hair-bald.jpg)

*shot-face-skin-34-makeup-01000400000000000000000000000030-hair-bald*

![shot-face-skin-34-makeup-01000400000000000000000000000200-hair-bald](shot-face-skin-34-makeup-01000400000000000000000000000200-hair-bald.jpg)

*shot-face-skin-34-makeup-01000400000000000000000000000200-hair-bald*
