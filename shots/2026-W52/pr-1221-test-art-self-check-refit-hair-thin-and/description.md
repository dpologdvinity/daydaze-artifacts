Adds `art/doll/blender/test_refit_hair.py` matching `test_hair_roots.py` to verify `in_boxes()` keeps only one of two separate cubes and `thin()` is deterministic for a fixed seed.

Updates `refit_hair.py` option comments:
- `lift:` uses American spelling (`meters`).
- `boxes:` notes that it filters kept pieces only, not `head`/`ref` meshes used for fitting.

Closes [#1139](https://github.com/dpologdvinity/daydaze/issues/1139)

#### Summary by Sourcery

Tests:
- Add a Blender self-check covering `in_boxes()` selection and `thin()` determinism for a fixed seed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1221-test-refit-hair-1139/README.md)