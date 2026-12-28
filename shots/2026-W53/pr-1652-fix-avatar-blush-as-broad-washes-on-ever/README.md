# [#1652 fix(avatar): blush as broad washes on every skin tone, more placements and shades, softer highlighter](https://github.com/dpologdvinity/daydaze/pull/1652)

https://github.com/dpologdvinity/daydaze/pull/1652

Merged 2026-12-28 14:35 UTC as `67f8559`. [All weeks](../../../README.md)

Issues: [#762](https://github.com/dpologdvinity/daydaze/issues/762)

Previous: [#1676 feat(avatar): 1024 px hair texture twins for the low model detail](../../2026-W53/pr-1676-feat-avatar-1024-px-hair-texture-twins-f/README.md) | Next: [#1665 feat(avatar): under-eye circles and bags, dimples and smile lines](../../2026-W53/pr-1665-feat-avatar-under-eye-circles-and-bags-d/README.md)

## What this PR did

[#762](https://github.com/dpologdvinity/daydaze/issues/762) said blush did not show cleanly on dark skin; the owner added that it gets patchy on the side of the face on every tone, wanted more blush options and a better highlighter, and rejected the first pass of this PR as "clown makeup" (saturated, flat-topped discs).

Now:
- **Blush is a faint flush, not paint.** Each placement is a soft-edged ellipse tilted up along the cheekbone, the swatch pulled toward the skin, at about a third of the old opacity. It is multiplied into the skin (so it deepens every tone instead of hazing it) with a small lift of its own color, more on deep skin, where the multiply alone only darkens. Opacities scale continuously with skin depth.
- **Faded off the sides** of the face, where the planar face texture stretches into patches (the fade starts at x 0.85 of the texture; cheek marks sit at 0.23 and 0.77).
- **Six more placements:** under-eye (igari), C-shape halo, all-over flush, 80s stripe, cheek pop, blush contour, next to apples, draped, lifted, sunburn and doll circles. Apples use the same flush as the others instead of the painted cheek mask.
- **Ten more shades:** baby pink, mauve, plum, terracotta, apricot, cherry, lilac, fuchsia, brick, nude.
- **Highlighter** is screened on as a soft tilted glow (a thin or flat streak read as a scratch or a band), faded off the sides, with six more pearls.

Catalogs past ten entries need the base-36 makeup digits from [#1651](https://github.com/dpologdvinity/daydaze/issues/1651), which this branch includes; merge [#1651](https://github.com/dpologdvinity/daydaze/issues/1651) first.

The rest of [#762](https://github.com/dpologdvinity/daydaze/issues/762) landed elsewhere: 35 skin tones and 10 liner styles in [#1192](https://github.com/dpologdvinity/daydaze/issues/1192), eye shapes as 9 presets plus the eye size, tilt, spacing and height sliders of [#1219](https://github.com/dpologdvinity/daydaze/issues/1219).

Closes [#762](https://github.com/dpologdvinity/daydaze/issues/762)

Shots: shot=face&skin=16&makeup=01120400000000000000000000&hair=bald&lineup=1 shot=face&skin=34&makeup=01120400000000000000000000&hair=bald&lineup=1 shot=face&skin=29&makeup=01320400000000000000000000&hair=bald&lineup=1 shot=face&skin=10&makeup=01120400000000000000000000&hair=bald&lineup=1 shot=face&skin=16&makeup=01120400000000000100000000&hair=bald&lineup=1 shot=face&skin=16&makeup=01720400000000000600000000&hair=bald&lineup=1 shot=face&skin=16&makeup=01001400000000000020000000&hair=bald&lineup=1 shot=face&skin=16&makeup=01005400000000000010000000&hair=bald&lineup=1

## Screenshots

![shot-face-skin-10-makeup-01120400000000000000000000-hair-bald](shot-face-skin-10-makeup-01120400000000000000000000-hair-bald.jpg)

*shot-face-skin-10-makeup-01120400000000000000000000-hair-bald*

![shot-face-skin-16-makeup-01001400000000000020000000-hair-bald](shot-face-skin-16-makeup-01001400000000000020000000-hair-bald.jpg)

*shot-face-skin-16-makeup-01001400000000000020000000-hair-bald*

![shot-face-skin-16-makeup-01005400000000000010000000-hair-bald](shot-face-skin-16-makeup-01005400000000000010000000-hair-bald.jpg)

*shot-face-skin-16-makeup-01005400000000000010000000-hair-bald*

![shot-face-skin-16-makeup-01120400000000000000000000-hair-bald](shot-face-skin-16-makeup-01120400000000000000000000-hair-bald.jpg)

*shot-face-skin-16-makeup-01120400000000000000000000-hair-bald*

![shot-face-skin-16-makeup-01120400000000000100000000-hair-bald](shot-face-skin-16-makeup-01120400000000000100000000-hair-bald.jpg)

*shot-face-skin-16-makeup-01120400000000000100000000-hair-bald*

![shot-face-skin-16-makeup-01720400000000000600000000-hair-bald](shot-face-skin-16-makeup-01720400000000000600000000-hair-bald.jpg)

*shot-face-skin-16-makeup-01720400000000000600000000-hair-bald*

![shot-face-skin-29-makeup-01320400000000000000000000-hair-bald](shot-face-skin-29-makeup-01320400000000000000000000-hair-bald.jpg)

*shot-face-skin-29-makeup-01320400000000000000000000-hair-bald*

![shot-face-skin-34-makeup-01120400000000000000000000-hair-bald](shot-face-skin-34-makeup-01120400000000000000000000-hair-bald.jpg)

*shot-face-skin-34-makeup-01120400000000000000000000-hair-bald*
