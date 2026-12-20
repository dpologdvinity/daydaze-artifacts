# [#988 feat(art): add Meshy decor to nightlife A (Club Pulse, Orbit, Violet Hour, La Noche)](https://github.com/dpologdvinity/daydaze/pull/988)

https://github.com/dpologdvinity/daydaze/pull/988

Merged 2026-12-20 10:30 UTC as `861e53f`. [All weeks](../../../README.md)

Issues: [#876](https://github.com/dpologdvinity/daydaze/issues/876), [#877](https://github.com/dpologdvinity/daydaze/issues/877), [#879](https://github.com/dpologdvinity/daydaze/issues/879), [#881](https://github.com/dpologdvinity/daydaze/issues/881)

Previous: [#996 feat(art): add Meshy decor to trophy displays](../../2026-W51/pr-996-feat-art-add-meshy-decor-to-trophy-displ/README.md) | Next: [#997 feat(city): blackout and storm as city events](../../2026-W51/pr-997-feat-city-blackout-and-storm-as-city-eve/README.md)

## What this PR did

Places archived Meshy decor (zero new credits) in the nightlife A clubs, one commit per venue so any one can be reverted alone. The GLBs are byte-for-byte copies of the archived creative variants; the file mapping and sha256 of each are in `art/nightlife-a/README.md`. Every model is registered in `MESHY_PROPS`, loaded with `meshyDir()` inside `AssetSlot` (error boundary plus Suspense), and each venue has a walk test using the room's radius-aware `isBlocked`.

Variants: each id has the `creative/nightlife` file I shipped (named by the issue), a `placement` file (same shape scaled to target meters, which the creative file restyles; the crown's creative file adds jewel drops) and, for the portal only, a `night-material` file (blue base, magenta light channel). No geometry variant exists. I compared them from the manifests, `opening-checks.json` (portal clear 1.28 m at the floor) and review sheets, not in-game; details in the README. The tris of five models are a little over the 8k hero-prop figure in `qa_glb.mjs` (8.0k to 9.8k, 1 to 3 draws each); the venues stay far under the room budget.

| Venue | Models | Placement |
| --- | --- | --- |
| Club Pulse (#876) | Ion Ribbon DJ booth, Citrus Voltage portal, Cherry Circuit light crown | Booth replaces the old desk (plain desk fallback if the GLB fails). Portal scaled 0.85 so its 1.1 m floor opening stays a doorway at the street door, footings are blockers. Crown hangs from the truss over the dance floor around the mirror ball. |
| Orbit (#877) | Amethyst Ring lounge island, Copper Europa orrery pendant | Island (scaled 0.55) in the lounge's open corner between the jukebox and the first table, rim as a 16-sided blocker; orrery hangs from the ceiling over it. No seat was removed. `Prop` gains a `metalness` override (identical to the one in the Glow Bowl PR) so the gold rim shows without an env map. |
| The Violet Hour (#879) | Dark Iris vitrine | East wall by the entry, in the empty bay between pilasters, facing the room; lifted (color multiplier and lower metal) so it reads in the dim room. Off the walkable floor, footprint is still a blocker. |
| La Noche (#881) | Jade Marigold proscenium | On the stage's front edge (scaled 0.7 to fit under the 4.4 m ceiling), plinths as blockers off the walkable floor; singer and band places stay clear. |

Closes [#876](https://github.com/dpologdvinity/daydaze/issues/876)
Closes [#877](https://github.com/dpologdvinity/daydaze/issues/877)
Closes [#879](https://github.com/dpologdvinity/daydaze/issues/879)
Closes [#881](https://github.com/dpologdvinity/daydaze/issues/881)

## Screenshots

![club-pulse-booth](club-pulse-booth.jpg)

*club-pulse-booth*

![club-pulse-entry](club-pulse-entry.jpg)

*club-pulse-entry*

![la-noche-stage](la-noche-stage.jpg)

*la-noche-stage*

**la-noche**

| Before | After |
| --- | --- |
| <a href="la-noche-before.jpg"><img src="la-noche-before.jpg" width="320" alt="la-noche"></a> | <a href="la-noche.jpg"><img src="la-noche.jpg" width="320" alt="la-noche"></a> |

![orbit-lounge](orbit-lounge.jpg)

*orbit-lounge*

![violet-hour-vitrine](violet-hour-vitrine.jpg)

*violet-hour-vitrine*
