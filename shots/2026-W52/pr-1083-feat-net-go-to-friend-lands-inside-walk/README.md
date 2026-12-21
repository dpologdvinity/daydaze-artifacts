# [#1083 feat(net): Go to friend lands inside walk-in venues, with a two-player online test](https://github.com/dpologdvinity/daydaze/pull/1083)

https://github.com/dpologdvinity/daydaze/pull/1083

Merged 2026-12-21 06:40 UTC as `3d593e5`. [All weeks](../../../README.md)

Issues: [#668](https://github.com/dpologdvinity/daydaze/issues/668)

Previous: [#1003 test(e2e): the museum tour and seal show keep the camera by the venue in the city](../../2026-W52/pr-1003-test-e2e-the-museum-tour-and-seal-show-k/README.md) | Next: [#979 feat(avatar): save and restore named character looks](../../2026-W52/pr-979-feat-avatar-save-and-restore-named-chara/README.md)

## What this PR did

Finishes the open items of [#668](https://github.com/dpologdvinity/daydaze/issues/668) after slice 1 (#864):

- **Go to friend lands inside a walk-in.** `walkInArrival(venue)` (`src/game/city/walkIns.ts`) gives the spot just inside a walk-in's doorway, facing in; the Friends panel passes it to `travel`, so a friend in the Velvet Room is reached inside the club, not at the city spawn. 18+ venues the player may not enter keep the old behavior.
- **Two-player online test.** `tests/online.spec.ts`: a friend walks from the sidewalk into the Velvet Room on the same socket (no reconnect), the other player's friend list follows ("The Velvet Room [#1](https://github.com/dpologdvinity/daydaze/issues/1)"), Go to lands inside (`data-walk-in`), and stepping out reverts it.

Not in this PR: NightDecor inside city interiors (filed as a follow-up; CameraRig already uses the walk-in `cameraClearance`). Going to a friend in the same city room only switches copies and does not move you into their venue.

Refs [#668](https://github.com/dpologdvinity/daydaze/issues/668)

## Screenshots

![city-day](city-day.jpg)

*city-day*

![city-walk-in-karaoke](city-walk-in-karaoke.jpg)

*city-walk-in-karaoke*

![friends-panel](friends-panel.jpg)

*friends-panel*

![hud-city](hud-city.jpg)

*hud-city*
