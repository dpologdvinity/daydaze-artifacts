# [#1219 feat(avatar): eight more face sliders (width, lip corners, lips, eyes, forehead, cheeks)](https://github.com/dpologdvinity/daydaze/pull/1219)

https://github.com/dpologdvinity/daydaze/pull/1219

Merged 2026-12-22 06:45 UTC as `70776b1`. [All weeks](../../../README.md)

Issues: [#762](https://github.com/dpologdvinity/daydaze/issues/762)

Previous: [#1196 feat(avatar): add brushed-up crop hairstyle](../../2026-W52/pr-1196-feat-avatar-add-brushed-up-crop-hairstyl/README.md) | Next: [#1225 feat(game): fashion show fit score, NPC verdict and fit-check prize](../../2026-W52/pr-1225-feat-game-fashion-show-fit-score-npc-ver/README.md)

## What this PR did

Eight new face sliders so a doll can look more like a real person: face width, lip corners (up is positive), upper lip and lower lip fullness separately, eye spacing, eye height, forehead height and cheek fullness. They are appended to the fine sliders in `src/game/look.ts`; the existing `lips` slider still drives both lips, and no existing slider moved.

- Face codes: the fine part grows from 6 to 14 letters. `decodeFace` accepts a shorter fine string (older saves; missing sliders are 0) and still rejects longer strings and bad letters. `encodeFace` drops trailing zero letters. A face with every slider set fits the 32-character wire limit with a catalog eye color. A custom iris color (`|#rrggbb`) plus a nonzero eye height, forehead or cheek fullness can pass 32; I did not widen the limit. Decision for the owner: raise the face field limit (a one-line change in `isLookShape`) or leave it.
- Shape keys (`art/doll/blender/build_doll.py`): MakeHuman ships head width, cheek volume and forehead height only as "decr" targets, so those keys are the negated target. It has no sideways eye target, so eye spacing is built procedurally (skin within 3 cm of each eye moves rigidly, easing out to 8 cm). The eyeballs are separate skinned meshes, so they carry `eyeSpacing` and `eyeHeight` keys that follow the lids.
- Only the four body GLBs were rebuilt. Hair and outfits skip unknown morph names, so they just do not follow the new keys (same as the eye and lip shape keys before).
- Screenshot registry: `doll-face-<slider>-minus` and `-plus` for all eight.

Doll GLBs (bytes, before to after): body 2721508 to 2789112, body-lo 459852 to 474716, body-m 2706904 to 2774060, body-m-lo 452760 to 467560. Triangle counts are unchanged (shape keys only).

Refs [#762](https://github.com/dpologdvinity/daydaze/issues/762)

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

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
