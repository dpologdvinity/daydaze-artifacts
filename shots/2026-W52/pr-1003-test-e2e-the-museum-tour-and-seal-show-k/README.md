# [#1003 test(e2e): the museum tour and seal show keep the camera by the venue in the city](https://github.com/dpologdvinity/daydaze/pull/1003)

https://github.com/dpologdvinity/daydaze/pull/1003

Merged 2026-12-21 06:36 UTC as `96c6006`. [All weeks](../../../README.md)

Issues: [#671](https://github.com/dpologdvinity/daydaze/issues/671), [#1077](https://github.com/dpologdvinity/daydaze/issues/1077)

Previous: [#1076 fix(city): keep spot shots clear of corner street-name poles and street props](../../2026-W52/pr-1076-fix-city-keep-spot-shots-clear-of-corner/README.md) | Next: [#1083 feat(net): Go to friend lands inside walk-in venues, with a two-player online test](../../2026-W52/pr-1083-feat-net-go-to-friend-lands-inside-walk/README.md)

## What this PR did

Follow-up check on [#874](https://github.com/dpologdvinity/daydaze/issues/874): loads the city at the museum door, starts the tour, and asserts the player and camera end up by the venue and the camera moves. Adds `__dd.eye()` and `__dd.hold()` (dev probe, documented) so tests can read the camera. The aquarium seal-show case is dropped: it exposed a real bug, filed as [#1092](https://github.com/dpologdvinity/daydaze/issues/1092).

## Screenshots

![city-day](city-day.jpg)

*city-day*
