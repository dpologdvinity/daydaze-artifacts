# [#1616 fix(avatar): improve tall boot clearance under existing garments](https://github.com/dpologdvinity/daydaze/pull/1616)

https://github.com/dpologdvinity/daydaze/pull/1616

Merged 2026-12-28 01:23 UTC as `61d79f4`. [All weeks](../../../README.md)

Issues: [#1417](https://github.com/dpologdvinity/daydaze/issues/1417)

Previous: [#1617 feat(city): register Little Manila plaza spec, luminaire, and bandstand](../../2026-W52/pr-1617-feat-city-register-little-manila-plaza-s/README.md) | Next: [#1606 perf(city): cull occluded city detail inside walk-ins on low tier](../../2026-W53/pr-1606-perf-city-cull-occluded-city-detail-insi/README.md)

## What this PR did

Closes [#1417](https://github.com/dpologdvinity/daydaze/issues/1417)
Shots: auto

#### Summary
- Replaced the calf-clamped ray origins in `art/doll/blender/doll_outfits.py` (`into_shoes`) with horizontal `leg_rays()` that follow the thigh axis (`UpLeg -> Leg`) above the knee and the calf axis (`Leg -> Foot`) below it. This eliminates the upper-thigh poke-through on thigh-high boots (`heroine-boots-1`) under mini skirts and dresses (`black-mini`, `satin-mini`, `denim-mini`, `pencil-skirt`, `midi-skirt`, `maxi-skirt`, `hoodie-dress`, `cocktail-dress`, `shift-dress`, `sequin-gown`, `tube-dress`) and removes the diagonal back-hem flap on `black-mini`.
- Added `clear_boot_points()` alongside `over_shoe()` so sparse garment faces clear sharp boot peaks and flared cuff rims missed by garment-only vertex rays, while clamping non-skirt trouser inner-thigh pushes short of the midline so legs stay separated.
- Added `FLARED_BOOTS = ("hero-boots-5", "hero-boots-4", "heroine-boots-2", "pirate-boots")` so non-skirt trousers without legs bridged across the midline well below the boot top (`< top - 0.15`) tuck cleanly inside broad flared cuffs, with a sparse-edge midpoint pass in `tuck_shaft()` so long vertical trouser spans stay inside the shaft wall.
- Classified `Bottom_pencil-skirt` as a skirt in `into_shoes` so it clears boots instead of tucking.
- Refit and re-optimized 20 affected bottom/dress assets (80 GLBs across female/male and near/`-lo`) against the 7 tall/flared boots (`heroine-boots-1`, `hero-boots-5`, `hero-boots-4`, `heroine-boots-2`, `pirate-boots`, `foldover-boots`, `winter-boots`). Total size delta: `11.61 MB -> 11.70 MB (+0.09 MB)`.
- Added regression tests in `art/doll/blender/test_outfits.py` for horizontal thigh `leg_rays`, `clear_boot_points`, `FLARED_BOOTS` skirt vs trouser behavior, sparse-edge `tuck_shaft` refinement, midline-bridged culotte skipping, and the inner-thigh midline clamp.

#### Note on skin/body/hair
- Only garment `in_<shoe>` shape keys changed. No body/skin, shoe, or hair GLBs were modified.
- Because the `shoes01_cc0` sources for `hero-boots-*`, `heroine-boots-*`, and `pirate-boots` are not present in local `art/doll/blender/.cache/mhassets/`, the 80 garment GLBs were refitted directly via `doll_outfits.into_shoes()` against the shipped `shoes-*.glb` meshes (including their `plus`/`curvy`/`athletic` shape keys) and re-optimized with `scripts/optimize-doll.sh`.

#### Verification
- `/snap/bin/blender --background --factory-startup --python-exit-code 1 --python art/doll/blender/test_outfits.py` -> `test_outfits: ok`
- `ruff check art/doll/blender/doll_outfits.py art/doll/blender/test_outfits.py` -> `All checks passed!`
- `node --experimental-strip-types --test src/game/footwear.test.ts src/client/avatar/human/bodyAssets.test.ts` -> `14/14 pass`
- `gltf-transform validate` across all 80 updated GLBs -> `80/80` report `No errors found.` (only pre-existing `NODE_SKINNED_MESH_NON_ROOT` warning and `EXT_meshopt_compression` info)
- Visual verification with Blender Workbench front/side/back renders confirmed:
  - `bottom-black-mini` + `heroine-boots-1` (female, male, `-lo`, and bare-leg basis) clean with zero poke-through or back flap
  - `bottom-satin-mini`, `bottom-denim-mini`, `bottom-pencil-skirt`, `bottom-midi-skirt`, `dress-hoodie-dress` + `heroine-boots-1` clean
  - `bottom-cargo-pants-m`, `bottom-floral-pants` (female & male), `bottom-scrub-pants`, `bottom-pajama-pants-m` + `hero-boots-5` cleanly tucked inside flared cuffs
  - `bottom-cargo-pants-m` + `pirate-boots`, `bottom-floral-pants` + `hero-boots-4`, `bottom-pencil-skirt` + `hero-boots-5`, `bottom-wide-leg-pants` + `hero-boots-5` clean with zero tearing or poke-through
  - `bottom-cargos-m` + `heroine-boots-1` and `bottom-floral-pants` + `heroine-boots-1` legs separated with zero poke-through

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1616-fix-tall-boot-clearance-1417/README.md)

## Screenshots

**doll-bottoms-men**

| Before | After |
| --- | --- |
| <a href="doll-bottoms-men-before.jpg"><img src="doll-bottoms-men-before.jpg" width="320" alt="doll-bottoms-men"></a> | <a href="doll-bottoms-men.jpg"><img src="doll-bottoms-men.jpg" width="320" alt="doll-bottoms-men"></a> |

**doll-wear-mix**

| Before | After |
| --- | --- |
| <a href="doll-wear-mix-before.jpg"><img src="doll-wear-mix-before.jpg" width="320" alt="doll-wear-mix"></a> | <a href="doll-wear-mix.jpg"><img src="doll-wear-mix.jpg" width="320" alt="doll-wear-mix"></a> |

![item-bottom-black-mini-front](item-bottom-black-mini-front.jpg)

*item-bottom-black-mini-front*

![item-bottom-black-mini-m-front](item-bottom-black-mini-m-front.jpg)

*item-bottom-black-mini-m-front*

![item-bottom-cargo-pants-front](item-bottom-cargo-pants-front.jpg)

*item-bottom-cargo-pants-front*

![item-bottom-cargo-pants-m-front](item-bottom-cargo-pants-m-front.jpg)

*item-bottom-cargo-pants-m-front*
