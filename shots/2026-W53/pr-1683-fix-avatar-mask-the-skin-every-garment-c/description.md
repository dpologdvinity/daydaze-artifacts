Owner rule: **clothes fit the body, never the other way around.** Every garment without main's `cover` flag still wrote a `tuck_<garment>` body key. That key sank covered skin up to 3 cm and drew covered legs in to the leg bones (`leg_pull`). The doll was reshaped by its clothes, and MakeHuman's delete set left holes where it reached past a garment's hem.

- `doll_outfits.py` `tuck()` now gives **every** garment main's `cover_skin` mask. Five rays go out along each skin normal, starting 12 mm inside the skin. Skin is masked only when all five meet the garment, which leaves about 8 mm of skin inside each hem, strap and neckline. The sink, `leg_pull`, their constants and the `deleted` bookkeeping are gone.
- A closed shoe also casts rays from the foot's axis (`footwear.tuck_foot`, used only to place the ray origins). A foot poking out of a heeled boot's low toe box is masked. Skin over an open instep or collar is not, and open shoes never take this pass.
- The client only reads the mask. `TuckField` sets alpha, layers union, and the vertex shader no longer adds an offset. `bodyAssets.test.ts` now fails if a body ships any `tuck_` key.
- `skin_check.py` reads the mask and reports holes and skin through cloth.
- A closed shoe also casts horizontal rays from the leg's axis (`leg_rays`) through leg skin below its top, so an ankle standing out of a narrow heeled shaft is masked. The first CI shots showed exactly that on the knee-high boots.
- Both bodies are rebuilt, near and far LOD. Garment GLBs are unchanged, because no garment geometry code changed.

Closes [#1182](https://github.com/dpologdvinity/daydaze/issues/1182). Refs [#1100](https://github.com/dpologdvinity/daydaze/issues/1100).

Children: filled in after the shots below are reviewed.