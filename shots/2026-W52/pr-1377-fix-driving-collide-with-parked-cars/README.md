# [#1377 fix(driving): collide with parked cars](https://github.com/dpologdvinity/daydaze/pull/1377)

https://github.com/dpologdvinity/daydaze/pull/1377

Merged 2026-12-23 14:07 UTC as `238b89b`. [All weeks](../../../README.md)

Issues: [#765](https://github.com/dpologdvinity/daydaze/issues/765)

Previous: [#1368 fix(rooms): route around far-side bench obstacles](../../2026-W52/pr-1368-fix-rooms-route-around-far-side-bench-ob/README.md) | Next: [#1326 feat(wardrobe): fit three additional MakeHuman hats](../../2026-W52/pr-1326-feat-wardrobe-fit-three-additional-makeh/README.md)

## What this PR did

Closes [#765](https://github.com/dpologdvinity/daydaze/issues/765).

City driving now checks the full oriented footprints of the player and parked scenery cars along each move, including long crash slides and traffic separation. The starter parking space and gas station driveways are kept clear, and old saved overlapping positions can move out. A hard parked-car impact applies damage and injury. Traffic contact transfers separation to the NPC when a parked car pins the player.

The current crash sound provides temporary feedback, with the owner's approval. New recordings for parked-car collisions, including bumper knocks, metal crunches and scrapes, and their integration points are tracked in [#1392](https://github.com/dpologdvinity/daydaze/issues/1392).

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

![spot-aquarium](spot-aquarium.jpg)

*spot-aquarium*

![spot-arcade-square](spot-arcade-square.jpg)

*spot-arcade-square*

![spot-patisserie](spot-patisserie.jpg)

*spot-patisserie*

![spot-pulse](spot-pulse.jpg)

*spot-pulse*

![spot-velvet-room](spot-velvet-room.jpg)

*spot-velvet-room*
