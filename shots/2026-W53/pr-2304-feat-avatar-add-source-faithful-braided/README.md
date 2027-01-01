# [#2304 feat(avatar): add source-faithful braided pigtails](https://github.com/dpologdvinity/daydaze/pull/2304)

https://github.com/dpologdvinity/daydaze/pull/2304

Merged 2027-01-01 00:53 UTC as `fd54a86`. [All weeks](../../../README.md)

Issues: [#316](https://github.com/dpologdvinity/daydaze/issues/316), [#1129](https://github.com/dpologdvinity/daydaze/issues/1129)

Previous: [#2131 fix(rooms): address activity room audit findings](../../2026-W53/pr-2131-fix-rooms-address-activity-room-audit-fi/README.md) | Next: [#2310 chore(deps): upgrade three and @types/three to 0.188 and postprocessing to 6.39.7](../../2026-W53/pr-2310-chore-deps-upgrade-three-and-types-three/README.md)

## What this PR did

Closes [#316](https://github.com/dpologdvinity/daydaze/issues/316). Refs [#1129](https://github.com/dpologdvinity/daydaze/issues/1129).

Fit Joanne Chew's Braided pigtails to both dolls. Each near fit keeps all 21,222 source hair triangles, the exact 2048 px painted diffuse and alpha, and the authored material settings. The source mannequin is excluded. The fitted hairline uses the source cards without a generated cap. Add original color and dye support, accessory anchors, a closet tile, and 1024 px low-detail texture twins with unchanged near geometry. Each distant twin uses 2,802 triangles, including a 680-triangle scalp layer behind the simplified source cards. The distant-only layer fills gaps exposed by the crowd simplification.

The unmodified CC-BY originals, license, and checksums are archived on `original-assets` under `hair/sketchfab/hair-joan8ied-pigtails/`.

## Screenshots

![pt-angle](pt-angle.jpg)

*pt-angle*

![pt-far](pt-far.jpg)

*pt-far*

![pt-m-angle](pt-m-angle.jpg)

*pt-m-angle*

![pt-near](pt-near.jpg)

*pt-near*
