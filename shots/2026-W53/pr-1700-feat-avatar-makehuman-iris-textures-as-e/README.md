# [#1700 feat(avatar): MakeHuman iris textures as eye pattern options](https://github.com/dpologdvinity/daydaze/pull/1700)

https://github.com/dpologdvinity/daydaze/pull/1700

Merged 2026-12-29 00:14 UTC as `123be6c`. [All weeks](../../../README.md)

Issues: [#1699](https://github.com/dpologdvinity/daydaze/issues/1699)

Previous: [#1715 feat(city): add pizza and croissant displays from the food collection](../../2026-W53/pr-1715-feat-city-add-pizza-and-croissant-displa/README.md) | Next: [#1683 fix(avatar): mask the skin every garment covers instead of sinking it](../../2026-W53/pr-1683-fix-avatar-mask-the-skin-every-garment-c/README.md)

## What this PR did

Adds an **Iris pattern** choice next to the eye color. Index 0 stays the painted iris, so every saved face is unchanged. The other 43 are MakeHuman eye textures (9 system, 5 bobby_03, Mindfront, Nyloseth, 3 toon, 3 anime from the CC0 packs; 22 CC-BY novelty and fantasy sets), cropped from the two-eyeball sheets and resampled into our eyeball layout (512 px webp, iris radius 0.27, sclera `#f4ece8`, the source's own pupil kept).

- **Face code:** a trailing `^<base36 index>` after the fine letters; painted writes nothing, so old codes decode to painted and encode identically. `MAX_FACE_CODE` comment updated (52 of 64).
- **Tint rule:** on a textured iris the pixels inside the iris disc are multiplied by a per-channel gain, `chosen color / the iris's mean color`, eased 70% toward 1 and clamped to 0.35..2.5. The natural color `#6b3f22` leaves the texture as shipped. Pupil size, heterochromia and (after [#1698](https://github.com/dpologdvinity/daydaze/issues/1698)) iris size and limbal ring only change which texels are sampled, so they work unchanged.
- **Loading:** a textured iris starts as the painted iris and swaps in its image when loaded, then redraws.
- **Build:** `scripts/assets/mh-irises.mjs` (on demand, uses installed `sharp`).
- **Archive:** originals plus `.mhmat` and thumbs on `original-assets` (`makehuman/system-eyes`, `eye-materials01`, `eye-materials03`, with SOURCES.tsv and SHA256SUMS), commit 281380d0c.
- **Dressing room:** an "Iris pattern" tile row under the eye color (tiles show the texture). `?iris=<id>` on face shots.

Closes [#1699](https://github.com/dpologdvinity/daydaze/issues/1699)

## Screenshots

![shot-eyetile-hair-bald-iris-bluegreen-skin-29](shot-eyetile-hair-bald-iris-bluegreen-skin-29.jpg)

*shot-eyetile-hair-bald-iris-bluegreen-skin-29*

![shot-eyetile-hair-bald-iris-bluegreen](shot-eyetile-hair-bald-iris-bluegreen.jpg)

*shot-eyetile-hair-bald-iris-bluegreen*

![shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes-skin-29](shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes-skin-29.jpg)

*shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes-skin-29*

![shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes](shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes.jpg)

*shot-eyetile-hair-bald-iris-bobby-03-diffuse-hazel-eyes*

![shot-eyetile-hair-bald-iris-culturalibre-snake-eyes-skin-29](shot-eyetile-hair-bald-iris-culturalibre-snake-eyes-skin-29.jpg)

*shot-eyetile-hair-bald-iris-culturalibre-snake-eyes-skin-29*

![shot-eyetile-hair-bald-iris-culturalibre-snake-eyes](shot-eyetile-hair-bald-iris-culturalibre-snake-eyes.jpg)

*shot-eyetile-hair-bald-iris-culturalibre-snake-eyes*

![shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon-skin-29](shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon-skin-29.jpg)

*shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon-skin-29*

![shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon](shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon.jpg)

*shot-eyetile-hair-bald-iris-wojackowl-green-eyes-toon*
