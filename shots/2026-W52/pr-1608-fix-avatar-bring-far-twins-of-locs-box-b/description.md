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