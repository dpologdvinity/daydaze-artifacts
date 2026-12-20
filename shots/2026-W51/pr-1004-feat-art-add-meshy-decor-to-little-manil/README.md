# [#1004 feat(art): add Meshy decor to Little Manila venues (Kamayan Hall, Halo-Halo Haus, Purple Pandesal)](https://github.com/dpologdvinity/daydaze/pull/1004)

https://github.com/dpologdvinity/daydaze/pull/1004

Merged 2026-12-20 12:21 UTC as `df61cc1`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#903](https://github.com/dpologdvinity/daydaze/issues/903), [#905](https://github.com/dpologdvinity/daydaze/issues/905), [#907](https://github.com/dpologdvinity/daydaze/issues/907)

Previous: [#997 feat(city): blackout and storm as city events](../../2026-W51/pr-997-feat-city-blackout-and-storm-as-city-eve/README.md) | Next: [#1007 feat(art): add Meshy decor to East District streets (market street, plaza, gate, roofline)](../../2026-W51/pr-1007-feat-art-add-meshy-decor-to-east-distric/README.md)

## What this PR did

Places the archived Meshy decor in Little Manila's three venues (no Meshy credits spent), one commit per venue so a bad one can be reverted alone. Part of [#873](https://github.com/dpologdvinity/daydaze/issues/873).

- **Kamayan Hall** (#903): the Evening Kamayan bamboo proscenium frames the boodle table's east head (curtain posts are solid, three lanes stay wider than a body), the Pandan Tablepiece sits on the banana leaf between two sawsawan bowls, and the Fireleaf cook-off trophy stands on a lit plinth east of the stoves. Variant: `creative/heritage` (proscenium, centerpiece) and `creative/trophies` (trophy), the shipped finishes, not the `placement` sources.
- **Halo-Halo Haus** (#905): the Calamansi Swirl sundae pediment crowns the storefront above the sign band, centered over the door (new `game/city/facadeCrowns.ts` registry and `FacadeCrowns.tsx`, drawn within 60 m on the low tier). Variant: `creative/heritage`.
- **Purple Pandesal Bakery** (#907): the Pandan & Pearl display stands against the front-left window bay glass, facing the street, with six Meshy sweets on its three treads. Variant: `creative/heritage`.

Every GLB is copied byte-for-byte; `art/little-manila/README.md` maps each to its archived file with sha256 and the pinned archive links. Each is registered in `MESHY_PROPS` (so `meshyModels.test.ts` proves the file exists) and loaded through its own `AssetSlot`, so a failed load leaves the room playable (the trophy plinth and the display's solid stay).

Blockers share one constant with each model's fit (`PROSCENIUM`, `COOKOFF_TROPHY`, `WINDOW_DISPLAY`), and the walk tests use the walker's radius-aware `isBlocked` and `simulateWalk`: spawn to both stoves, the carving station, the proscenium opening and both lanes, the trophy, every bakery seat, the counter and the street exits. The bakery display's blocker is also on its walk-in shell. Metallic finishes are drawn with the `metalness` prop (0.1) and a small shade lift so they do not go black without an environment map.

QA (`qa_glb.mjs`): proscenium 9,488 tris and centerpiece 8,684 tris trip the 8,000-tri prop heuristic (one draw or two each, one instance, rooms stay near 200k of the 300k budget); the other three pass (pediment 7,130, display 7,440, trophy 4,630). Low-tier shot stats from my runs: Kamayan 83 to 96 draw calls and 196k to 230k triangles, bakery 81 draws and 176k, the street view 74 draws and 173k.

Closes [#903](https://github.com/dpologdvinity/daydaze/issues/903)
Closes [#905](https://github.com/dpologdvinity/daydaze/issues/905)
Closes [#907](https://github.com/dpologdvinity/daydaze/issues/907)

## Screenshots

![halo-halo-haus-crown](halo-halo-haus-crown.jpg)

*halo-halo-haus-crown*

![kamayan-centerpiece](kamayan-centerpiece.jpg)

*kamayan-centerpiece*

![kamayan-cookoff-trophy](kamayan-cookoff-trophy.jpg)

*kamayan-cookoff-trophy*

![kamayan-proscenium](kamayan-proscenium.jpg)

*kamayan-proscenium*

![purple-pandesal-ube](purple-pandesal-ube.jpg)

*purple-pandesal-ube*

![ube-bakery-window-display](ube-bakery-window-display.jpg)

*ube-bakery-window-display*
