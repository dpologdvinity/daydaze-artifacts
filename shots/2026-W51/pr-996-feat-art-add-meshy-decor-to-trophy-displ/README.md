# [#996 feat(art): add Meshy decor to trophy displays](https://github.com/dpologdvinity/daydaze/pull/996)

https://github.com/dpologdvinity/daydaze/pull/996

Merged 2026-12-20 09:28 UTC as `ef8197d`. [All weeks](../../../README.md)

Issues: [#928](https://github.com/dpologdvinity/daydaze/issues/928), [#929](https://github.com/dpologdvinity/daydaze/issues/929), [#930](https://github.com/dpologdvinity/daydaze/issues/930), [#931](https://github.com/dpologdvinity/daydaze/issues/931), [#932](https://github.com/dpologdvinity/daydaze/issues/932), [#933](https://github.com/dpologdvinity/daydaze/issues/933)

Previous: [#955 feat(marina): add Meshy decor to Starboard Marina](../../2026-W51/pr-955-feat-marina-add-meshy-decor-to-starboard/README.md) | Next: [#988 feat(art): add Meshy decor to nightlife A (Club Pulse, Orbit, Violet Hour, La Noche)](../../2026-W51/pr-988-feat-art-add-meshy-decor-to-nightlife-a/README.md)

## What this PR did

Places the six archived Meshy trophies as decor in their rooms. Prize behavior (`src/game/prizes.ts`, `PrizeCard.tsx`) is untouched. Each is vendored byte-for-byte from the archive (zero Meshy credits), registered in `MESHY_PROPS`, loaded through `Prop` inside an `AssetSlot` so a failed GLB leaves the room playable, and listed with sha256 sums in `art/trophy-displays/README.md`. One commit per venue so a bad one reverts alone.

| Venue | Trophy | Placement | Solid |
| --- | --- | --- | --- |
| Karaoke Loft | Sapphire Encore | brass shelf over the east booths, lit violet back panel | wall mounted, no floor change |
| The Speedway | Turbine Trophy | lit podium plinth on the pit apron | new blocker, same constant as the plinth |
| Boardwalk Arcade | Blacklight Roll | glowing pad on the prize counter's glass case | counter's existing blocker |
| Surf Shack | Sunset Barrel | rental counter top between till and shells | shack's existing blocker |
| Skatepark | Tangerine Halfpipe | east half-pipe deck, south end, lime pad | half-pipe's existing blocker |
| The Catwalk | Obsidian Runway | lit plinth with a light cone in the lobby, west wall | new blocker, same constant as the plinth |

Variant choice: the `creative` variant of each `placement/trophies` source, the one the issues name. There are no `night-material` or `geometry` variants for these ids, and no walk-through clearance matters (each is a 0.3 m desk object).

QA (`qa_glb.mjs`, all PASS, grounded): 4.3k to 4.7k triangles, 2 draws, 100 to 265 KB each. Low-tier room totals while shooting stayed far under budget (27 to 141 draws, 50k to 200k triangles, no new real lights).

Closes [#928](https://github.com/dpologdvinity/daydaze/issues/928)
Closes [#929](https://github.com/dpologdvinity/daydaze/issues/929)
Closes [#930](https://github.com/dpologdvinity/daydaze/issues/930)
Closes [#931](https://github.com/dpologdvinity/daydaze/issues/931)
Closes [#932](https://github.com/dpologdvinity/daydaze/issues/932)
Closes [#933](https://github.com/dpologdvinity/daydaze/issues/933)

## Screenshots

![boardwalk-arcade-trophy](boardwalk-arcade-trophy.jpg)

*boardwalk-arcade-trophy*

![catwalk-trophy](catwalk-trophy.jpg)

*catwalk-trophy*

![karaoke-trophy](karaoke-trophy.jpg)

*karaoke-trophy*

![skatepark-trophy](skatepark-trophy.jpg)

*skatepark-trophy*

![speedway-trophy](speedway-trophy.jpg)

*speedway-trophy*

![surf-shack-trophy](surf-shack-trophy.jpg)

*surf-shack-trophy*
