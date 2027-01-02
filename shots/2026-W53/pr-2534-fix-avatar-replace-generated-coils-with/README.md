# [#2534 fix(avatar): replace generated Coils with full-quality source hair](https://github.com/dpologdvinity/daydaze/pull/2534)

https://github.com/dpologdvinity/daydaze/pull/2534

Merged 2027-01-02 15:35 UTC as `c9d12df`. [All weeks](../../../README.md)

Issues: [#1103](https://github.com/dpologdvinity/daydaze/issues/1103), [#1147](https://github.com/dpologdvinity/daydaze/issues/1147)

Previous: [#2617 fix(avatar): fill distant eye sockets with lightweight skinned eyes](../../2026-W53/pr-2617-fix-avatar-fill-distant-eye-sockets-with/README.md) | Next: [#2367 feat(avatar): expand swim and lounge wardrobe and improve posed fits](../../2026-W53/pr-2367-feat-avatar-expand-swim-and-lounge-wardr/README.md)

## What this PR did

Replaces the generated Coils hair with MotionStudioArts' CC-BY 4.0 Black Short Hairs Fuzzy v2 and keeps the saved-look ID `coils`. Both body types retain all 241,266 authored source triangles (including the original 1,242-triangle scalp), authored normals and original texture images. The five retained source images are byte-identical; packed occlusion is pixel-identical and the roughness channel is the source gloss factor converted to 246/255. Both distant twins are 2,802 triangles, keeping the authored scalp at the crowd budget. The 1024 px texture-only twins preserve all source geometry, and the source black remains a selectable color.

Closes [#1103](https://github.com/dpologdvinity/daydaze/issues/1103)
Refs [#1147](https://github.com/dpologdvinity/daydaze/issues/1147)

## Screenshots

![coils-dye](coils-dye.jpg)

*coils-dye*

![coils-f-angle](coils-f-angle.jpg)

*coils-f-angle*

![coils-far](coils-far.jpg)

*coils-far*

![coils-m-angle](coils-m-angle.jpg)

*coils-m-angle*

![coils-near](coils-near.jpg)

*coils-near*
