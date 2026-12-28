# [#1686 feat(avatar): skin redness, hyperpigmentation and tan lines](https://github.com/dpologdvinity/daydaze/pull/1686)

https://github.com/dpologdvinity/daydaze/pull/1686

Merged 2026-12-28 21:52 UTC as `bba99c5`. [All weeks](../../../README.md)

Issues: [#1682](https://github.com/dpologdvinity/daydaze/issues/1682)

Previous: [#1684 feat(art): dress up the Catwalk with downloaded props and lighting](../../2026-W53/pr-1684-feat-art-dress-up-the-catwalk-with-downl/README.md) | Next: [#1703 fix(graphics): honor model detail across props and wardrobe](../../2026-W53/pr-1703-fix-graphics-honor-model-detail-across-p/README.md)

## What this PR did

Three more skin-paint choices from the likeness list (#1193), so a doll's skin can show what real twenty-something skin shows:

- **Redness**: rosy (cheek fronts and nose tip), rosacea (bigger flush, blotches, chin, fine broken capillaries), butterfly (nose bridge and upper cheeks). On deep skin the ink shifts darker and more violet, as redness does.
- **Pigmentation**: melasma (soft symmetric patches on the cheekbones, forehead and upper lip), sun spots (small darker specks on cheekbones, forehead and nose bridge), upper lip shadow. Tan on fair skin, brown on deep skin.
- **Tan lines**: sunglasses (a lens over each eye plus the bridge), cap (the crown down to just above the brows). Blurred solid shapes so the edge reads; contrast eases on deep tones.

Each is one more part at the end of the makeup code (index 0 = none), so every saved look is unchanged and a 32-digit code still decodes. Redness and pigment multiply into the skin and fade before the side of the face like the cheek products; tan lines screen a paler band. Chips under **Skin details** in the dressing room.

The look tests' two stale wire-length asserts (48 and 64) now use the protocol's exported `MAX_MAKEUP_CODE`.

Not included: an undertone slider; skin is a free color since [#1670](https://github.com/dpologdvinity/daydaze/issues/1670).

## Screenshots

![shot-face-skin-20-makeup-01000400000000000000000000000000001-hair-bald](shot-face-skin-20-makeup-01000400000000000000000000000000001-hair-bald.jpg)

*shot-face-skin-20-makeup-01000400000000000000000000000000001-hair-bald*

![shot-face-skin-20-makeup-01000400000000000000000000000000002-hair-bald](shot-face-skin-20-makeup-01000400000000000000000000000000002-hair-bald.jpg)

*shot-face-skin-20-makeup-01000400000000000000000000000000002-hair-bald*

![shot-face-skin-20-makeup-01000400000000000000000000000000020-hair-bald](shot-face-skin-20-makeup-01000400000000000000000000000000020-hair-bald.jpg)

*shot-face-skin-20-makeup-01000400000000000000000000000000020-hair-bald*

![shot-face-skin-29-makeup-01000400000000000000000000000000030-hair-bald](shot-face-skin-29-makeup-01000400000000000000000000000000030-hair-bald.jpg)

*shot-face-skin-29-makeup-01000400000000000000000000000000030-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000000010-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000000010-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000000010-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000000100-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000000100-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000000100-hair-bald*

![shot-face-skin-3-makeup-01000400000000000000000000000000200-hair-bald](shot-face-skin-3-makeup-01000400000000000000000000000000200-hair-bald.jpg)

*shot-face-skin-3-makeup-01000400000000000000000000000000200-hair-bald*

![shot-face-skin-34-makeup-01000400000000000000000000000000200-hair-bald](shot-face-skin-34-makeup-01000400000000000000000000000000200-hair-bald.jpg)

*shot-face-skin-34-makeup-01000400000000000000000000000000200-hair-bald*
