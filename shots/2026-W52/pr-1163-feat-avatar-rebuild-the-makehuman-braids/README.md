# [#1163 feat(avatar): rebuild the MakeHuman braids and culturalibre hair with their own textures](https://github.com/dpologdvinity/daydaze/pull/1163)

https://github.com/dpologdvinity/daydaze/pull/1163

Merged 2026-12-21 20:40 UTC as `37afe48`. [All weeks](../../../README.md)

Issues: [#1126](https://github.com/dpologdvinity/daydaze/issues/1126), [#1156](https://github.com/dpologdvinity/daydaze/issues/1156)

Previous: [#1161 feat(avatar): keep a refit hair's own textures; hime-cut and straight-bangs at full detail](../../2026-W52/pr-1161-feat-avatar-keep-a-refit-hair-s-own-text/README.md) | Next: [#1175 fix(avatar): level the dressing-room doll's head so the face shows](../../2026-W52/pr-1175-fix-avatar-level-the-dressing-room-doll/README.md)

## What this PR did

Rebuilds three MakeHuman community hairstyles at full detail with their own textures, and adds two more, through an opt-in path in `art/doll/blender/doll_hair.py` (`SOURCE_TEXTURES`). Part of [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

| Style (id) | Label | Source | Near tris (f / m) | Far twin |
| --- | --- | --- | --- | --- |
| `pigtails` | Twin braids (was "Side braid", which it isn't) | `elvs_double_mh_braid`, Elvaerwyn, CC0 | 10,546 | 2,108 |
| `fishtail` | French braid | `elvs_french_braid_variation`, Elvaerwyn, CC0 | 8,832 | 1,765 |
| `layered-long` | Layered waves | `culturalibre_hair_17`, culturalibre after miccall, CC-BY | 14,072 (was decimated to 0.6) | 2,776 |
| `messy-french-braid` (new) | Messy French braid | `elvs_unkempt_french_braid`, Elvaerwyn, CC0 | 8,880 | 1,775 |
| `spiky-pony` (new) | Spiky high pony | `culturalibre_hair_13`, culturalibre after ucupumar (BlendSwap 15262), CC-BY | 16,171 | 2,585 |

Tri counts include the ~680-triangle root cap. Only `spiky-pony` is decimated: the sculpt is 34,425 triangles, kept at 0.45, and the renders look the same as the full mesh. Its far twin is simplified to 0.16 instead of 0.2 (`scripts/optimize-doll.sh`), so it stays under the 2,844 triangles the street budget prices for far hair. That figure is now `FAR_HAIR_TRIS` in `src/game/city/budget.ts`, and a new test in `budget.test.ts` holds every shipped `hair-*-lo` file to it. Locs, box braids and braided crown curls were already over it on `main`; they are listed as known exceptions until [#1167](https://github.com/dpologdvinity/daydaze/issues/1167) rebuilds them.

How the textures are kept:
- Every triangle. The diffuse goes through `refit_hair.grey_atlas` at full detail, not under the old 0.12/0.35 contrast caps. The material stays cut-out (glTF BLEND), like every other community style. The client (`HumanDoll.tsx` `hairMaterial`) gives hair its strand shine only on cut-out maps, so this keeps the shine `pigtails` and `layered-long` already had. The root-to-tip vertex shading is skipped, because the light is already painted into the textures.
- The braid01 texture behind the three braids is near-black, with broad painted highlight bands. Under a light tint those bands turned into camouflage blotches, so `proxies.flatten_light` (new, self-check `art/doll/blender/test_flatten_light.py`) divides out light coarser than 16 texels and caps the remaining log spread at 0.35. Strand and braid detail stays.
- There are no normal maps: these sources ship only a diffuse. `culturalibre_hair_13`'s red hair tie is greyed with the rest, so it tints with the hair.

License: the three Elvaerwyn `.mhclo` headers say AGPL3 with "author Unknown". That is MakeClothes' default export text. The pack metadata (`hair01.json`, the author's own listing) says CC0, and the credits follow it. culturalibre 13 and 17 are CC-BY in both places; 13 credits ucupumar as the original author.

`fetch_makehuman.sh` extracts the two new folders (marker bumped to `.community-3`). Found while doing this: `butterfly` and `layered-long` are the same asset (same uuid), filed as [#1157](https://github.com/dpologdvinity/daydaze/issues/1157).

Closes [#1156](https://github.com/dpologdvinity/daydaze/issues/1156)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
