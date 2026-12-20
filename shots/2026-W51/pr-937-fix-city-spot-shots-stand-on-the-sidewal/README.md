# [#937 fix(city): spot shots stand on the sidewalk, square to the door, clear of poles](https://github.com/dpologdvinity/daydaze/pull/937)

https://github.com/dpologdvinity/daydaze/pull/937

Merged 2026-12-20 06:54 UTC as `8331ad8`. [All weeks](../../../README.md)

Issues: [#811](https://github.com/dpologdvinity/daydaze/issues/811)

Previous: [#862 feat(events): game-show night with a buzzer-and-wheel round](../../2026-W51/pr-862-feat-events-game-show-night-with-a-buzze/README.md) | Next: [#874 feat(city): the Arts District shops, gallery, museum, aquarium and dealership are walk-ins](../../2026-W51/pr-874-feat-city-the-arts-district-shops-galler/README.md)

## What this PR did

Door spots faced away from the door (oblique for off-center doors), stood 4 m out (at the kerb) and let the 4.1 m camera into the curb lane; the fallback pass dropped pole checks entirely (patisserie).

- Player faces the facade's outward normal, 0.25 m past the door trigger.
- Player off the road; camera at most 2.25 m over the kerb.
- Props/furniture kept 1 m from the player and the camera-to-door line; wider slide search.
- Three doors with furniture right in front are exempted and tracked in [#934](https://github.com/dpologdvinity/daydaze/issues/934).

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
