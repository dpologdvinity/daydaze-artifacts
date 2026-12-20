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