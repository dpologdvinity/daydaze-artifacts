# [#2323 feat(avatar): add source-textured coily crop](https://github.com/dpologdvinity/daydaze/pull/2323)

https://github.com/dpologdvinity/daydaze/pull/2323

Merged 2027-01-02 00:27 UTC as `422d314`. [All weeks](../../../README.md)

Issues: [#1143](https://github.com/dpologdvinity/daydaze/issues/1143)

Previous: [#2320 fix(avatar): restore the final VP21 source hair fits](../../2026-W53/pr-2320-fix-avatar-restore-the-final-vp21-source/README.md) | Next: [#2324 feat(avatar): add source-textured Choppy Layers](../../2026-W53/pr-2324-feat-avatar-add-source-textured-choppy-l/README.md)

## What this PR did

Refs [#1143](https://github.com/dpologdvinity/daydaze/issues/1143).

Add ComfDespL's Coily Crop on both dolls. The close-up models keep all 1,552 source triangles, the authored unlit cutout material, and the original 4096 × 8192 texture dimensions. Fitting removes the extra scalp overlay at the forehead. The Original swatch and the regular dyes use the same source map. The 1024 px texture twins retain all near geometry, and crowd models use 309 triangles.

The original PNG is 70,604,116 bytes. Full-resolution quality-90 WebP brings each high-detail GLB to about 24.9 MB for the 25 MiB deployment limit. Alpha matches the original pixel for pixel. The untouched CC-BY original and checksums are on `original-assets`.

## Screenshots

![cc-dye](cc-dye.jpg)

*cc-dye*

![cc-far](cc-far.jpg)

*cc-far*

![cc-near](cc-near.jpg)

*cc-near*
