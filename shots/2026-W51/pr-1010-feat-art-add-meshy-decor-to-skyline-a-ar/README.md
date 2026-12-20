# [#1010 feat(art): add Meshy decor to skyline A (Arcade Square, Glass Tower, Museum, Exchange Block)](https://github.com/dpologdvinity/daydaze/pull/1010)

https://github.com/dpologdvinity/daydaze/pull/1010

Merged 2026-12-20 16:37 UTC as `b2f56df`. [All weeks](../../../README.md)

Issues: [#920](https://github.com/dpologdvinity/daydaze/issues/920), [#921](https://github.com/dpologdvinity/daydaze/issues/921), [#922](https://github.com/dpologdvinity/daydaze/issues/922), [#923](https://github.com/dpologdvinity/daydaze/issues/923)

Previous: [#1007 feat(art): add Meshy decor to East District streets (market street, plaza, gate, roofline)](../../2026-W51/pr-1007-feat-art-add-meshy-decor-to-east-distric/README.md) | Next: [#864 feat(net): derive the venue from position for presence, visits and panels (#668)](../../2026-W51/pr-864-feat-net-derive-the-venue-from-position/README.md)

## What this PR did

Places eight archived Meshy models (zero credits) on four city buildings, as skyline A of [#873](https://github.com/dpologdvinity/daydaze/issues/873). Pieces live in `src/game/city/meshyDecor.ts` and draw through the existing `MeshyDecor` path: distance culled, each in its own `AssetSlot`, registered in `MESHY_PROPS`. Models, sizes and sha256 are in `art/skyline-a/README.md`.

| Venue | Pieces | Variant |
| --- | --- | --- |
| Arcade Square (#920) | `botanical-finial` at both front roof corners, `celestial-bay` on the street face over the sign band | creative |
| Glass Tower (#921) | `orrery-crown` on the mechanical crown box, `comet-spire` on the roof slab | creative |
| Museo (#922) | `moon-glass-cupola` on the front half of the roof, `terrace-sundial` in the 7 m passage beside the museum | creative |
| Exchange Block (#923) | `twilight-ziggurat` on the roof front, `golden-hour-cornice` frieze over the cafe sign | creative |

Variant choice: the `variants/creative/skyline/` file for every piece, as the sibling East District PR did. It is the finished finish and fittings; its checksum matches the archive manifest.

Notes:
- `qa_glb.mjs` fails the orrery, spire, cupola, sundial and ziggurat on its 8,000-triangle prop limit (9 to 11k). Each is drawn once and only near the player, so it is a prop heuristic, not a budget breach.
- The Museo's "terrace nook" has no terrace on main. The 7 m passage between the museum and the Halo-Halo building is the visible nook, so the sundial stands there on a solid round dais (blocker measured from the GLB: radius 2.5 m, 16 sides). The passage has no walkable surface today, and a test pins that.
- Roof pieces were placed clear of the roof units realFacade.ts adds (water tanks, air handlers, bulkheads, dishes); a test checks the exported ones.

## Screenshots

![arcade-square-bay](arcade-square-bay.jpg)

*arcade-square-bay*

![arcade-square-skyline](arcade-square-skyline.jpg)

*arcade-square-skyline*

![exchange-block-frieze](exchange-block-frieze.jpg)

*exchange-block-frieze*

![exchange-block-skyline](exchange-block-skyline.jpg)

*exchange-block-skyline*

![glass-tower-skyline-far](glass-tower-skyline-far.jpg)

*glass-tower-skyline-far*

![glass-tower-skyline](glass-tower-skyline.jpg)

*glass-tower-skyline*
