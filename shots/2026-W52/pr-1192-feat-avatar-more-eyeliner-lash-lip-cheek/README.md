# [#1192 feat(avatar): more eyeliner, lash, lip, cheek, brow and skin tone choices](https://github.com/dpologdvinity/daydaze/pull/1192)

https://github.com/dpologdvinity/daydaze/pull/1192

Merged 2026-12-22 05:03 UTC as `4c1f6c5`. [All weeks](../../../README.md)

Issues: [#238](https://github.com/dpologdvinity/daydaze/issues/238), [#762](https://github.com/dpologdvinity/daydaze/issues/762), [#1193](https://github.com/dpologdvinity/daydaze/issues/1193)

Previous: [#1202 fix(city): keep furniture and street trees clear of doors](../../2026-W52/pr-1202-fix-city-keep-furniture-and-street-trees/README.md) | Next: [#1203 fix(avatar): fit curled high pony to its source mannequin](../../2026-W52/pr-1203-fix-avatar-fit-curled-high-pony-to-its-s/README.md)

## What this PR did

The owner asked for more eyeliner and eyelash options, more eyebrows, more variety in the lips, different blush, highlight, bronzer and contour styles, more skin tones, freckles, aegyo sal, moles, waterline and inner-corner liners, liner and mascara colors, and lower lashes. (#1194 was stacked on this branch and merged into it, so its work is here too.)

- **Eyeliner**: bold, cat eye, puppy (wing follows the lower lid down), rimmed (upper and lower lash line), floating (crease line only). 10 styles. **Lower liner**: dark waterline, white waterline, inner corner, inner corner wing, waterline with inner corner. **Liner color**: ten inks.
- **Lashes**: a new makeup choice (natural, wispy, full volume, doll, cat flick, spiky), each its own card texture shared by every doll wearing it. **Mascara color**: nine. **Lower lashes**: soft, doll, spiky, painted under the lower lid.
- **Lip styles**: gradient (dense center fading to bare edges), two-tone (deeper upper lip), dark edge (deeper rim, lipstick inside).
- **Cheeks**: blush placement (apples, draped, lifted, sunburn, doll circles), highlighter placement (classic, cheekbone beam, glazed, inner glow), bronzer (golden, warm tan, deep, rosy bronze), contour depth (none, soft, sculpted, chiseled).
- **Skin marks**: freckles gain nose bridge, scattered and dense; aegyo sal (soft, defined); six single-mole placements next to the beauty-mark set.
- **Brows**: bleached, pencil thin, bushy, boxy bold, downturned, upswept.
- **Skin**: 13 more tones from very fair pink to ebony, each with a starter look wearing a new face choice, so onboarding still covers every skin.

The new makeup choices ride at the end of the makeup code (16 to 26 digits), so saved codes decode with the old look (index 0 is what every face wore). The network look value limit grows from 32 to 48 characters: the full code with two custom colors is 42.

Refs [#762](https://github.com/dpologdvinity/daydaze/issues/762) (skin tones and eyeliners; blush on dark skin and eye shapes stay open), refs [#238](https://github.com/dpologdvinity/daydaze/issues/238) (lashes), refs [#1193](https://github.com/dpologdvinity/daydaze/issues/1193).

## Screenshots

**closet-glasses**

| Before | After |
| --- | --- |
| <a href="closet-glasses-before.jpg"><img src="closet-glasses-before.jpg" width="320" alt="closet-glasses"></a> | <a href="closet-glasses.jpg"><img src="closet-glasses.jpg" width="320" alt="closet-glasses"></a> |

**closet-hair-pieces**

| Before | After |
| --- | --- |
| <a href="closet-hair-pieces-before.jpg"><img src="closet-hair-pieces-before.jpg" width="320" alt="closet-hair-pieces"></a> | <a href="closet-hair-pieces.jpg"><img src="closet-hair-pieces.jpg" width="320" alt="closet-hair-pieces"></a> |

**closet-jewelry**

| Before | After |
| --- | --- |
| <a href="closet-jewelry-before.jpg"><img src="closet-jewelry-before.jpg" width="320" alt="closet-jewelry"></a> | <a href="closet-jewelry.jpg"><img src="closet-jewelry.jpg" width="320" alt="closet-jewelry"></a> |

**closet-makeup-find**

| Before | After |
| --- | --- |
| <a href="closet-makeup-find-before.jpg"><img src="closet-makeup-find-before.jpg" width="320" alt="closet-makeup-find"></a> | <a href="closet-makeup-find.jpg"><img src="closet-makeup-find.jpg" width="320" alt="closet-makeup-find"></a> |

**closet-mirror**

| Before | After |
| --- | --- |
| <a href="closet-mirror-before.jpg"><img src="closet-mirror-before.jpg" width="320" alt="closet-mirror"></a> | <a href="closet-mirror.jpg"><img src="closet-mirror.jpg" width="320" alt="closet-mirror"></a> |

**plaza**

| Before | After |
| --- | --- |
| <a href="plaza-before.jpg"><img src="plaza-before.jpg" width="320" alt="plaza"></a> | <a href="plaza.jpg"><img src="plaza.jpg" width="320" alt="plaza"></a> |
