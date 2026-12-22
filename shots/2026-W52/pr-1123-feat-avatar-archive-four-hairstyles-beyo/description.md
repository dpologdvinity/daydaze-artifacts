The owner asked to archive four hairstyles whose models are beyond saving (#249; the audit on [#312](https://github.com/dpologdvinity/daydaze/issues/312) ranks three of them among the worst): **Snatched pony** (`ponytail`), **Knotless braids** (`braids`), **Box braids** (`box-braids`) and **Locs** (`locs`). All four are generated in `art/doll/blender/doll_hair.py`, so no credits change.

- `ARCHIVED_HAIR` in `src/game/look.ts` maps each to the style it now wears. The ids stay in `HAIR_STYLES`, so saved, online and URL looks that wear one still pass `validateLook` (no reset to the default doll, no change at any of the ~10 validation boundaries).
- `CLOSET_HAIR_STYLES` (everything but the archived four) feeds the closet, the character lab picker and the appearance gallery.
- `hairModelOf` replaces `HumanDoll`'s private alias map (sleek-bob and curl-cloud wear a neighbor's model as before), so the doll and every NPC that wore an archived style load the replacement: Long ponytail with bangs, Braided high pony, Two cornrow braids, Short locs.
- Models and closet tiles move to `archive/hair/` (README says how to bring one back).
- The starter looks "Night out" and "Locs" (now "Short locs") and crowd look `female-d` move to the replacements. The baked crowd GLB keeps its old hair until the next crowd bake.

Refs [#249](https://github.com/dpologdvinity/daydaze/issues/249), [#312](https://github.com/dpologdvinity/daydaze/issues/312)