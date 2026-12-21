Finishes the open items of [#668](https://github.com/dpologdvinity/daydaze/issues/668) after slice 1 (#864):

- **Go to friend lands inside a walk-in.** `walkInArrival(venue)` (`src/game/city/walkIns.ts`) gives the spot just inside a walk-in's doorway, facing in; the Friends panel passes it to `travel`, so a friend in the Velvet Room is reached inside the club, not at the city spawn. 18+ venues the player may not enter keep the old behavior.
- **Two-player online test.** `tests/online.spec.ts`: a friend walks from the sidewalk into the Velvet Room on the same socket (no reconnect), the other player's friend list follows ("The Velvet Room [#1](https://github.com/dpologdvinity/daydaze/issues/1)"), Go to lands inside (`data-walk-in`), and stepping out reverts it.

Not in this PR: NightDecor inside city interiors (filed as a follow-up; CameraRig already uses the walk-in `cameraClearance`). Going to a friend in the same city room only switches copies and does not move you into their venue.

Refs [#668](https://github.com/dpologdvinity/daydaze/issues/668)