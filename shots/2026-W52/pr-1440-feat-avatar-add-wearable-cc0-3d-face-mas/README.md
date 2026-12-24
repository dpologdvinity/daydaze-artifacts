# [#1440 feat(avatar): add wearable CC0 3D face mask mesh (#1363)](https://github.com/dpologdvinity/daydaze/pull/1440)

https://github.com/dpologdvinity/daydaze/pull/1440

Merged 2026-12-24 07:14 UTC as `8214d06`. [All weeks](../../../README.md)

Issues: [#1363](https://github.com/dpologdvinity/daydaze/issues/1363)

Previous: [#1465 fix(art): preserve fitted jacket seam precision in meshopt](../../2026-W52/pr-1465-fix-art-preserve-fitted-jacket-seam-prec/README.md) | Next: [#1483 feat(audio): play a recorded shop checkout cue](../../2026-W52/pr-1483-feat-audio-play-a-recorded-shop-checkout/README.md)

## What this PR did

Closes [#1363](https://github.com/dpologdvinity/daydaze/issues/1363). Fits the CC0 MakeHuman medical mouth protection mesh (Joel Palmius) onto both female and male doll rigs (205 KB each, 139 verts / 102 faces, 512px diffuse + normal maps, bound to `mixamorig:Head`), adds `FaceMask.tsx`, wires optional `masked` prop on `HumanDoll`, and credits the asset in `docs/assets.md` and `src/game/credits.ts`. Ready to connect directly to `coldDesk.cold.masked` once PR [#1360](https://github.com/dpologdvinity/daydaze/issues/1360) merges.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1440-feat-face-mask/README.md)

## Screenshots

**doll-wear-men**

| Before | After |
| --- | --- |
| <a href="doll-wear-men-before.jpg"><img src="doll-wear-men-before.jpg" width="320" alt="doll-wear-men"></a> | <a href="doll-wear-men.jpg"><img src="doll-wear-men.jpg" width="320" alt="doll-wear-men"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
