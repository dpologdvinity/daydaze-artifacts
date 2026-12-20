# [#864 feat(net): derive the venue from position for presence, visits and panels (#668)](https://github.com/dpologdvinity/daydaze/pull/864)

https://github.com/dpologdvinity/daydaze/pull/864

Merged 2026-12-20 23:30 UTC as `ad8282d`. [All weeks](../../../README.md)

Issues: [#668](https://github.com/dpologdvinity/daydaze/issues/668)

Previous: [#1010 feat(art): add Meshy decor to skyline A (Arcade Square, Glass Tower, Museum, Exchange Block)](../../2026-W51/pr-1010-feat-art-add-meshy-decor-to-skyline-a-ar/README.md) | Next: [#982 feat(avatar): add a visual character appearance editor](../../2026-W51/pr-982-feat-avatar-add-a-visual-character-appea/README.md)

## What this PR did

Refs [#668](https://github.com/dpologdvinity/daydaze/issues/668) (stays open until the online test and the leftovers below land).

**What**
- `venueFor`/`useVenue`: the Overlay venue blocks, RoomAudio and the album-visit / event-night effects read the walk-in venue she stands in, not the raw transport room.
- Server: `RoomCore` derives each occupant's venue from the clamped accepted position (`walkInVenueAt`); no client-sent venue exists. A venue change reports to the Directory, so presence follows a walk-in without a reconnect.
- Directory: `presence.venue` (column added on wake for old stores); friends' `room.venue` and per-copy `venues` counts in `GET /api/rooms/:id`. `full`/`pick` still use the whole copy's count, so a quiet venue in a full copy stays full.
- Visits: a walk-in venue's visit needs the server to have seen her inside (`409 not-in-venue`, which the client already keeps queued; it now retries every 30 s).

**Checked**: unit tests for roomCore, directoryCore, progressCore, friends, api, walkIns (all pass); eslint with worker types. Typecheck and browser tests left to CI.

**Not in this PR (follow-ups on [#668](https://github.com/dpologdvinity/daydaze/issues/668))**: the two-player online test for a friend's location changing in the city; NightDecor/CameraRig (room-local geometry); server wall/blocker validation of positions (it clamps to city bounds only, so a client can still claim a position inside a venue it could not walk to); offline-earned visits for walk-ins; Go to friend routing inside a venue.

#### Summary by Sourcery

Derive a player's venue from their accepted city position and use it consistently across presence, venue experiences, and visit tracking.

New Features:
- Show a player's walk-in venue in friend presence and expose per-venue occupant counts in room-copy listings.

Bug Fixes:
- Require players to be present in a walk-in venue before awarding its visit, while keeping queued visits available for retry.

Enhancements:
- Use the player's current venue, rather than only the transport room, for venue panels, games, audio, and visit/event-night tracking.
- Update directory presence when players enter or leave a walk-in venue without reconnecting; preserve whole-copy capacity and selection behavior.

Tests:
- Add coverage for venue-derived presence, friend updates, venue counts, visit verification, API validation, and queued visit handling; extend the smoke test to exercise a walk-in end to end.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/864-feat-venue-at-position/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

![friends-panel](friends-panel.jpg)

*friends-panel*

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |

**weekly-board**

| Before | After |
| --- | --- |
| <a href="weekly-board-before.jpg"><img src="weekly-board-before.jpg" width="320" alt="weekly-board"></a> | <a href="weekly-board.jpg"><img src="weekly-board.jpg" width="320" alt="weekly-board"></a> |
