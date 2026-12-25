# [#1496 feat(minigames): add on-foot field games in Uptown Park](https://github.com/dpologdvinity/daydaze/pull/1496)

https://github.com/dpologdvinity/daydaze/pull/1496

Merged 2026-12-25 05:51 UTC as `0aa609e`. [All weeks](../../../README.md)

Previous: [#1380 feat(city): add textured street food carts and vans](../../2026-W52/pr-1380-feat-city-add-textured-street-food-carts/README.md) | Next: [#1506 feat(dev): add NPC teleport, walk speed, heal, and resize controls to dev panel](../../2026-W52/pr-1506-feat-dev-add-npc-teleport-walk-speed-hea/README.md)

## What this PR did

Adds five movement-based games to Uptown Park.

- Fountain Dash: ordered checkpoints against the clock.
- Petal Hunt: rotating locations, clues, and untimed exploration.
- Lantern Memory: memorize and visit a changing sequence of colored shapes.
- Stoplight Sprint: advance on green and hold still on red.
- Firefly Chase: intercept a moving target at four locations.

The games use the avatar's real movement, launch at the park beacon, and appear in the City Map. Timed games and Memory track session bests. Leaving the park, teleporting (including map travel within the same city), or getting into a vehicle ends an active round. Existing sound effects signal progress, faults, and completion.

## Screenshots

![city-day](city-day.jpg)

*city-day*

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |

![park-games-chase](park-games-chase.jpg)

*park-games-chase*

![park-games-memory](park-games-memory.jpg)

*park-games-memory*

![park-games-menu](park-games-menu.jpg)

*park-games-menu*
