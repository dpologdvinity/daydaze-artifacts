# [#1625 fix(avatar): rebuild slick-pony with full source geometry and matching root cap](https://github.com/dpologdvinity/daydaze/pull/1625)

https://github.com/dpologdvinity/daydaze/pull/1625

Merged 2026-12-28 05:18 UTC as `a3821ab`. [All weeks](../../../README.md)

Issues: [#1107](https://github.com/dpologdvinity/daydaze/issues/1107)

Previous: [#1631 perf(city): merge WalkInShells proxy meshes and drop unused cityDream.set](../../2026-W53/pr-1631-perf-city-merge-walkinshells-proxy-meshe/README.md) | Next: [#1654 feat(farm): add farmhand NPC with handwritten lines at Sunny Acres](../../2026-W53/pr-1654-feat-farm-add-farmhand-npc-with-handwrit/README.md)

## What this PR did

#### Summary

Rebuilds `hair-slick-pony` (both feminine and `-m` builds + `-lo` twins) from the full `AfroPonytail` MakeHuman source mesh and original 4096×4096 texture, and fixes `hair_roots.tone()` so root caps paired with `hair_original_*` materials do not collapse to raw dark source RGB.

Fixes [#1107](https://github.com/dpologdvinity/daydaze/issues/1107)

#### Root cause

1. The shipped `hair-slick-pony*.glb` files were still the pre-restoration decimated (`RATIO = 0.55` -> 7,810 tris) flattened greyscale build using `alphaMode: BLEND`, instead of the full distinct `AfroPonytail` mesh (14,200 tris) with its original `BlenderHairCards_Afro_BaseColor.png` texture and `hair_source_coverage: true` (`alphaToCoverage`).
2. `shade_strands()` had darkened the old root cap's `COLOR_0` attribute to `0.602` mean while leaving the tail at `0.727–1.000`.
3. `hair_roots.tone()` sampled raw `hair_original_*` pixels (`0.0371` mean on `AfroPonytail`, which is the darkest original texture in the repo at `hair_source_luminance = 0.00285`). Because `sourceHairDye.ts` normalizes dyed source hair by `hairSourceMean`, letting `tone()` sample raw dark source pixels would make the root cap nearly black on dyed colors.

#### Changes

- `art/doll/blender/hair_roots.py`: skip `hair_original_*` materials in `tone()` so their root cap stays at the neutral `0.8` tone (matching existing restored caps `0.810–0.874`).
- `art/doll/blender/test_hair_roots.py`: add check verifying `tone()` returns `0.8` for a dark `hair_original_*` material.
- `scripts/optimize-doll.sh`: set `ratio=0.16` for `hair-slick-pony` / `hair-slick-pony-m` far twins so `-lo` stays below `FAR_HAIR_TRIS` (2,844).
- `public/models/doll/hair-slick-pony{,-m,-lo,-m-lo}.glb`: rebuilt with `HAIR_ONLY=slick-pony` + `scripts/optimize-doll.sh`.
- `src/game/avatar/look.ts`: mark `slick-pony` with `sourceColor: true`.
- `src/game/city/streetLook.ts`: update `"hair:slick-pony"` far-twin cost from `1697` to `2380`.

#### Triangle counts & sizes

| File | Total tris | Hair / Cap tris | Size | Notes |
| --- | --- | --- | --- | --- |
| `hair-slick-pony.glb` | 14,880 | 14,200 / 680 | 10.77 MB | Full source geometry + original 4096×4096 PNG (`hair_source_color: [#160503](https://github.com/dpologdvinity/daydaze/issues/160503)`, `hair_source_luminance: 0.00285`, `hair_source_coverage: true`) |
| `hair-slick-pony-m.glb` | 14,880 | 14,200 / 680 | 10.78 MB | Same full source geometry & original texture |
| `hair-slick-pony-lo.glb` | 2,379 | 2,272 / 107 | 71.1 KB | `qa_glb.mjs` PASS (128 px WebP, `0.17 MB` VRAM) |
| `hair-slick-pony-m-lo.glb` | 2,380 | 2,272 / 108 | 70.5 KB | `qa_glb.mjs` PASS (128 px WebP, `0.17 MB` VRAM) |

#### Verification

- `blender --background --factory-startup --python-exit-code 1 --python art/doll/blender/test_hair_roots.py`: passed
- `node art/lib/blender/qa_glb.mjs`:
  - `hair-slick-pony-lo.glb` (`--max-tris 2844 --max-materials 4`): `QA PASS` (0 degenerate, 0 NaN, 0 missingUv, maxInfluences 4, 0 unweighted)
  - `hair-slick-pony-m-lo.glb` (`--max-tris 2844 --max-materials 4`): `QA PASS`
  - `hair-slick-pony.glb` (`--max-tris 20000 --max-materials 4`): clean geometry & rig (only flags are the preserved 4096×4096 source texture / 90.7 MB VRAM per `AGENTS.md` hair-quality rule)
- `node --experimental-strip-types --test src/game/hairModels.test.ts src/game/city/budget.test.ts src/game/avatar/look.test.ts`: passed
- `ruff check art/doll/blender/hair_roots.py art/doll/blender/test_hair_roots.py`: All checks passed
- `prettier` + `eslint` on touched TS files: 0 errors
- Rendered local Blender Cycles before/after sheet (`side`, `back`, `3q`) for `old_pink`, `new_pink`, and `new_orig`.

#### Visual note for screenshot review

In `new_orig` (`#160503`), cap and tail match cleanly with full strand volume and no temple gaps. In `AfroPonytail`'s original `BlenderHairCards_Afro_BaseColor.png`, the straight/cap UV column averages linear luminance `0.00180` while the wavy/tail column averages `0.00416` (`2.3×` brighter) and wispy strands average `0.00760`, relative to overall `hair_source_luminance = 0.00285`. Because `sourceHairDye.ts` divides linear luminance by `hairSourceMean` directly (unclamped), dyed colors (especially bright pink) still render the tail brighter than the cap. Kept the original texture verbatim and left `sourceHairDye.ts` unchanged to avoid affecting all other `hair_original_*` styles; please check the PR screenshots to decide if a dark-source dye curve follow-up is wanted.

Shots: hair-women-1 hair-women-1-back hair-close-women-back

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1625-fix-slick-back-pony-1107/README.md)

## Screenshots

**hair-close-women-back**

| Before | After |
| --- | --- |
| <a href="hair-close-women-back-before.jpg"><img src="hair-close-women-back-before.jpg" width="320" alt="hair-close-women-back"></a> | <a href="hair-close-women-back.jpg"><img src="hair-close-women-back.jpg" width="320" alt="hair-close-women-back"></a> |

![hair-women-1-back](hair-women-1-back.jpg)

*hair-women-1-back*

![hair-women-1](hair-women-1.jpg)

*hair-women-1*
