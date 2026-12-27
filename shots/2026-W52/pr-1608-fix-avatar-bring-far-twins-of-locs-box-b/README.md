# [#1608 fix(avatar): bring far twins of locs, box braids and braided crown curls within far-hair budget](https://github.com/dpologdvinity/daydaze/pull/1608)

https://github.com/dpologdvinity/daydaze/pull/1608

Merged 2026-12-27 22:15 UTC as `692db0f`. [All weeks](../../../README.md)

Issues: [#1167](https://github.com/dpologdvinity/daydaze/issues/1167)

Previous: [#1613 feat(city): add upcoming rotating car meet schedule board](../../2026-W52/pr-1613-feat-city-add-upcoming-rotating-car-meet/README.md) | Next: [#1609 feat(city): make the storm event look like a thunderstorm](../../2026-W52/pr-1609-feat-city-make-the-storm-event-look-like/README.md)

## What this PR did

Closes [#1167](https://github.com/dpologdvinity/daydaze/issues/1167)

Shots: hair-women-1 hair-men-1 hair-women-1-back hair-men-1-back hair-close-women-back hair-close-men-back

#### Summary
- **Braided crown curls (`public/models/doll/`, shipped)**: set `ratio=0.19` in `scripts/optimize-doll.sh` for `hair-crown-braid-curls` and `hair-crown-braid-curls-m` and rebuilt only their `-lo` twins (`2,856` → `2,712` triangles, near GLBs untouched).
- **Locs and box braids (`archive/hair/models/`, archived — not shipped)**: added `steps` parameter to `plaits()` and hand-made `box_braids_lo` / `locs_lo` (`@lo`) twins (`count=48, steps=6, sides=4`, wider radius to hold silhouette) in `art/doll/blender/doll_hair.py`, rebuilt and replaced only their `-lo` twins in `archive/hair/models/` (near GLBs untouched).
- **Budget test (`src/game/city/budget.test.ts`)**: removed the temporary `over` exception regex from `"no hairstyle's far twin costs more than the street budget prices"`.

#### Triangle Counts (`FAR_HAIR_TRIS = 2,844`)
| File | Location | Before | After | Parts | Size |
| --- | --- | ---: | ---: | ---: | ---: |
| `hair-locs-lo.glb` | `archive/hair/models/` | 7,561 | 2,668 | 1 | 34 KB |
| `hair-locs-m-lo.glb` | `archive/hair/models/` | 7,562 | 2,672 | 1 | 34 KB |
| `hair-box-braids-lo.glb` | `archive/hair/models/` | 5,326 | 2,668 | 1 | 34 KB |
| `hair-box-braids-m-lo.glb` | `archive/hair/models/` | 5,326 | 2,672 | 1 | 34 KB |
| `hair-crown-braid-curls-lo.glb` | `public/models/doll/` | 2,856 | 2,712 | 2 | 96 KB |
| `hair-crown-braid-curls-m-lo.glb` | `public/models/doll/` | 2,856 | 2,712 | 2 | 98 KB |

No near hair GLBs were modified.

#### Verification
- `gltf-transform validate`: 0 errors across all 6 rebuilt `-lo.glb` files.
- Blender Workbench front/back side-by-side renders inspected against near meshes (matching silhouettes; `crown-braid-curls-lo` visually matches near mesh).
- `node --experimental-strip-types --test src/game/city/budget.test.ts src/game/hairModels.test.ts`: 35/35 passed.
- `ruff check art/doll/blender/doll_hair.py`: passed.
- `prettier --check src/game/city/budget.test.ts`: passed.
- Pre-commit (`gitleaks`, `prettier`) and pre-push (`eslint`) hooks passed.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1608-fix-far-hair-budget-1167/README.md)

## Screenshots

![hair-close-men-back](hair-close-men-back.jpg)

*hair-close-men-back*

**hair-close-women-back**

| Before | After |
| --- | --- |
| <a href="hair-close-women-back-before.jpg"><img src="hair-close-women-back-before.jpg" width="320" alt="hair-close-women-back"></a> | <a href="hair-close-women-back.jpg"><img src="hair-close-women-back.jpg" width="320" alt="hair-close-women-back"></a> |

![hair-men-1-back](hair-men-1-back.jpg)

*hair-men-1-back*

**hair-men-1**

| Before | After |
| --- | --- |
| <a href="hair-men-1-before.jpg"><img src="hair-men-1-before.jpg" width="320" alt="hair-men-1"></a> | <a href="hair-men-1.jpg"><img src="hair-men-1.jpg" width="320" alt="hair-men-1"></a> |

**hair-women-1-back**

| Before | After |
| --- | --- |
| <a href="hair-women-1-back-before.jpg"><img src="hair-women-1-back-before.jpg" width="320" alt="hair-women-1-back"></a> | <a href="hair-women-1-back.jpg"><img src="hair-women-1-back.jpg" width="320" alt="hair-women-1-back"></a> |

![hair-women-1](hair-women-1.jpg)

*hair-women-1*
