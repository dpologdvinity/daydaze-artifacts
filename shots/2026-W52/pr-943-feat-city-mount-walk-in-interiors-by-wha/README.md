# [#943 feat(city): mount walk-in interiors by what the camera can see](https://github.com/dpologdvinity/daydaze/pull/943)

https://github.com/dpologdvinity/daydaze/pull/943

Merged 2026-12-21 11:45 UTC as `5b24982`. [All weeks](../../../README.md)

Issues: [#666](https://github.com/dpologdvinity/daydaze/issues/666)

Previous: [#945 perf(city): price the Meshy street props in the low-tier budget and give them lighter twins](../../2026-W52/pr-945-perf-city-price-the-meshy-street-props-i/README.md) | Next: [#1125 fix(avatar): sweep long-straight and mid-wavy hair back off the eyes](../../2026-W52/pr-1125-fix-avatar-sweep-long-straight-and-mid-w/README.md)

## What this PR did

Closes [#666](https://github.com/dpologdvinity/daydaze/issues/666). Walk-in room contents now mount by the camera's view instead of distance only (`src/game/city/interiorStream.ts`): the room she is in and her doorway are pinned, then the storefronts whose glass the camera faces from the street side, nearest first within a tier cap, with near-tie retention, a 2 s grace and a 32 m release.

The low tier prices every room (`src/game/city/interiorBudget.ts`, measured standalone; kamayan-hall also measured in the city: 79 calls, 180k triangles). From the street only the rooms that fit 250 calls and 300k triangles mount (boba-matcha, karaoke, bowling); the rest keep their furnished proxy. `interiorBudget.test.ts` covers inside, doorway and sidewalk (3 and 8 m). Only the sidewalk is proved within budget. Inside and at the door the modeled frame is over 300k for most venues because the city around the door already costs 150-265k; those are pinned to ceilings and tracked in [#1091](https://github.com/dpologdvinity/daydaze/issues/1091). The seven Arts District rooms are unmeasured and priced at the worst measured room.

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |
