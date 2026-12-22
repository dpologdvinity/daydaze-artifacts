# [#1186 feat(avatar): split lab meshes into pieces to move and resize](https://github.com/dpologdvinity/daydaze/pull/1186)

https://github.com/dpologdvinity/daydaze/pull/1186

Merged 2026-12-22 00:35 UTC as `7140505`. [All weeks](../../../README.md)

Previous: [#1179 feat(avatar): freeze the dressing-room doll's pose with a button](../../2026-W52/pr-1179-feat-avatar-freeze-the-dressing-room-dol/README.md) | Next: [#1123 feat(avatar): archive four hairstyles beyond saving](../../2026-W52/pr-1123-feat-avatar-archive-four-hairstyles-beyo/README.md)

## What this PR did

Owner wants to split hair or clothes into parts and move/resize them in the Character Lab. With a mesh selected, **Split: loose pieces** cuts it into its disconnected islands (hair cards, bows, straps) and **Split: body regions** cuts a skinned mesh by the bone each vertex follows most (torso, arms, legs...). Every piece is a mesh of its own in the mesh list, with the existing move/rotate/resize, color and hide controls; **Merge the pieces back** undoes it.

- `splitGeometry.ts`: pure triangle partition and extraction (welded islands, capped at 32 pieces; regions from bone names; morph targets carried over; refuses multi-material or unskinned meshes)
- `AppearanceEdits.register` builds the pieces (a `SkinnedMesh` per piece sharing the skeleton, material and morph arrays), hides the source, and appends pieces after the part's own meshes so existing mesh keys stay put
- New optional `splits` field in the appearance settings (validated in `cleanAppearance`, omitted when empty, so the committed `appearance.json` is unchanged); the doll applies it like the other edits
- `HumanDoll`: a garment with a split now counts as edited, so it is not merged into the shared draw call

## Screenshots

![plaza](plaza.jpg)

*plaza*
