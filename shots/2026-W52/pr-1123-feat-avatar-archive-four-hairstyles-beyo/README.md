# [#1123 feat(avatar): archive four hairstyles beyond saving](https://github.com/dpologdvinity/daydaze/pull/1123)

https://github.com/dpologdvinity/daydaze/pull/1123

Merged 2026-12-22 01:45 UTC as `61cc67e`. [All weeks](../../../README.md)

Issues: [#249](https://github.com/dpologdvinity/daydaze/issues/249), [#312](https://github.com/dpologdvinity/daydaze/issues/312)

Previous: [#1186 feat(avatar): split lab meshes into pieces to move and resize](../../2026-W52/pr-1186-feat-avatar-split-lab-meshes-into-pieces/README.md) | Next: [#1197 fix(rooms): map Clay Day wheel seat through room transform](../../2026-W52/pr-1197-fix-rooms-map-clay-day-wheel-seat-throug/README.md)

## What this PR did

The owner asked to archive four hairstyles whose models are beyond saving (#249; the audit on [#312](https://github.com/dpologdvinity/daydaze/issues/312) ranks three of them among the worst): **Snatched pony** (`ponytail`), **Knotless braids** (`braids`), **Box braids** (`box-braids`) and **Locs** (`locs`). All four are generated in `art/doll/blender/doll_hair.py`, so no credits change.

- `ARCHIVED_HAIR` in `src/game/look.ts` maps each to the style it now wears. The ids stay in `HAIR_STYLES`, so saved, online and URL looks that wear one still pass `validateLook` (no reset to the default doll, no change at any of the ~10 validation boundaries).
- `CLOSET_HAIR_STYLES` (everything but the archived four) feeds the closet, the character lab picker and the appearance gallery.
- `hairModelOf` replaces `HumanDoll`'s private alias map (sleek-bob and curl-cloud wear a neighbor's model as before), so the doll and every NPC that wore an archived style load the replacement: Long ponytail with bangs, Braided high pony, Two cornrow braids, Short locs.
- Models and closet tiles move to `archive/hair/` (README says how to bring one back).
- The starter looks "Night out" and "Locs" (now "Short locs") and crowd look `female-d` move to the replacements. The baked crowd GLB keeps its old hair until the next crowd bake.

Refs [#249](https://github.com/dpologdvinity/daydaze/issues/249), [#312](https://github.com/dpologdvinity/daydaze/issues/312)

## Screenshots

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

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
