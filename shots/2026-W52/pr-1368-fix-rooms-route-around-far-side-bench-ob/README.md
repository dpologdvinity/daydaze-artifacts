# [#1368 fix(rooms): route around far-side bench obstacles](https://github.com/dpologdvinity/daydaze/pull/1368)

https://github.com/dpologdvinity/daydaze/pull/1368

Merged 2026-12-23 11:35 UTC as `ffd214c`. [All weeks](../../../README.md)

Issues: [#801](https://github.com/dpologdvinity/daydaze/issues/801), [#802](https://github.com/dpologdvinity/daydaze/issues/802)

Previous: [#1328 feat(wardrobe): add 6 remaining glasses01/02 items to eyewear.json](../../2026-W52/pr-1328-feat-wardrobe-add-6-remaining-glasses01/README.md) | Next: [#1325 feat(wardrobe): add MakeHuman community jewelry](../../2026-W52/pr-1325-feat-wardrobe-add-makehuman-community-je/README.md)

## What this PR did

Closes [#801](https://github.com/dpologdvinity/daydaze/issues/801)
Closes [#802](https://github.com/dpologdvinity/daydaze/issues/802)

- Route obstructed clicks through the aisles at either end of Gallery 44's bench and Kamayan Hall's table, retaining the clicked seat as the walker's final target.
- Share the room-local waypoints with their placed city walk-in interiors.
- Replace all nine known seat-reach failures with required passing checks, including round trips from the city venue arrivals and the nearby sidewalk.
- Verify collision clearance, normal target completion, cancellation by a new click or key press, and the exit portal.

## Screenshots

**spot-aquarium**

| Before | After |
| --- | --- |
| <a href="spot-aquarium-before.jpg"><img src="spot-aquarium-before.jpg" width="320" alt="spot-aquarium"></a> | <a href="spot-aquarium.jpg"><img src="spot-aquarium.jpg" width="320" alt="spot-aquarium"></a> |

**spot-arcade-square**

| Before | After |
| --- | --- |
| <a href="spot-arcade-square-before.jpg"><img src="spot-arcade-square-before.jpg" width="320" alt="spot-arcade-square"></a> | <a href="spot-arcade-square.jpg"><img src="spot-arcade-square.jpg" width="320" alt="spot-arcade-square"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |

**spot-pulse**

| Before | After |
| --- | --- |
| <a href="spot-pulse-before.jpg"><img src="spot-pulse-before.jpg" width="320" alt="spot-pulse"></a> | <a href="spot-pulse.jpg"><img src="spot-pulse.jpg" width="320" alt="spot-pulse"></a> |

**spot-velvet-room**

| Before | After |
| --- | --- |
| <a href="spot-velvet-room-before.jpg"><img src="spot-velvet-room-before.jpg" width="320" alt="spot-velvet-room"></a> | <a href="spot-velvet-room.jpg"><img src="spot-velvet-room.jpg" width="320" alt="spot-velvet-room"></a> |
