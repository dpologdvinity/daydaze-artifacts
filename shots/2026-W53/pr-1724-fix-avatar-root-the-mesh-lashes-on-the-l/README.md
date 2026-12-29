# [#1724 fix(avatar): root the mesh lashes on the lid margin](https://github.com/dpologdvinity/daydaze/pull/1724)

https://github.com/dpologdvinity/daydaze/pull/1724

Merged 2026-12-29 02:56 UTC as `130eb66`. [All weeks](../../../README.md)

Issues: [#1678](https://github.com/dpologdvinity/daydaze/issues/1678)

Previous: [#1713 feat(garden): reward first bouquets and share displays with visitors](../../2026-W53/pr-1713-feat-garden-reward-first-bouquets-and-sh/README.md) | Next: [#2162 fix(amusement-park): tilt Super Slide chain-lift rail toward tower](../../2026-W53/pr-2162-fix-amusement-park-tilt-super-slide-chai/README.md)

## What this PR did

The mesh lash strands from [#1658](https://github.com/dpologdvinity/daydaze/issues/1658) now root on the lid margin and leave it like real lashes. The owner said the lashes should align to the water line better. Refs [#1678](https://github.com/dpologdvinity/daydaze/issues/1678).

Root cause: the old fit snapped each strand to the nearest point of the helper lid line in 3D and swung the whole strand up by a global angle. The margin finder itself was right (it matches the real eyelid opening within 0.1 mm on both bodies). The nearest-point match left a bare gap over the lid apex, and the global swing sent strands straight up like a comb. Strands now match the lid line by x, root on the margin (sunk 0.4 mm into the lid), and leave along the eyeball normal tilted up 35 to 36 degrees with a fan toward the outer corner. Past the outer corner the root slides back to the last x with a margin. Specks at the inner corner, where the margin turns down, are dropped.

Triangles: natural 6732 (was 6876), wispy 9792 (9828), thick 13824 (13968) on the women; natural 6624, wispy 9720, thick 13608 on the men. Lengths, widths, densities and shape keys are unchanged.

## Screenshots

![shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000-men-1](shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000-men-1.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000-men-1*

![shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000](shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000006000000000000000000*

![shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000-men-1](shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000-men-1.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000-men-1*

![shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000](shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000007000000000000000000*

![shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000-men-1](shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000-men-1.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000-men-1*

![shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000](shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000.jpg)

*shot-eyetile-hair-bald-makeup-01000400000000008000000000000000000*
