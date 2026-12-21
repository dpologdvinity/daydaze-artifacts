# [#1161 feat(avatar): keep a refit hair's own textures; hime-cut and straight-bangs at full detail](https://github.com/dpologdvinity/daydaze/pull/1161)

https://github.com/dpologdvinity/daydaze/pull/1161

Merged 2026-12-21 17:47 UTC as `2a5f211`. [All weeks](../../../README.md)

Issues: [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)

Previous: [#1153 fix(city): park wildlife count no longer waits on the animals' models](../../2026-W52/pr-1153-fix-city-park-wildlife-count-no-longer-w/README.md) | Next: [#1163 feat(avatar): rebuild the MakeHuman braids and culturalibre hair with their own textures](../../2026-W52/pr-1163-feat-avatar-rebuild-the-makehuman-braids/README.md)

## What this PR did

First slice of [#1127](https://github.com/dpologdvinity/daydaze/issues/1127): the shared opt-in **keep source textures** path that 11 other hair agents are waiting on, plus the first two miccall styles rebuilt with it. The other six miccall styles and the [#1109](https://github.com/dpologdvinity/daydaze/issues/1109) fixes come in a second PR.

- `refit_hair.py` gets `"textures": True`. It keeps the image feeding Base Color, through any nodes in between (Blender 5.3's importer already wires a spec-gloss `diffuseTexture` there), grayed by `grey_atlas` so hair color tints it. It keeps the alpha only if any texel has some (otherwise the material is opaque: no cut-out, no strand shine), and the normal map (exported as `normalTexture`). Every triangle stays unless `tris` is set, and `doll_hair._finish` adds no root-to-tip vertex shading over the baked light. A normal map with no color map gets a plain white one (one per map).
- The client's hair material (`HumanDoll.tsx`) now carries the source's `normalMap` and its `normalScale` (`hairNormal.ts`): three's GLTFLoader sets `y = -1` on our tangent-less GLBs, and a fresh material's default would flip the bumps.
- `_maps` takes the base color only from what feeds Base Color (another image can be the importer's occlusion map) and reports whether Alpha is linked, so an OPAQUE source's leftover texel alpha doesn't make a cut-out.
- **Note:** `_maps` replaces `_image_of` for every refit style, so other refit styles may change slightly when they are next rebuilt (their shipped GLBs are untouched here).
- **hime-cut** and **straight-bangs**: the whole sculpt (2,865 and 4,696 triangles; they were decimated and blended before) with miccall's own baked color texture, opaque, lifted 3 mm off the brow (`lift`). Both bodies, `-lo` twins (708 and about 1k triangles), hair anchors, and closet tiles (these styles had none). The textures are 512 px WebP, the source's own size.
- The credit text in `docs/assets.md` and `credits.ts` is updated (same source).

Source check: the Sketchfab glTF and the `.blend` copy carry the same eight 512 px RGB textures (no alpha, no normal maps), so the glTF is used.

Refs [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)

## Screenshots

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
