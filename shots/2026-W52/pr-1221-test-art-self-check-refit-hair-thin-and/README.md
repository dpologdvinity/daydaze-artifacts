# [#1221 test(art): self-check refit\_hair thin and in\_boxes, tidy option notes](https://github.com/dpologdvinity/daydaze/pull/1221)

https://github.com/dpologdvinity/daydaze/pull/1221

Merged 2026-12-22 05:46 UTC as `bd2152a`. [All weeks](../../../README.md)

Issues: [#1139](https://github.com/dpologdvinity/daydaze/issues/1139)

Previous: [#1210 fix(speedway): derive car roll and pitch from full bankHeight gradient](../../2026-W52/pr-1210-fix-speedway-derive-car-roll-and-pitch-f/README.md) | Next: [#1196 feat(avatar): add brushed-up crop hairstyle](../../2026-W52/pr-1196-feat-avatar-add-brushed-up-crop-hairstyl/README.md)

## What this PR did

Adds `art/doll/blender/test_refit_hair.py` matching `test_hair_roots.py` to verify `in_boxes()` keeps only one of two separate cubes and `thin()` is deterministic for a fixed seed.

Updates `refit_hair.py` option comments:
- `lift:` uses American spelling (`meters`).
- `boxes:` notes that it filters kept pieces only, not `head`/`ref` meshes used for fitting.

Closes [#1139](https://github.com/dpologdvinity/daydaze/issues/1139)

#### Summary by Sourcery

Tests:
- Add a Blender self-check covering `in_boxes()` selection and `thin()` determinism for a fixed seed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1221-test-refit-hair-1139/README.md)

## Screenshots

**doll-straight-jeans-boots**

| Before | After |
| --- | --- |
| <a href="doll-straight-jeans-boots-before.jpg"><img src="doll-straight-jeans-boots-before.jpg" width="320" alt="doll-straight-jeans-boots"></a> | <a href="doll-straight-jeans-boots.jpg"><img src="doll-straight-jeans-boots.jpg" width="320" alt="doll-straight-jeans-boots"></a> |

**doll-wear-men**

| Before | After |
| --- | --- |
| <a href="doll-wear-men-before.jpg"><img src="doll-wear-men-before.jpg" width="320" alt="doll-wear-men"></a> | <a href="doll-wear-men.jpg"><img src="doll-wear-men.jpg" width="320" alt="doll-wear-men"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

**jewelry-sets-men**

| Before | After |
| --- | --- |
| <a href="jewelry-sets-men-before.jpg"><img src="jewelry-sets-men-before.jpg" width="320" alt="jewelry-sets-men"></a> | <a href="jewelry-sets-men.jpg"><img src="jewelry-sets-men.jpg" width="320" alt="jewelry-sets-men"></a> |
