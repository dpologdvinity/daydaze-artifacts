# [#2586 fix(hair): restore Wavy Fringe original sculpt and texture](https://github.com/dpologdvinity/daydaze/pull/2586)

https://github.com/dpologdvinity/daydaze/pull/2586

Merged 2027-01-02 15:37 UTC as `c9eb5da`. [All weeks](../../../README.md)

Issues: [#1109](https://github.com/dpologdvinity/daydaze/issues/1109), [#1126](https://github.com/dpologdvinity/daydaze/issues/1126), [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)

Previous: [#2367 feat(avatar): expand swim and lounge wardrobe and improve posed fits](../../2026-W53/pr-2367-feat-avatar-expand-swim-and-lounge-wardr/README.md) | Next: [#2587 feat(avatar): add full-quality Polybit waves and low ponytail](../../2026-W53/pr-2587-feat-avatar-add-full-quality-polybit-wav/README.md)

## What this PR did

Refs [#1127](https://github.com/dpologdvinity/daydaze/issues/1127), [#1109](https://github.com/dpologdvinity/daydaze/issues/1109), [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

Restore Miccall's Wavy fringe long on both bodies with its original full sculpt and exact original color texture. Use the source pack's shared Straight bangs head reference to preserve proportions and a whole-sculpt affine fit for forehead and rear clearance. This leaves every source triangle and its UVs intact and correctly transforms the authored normals. The original source color is selectable and the same texture can be dyed in-game.

Each near model retains all **9,317 authored triangles** and the byte-identical 512 px diffuse PNG. No generated scalp layer is needed. The distant variants have 2,700 feminine and 2,701 masculine triangles. The chosen source-color closet tile and both-body hair anchors were regenerated. The CC-BY 4.0 source is archived on `original-assets` at 274d8375f2ba113647e217df901aa209cb7a2124.

## Screenshots

![wf-f](wf-f.jpg)

*wf-f*

![wf-far](wf-far.jpg)

*wf-far*

![wf-m](wf-m.jpg)

*wf-m*

![wf-near](wf-near.jpg)

*wf-near*
