# [#2320 fix(avatar): restore the final VP21 source hair fits](https://github.com/dpologdvinity/daydaze/pull/2320)

https://github.com/dpologdvinity/daydaze/pull/2320

Merged 2027-01-01 08:52 UTC as `7df60aa`. [All weeks](../../../README.md)

Issues: [#1111](https://github.com/dpologdvinity/daydaze/issues/1111), [#1128](https://github.com/dpologdvinity/daydaze/issues/1128)

Previous: [#2319 feat(avatar): add Tousled Flow hairstyle](../../2026-W53/pr-2319-feat-avatar-add-tousled-flow-hairstyle/README.md) | Next: [#2323 feat(avatar): add source-textured coily crop](../../2026-W53/pr-2323-feat-avatar-add-source-textured-coily-cr/README.md)

## What this PR did

Closes [#1128](https://github.com/dpologdvinity/daydaze/issues/1128). Closes [#1111](https://github.com/dpologdvinity/daydaze/issues/1111).

Finish the VP21 refit with Choppy half-up bun and Long side-swept layers. The earlier twelve fits landed in [#1203](https://github.com/dpologdvinity/daydaze/issues/1203), [#1212](https://github.com/dpologdvinity/daydaze/issues/1212), and [#1260](https://github.com/dpologdvinity/daydaze/issues/1260). Keep the full authored mesh and matte material on each body and expose the Original swatch alongside the dyes. The publisher's original FBX and glTF have no hair image maps. Their unmodified originals, license, and checksums are on `original-assets`.

The close-up bun uses 15,014 triangles per body and the swept layers use 7,868. The distant models use 1,801 and 1,573 respectively. The fit clears the bun's rear skin band and drops the generated scalp overlay from both source hairlines. The swept layers have the angular shoulder silhouette of the original sculpt.

Regenerate matching closet tiles and head accessory anchors.

## Screenshots

![bun-f-3q](bun-f-3q.jpg)

*bun-f-3q*

![bun-far](bun-far.jpg)

*bun-far*

![bun-m-3q](bun-m-3q.jpg)

*bun-m-3q*

![bun-near](bun-near.jpg)

*bun-near*

![swept-f-3q](swept-f-3q.jpg)

*swept-f-3q*

![swept-far](swept-far.jpg)

*swept-far*

![swept-m-3q](swept-m-3q.jpg)

*swept-m-3q*

![swept-near](swept-near.jpg)

*swept-near*
