# [#2613 feat(city): add physical secret clue chain and journal](https://github.com/dpologdvinity/daydaze/pull/2613)

https://github.com/dpologdvinity/daydaze/pull/2613

Merged 2027-01-02 12:57 UTC as `ba35d67`. [All weeks](../../../README.md)

Issues: [#2540](https://github.com/dpologdvinity/daydaze/issues/2540)

Previous: [#2580 feat(events): annual festival registry, clock, calendar and previews](../../2026-W53/pr-2580-feat-events-annual-festival-registry-clo/README.md) | Next: [#2617 fix(avatar): fill distant eye sockets with lightweight skinned eyes](../../2026-W53/pr-2617-fix-avatar-fill-distant-eye-sockets-with/README.md)

## What this PR did

Closes [#2540](https://github.com/dpologdvinity/daydaze/issues/2540).

The Lantern Loop is a permanent, year-round secret chain through the museum, Community Garden, Starboard Marina and Uptown Aquarium. A real gold clue stand appears at each next stop. Players approach it, inspect the clue from a compact keyboard/touch-accessible journal, and follow the environmental hint or optional destination name. The last stop is an amber lantern, visually distinct from the earlier notes. The completed keepsake remains readable at the museum and aquarium.

The App checks the actual transport room, current walk-in floor and physical distance again at the save boundary. Progress merges monotonically across saves, tabs and account devices, with no cross-profile sharing. The final keepsake and one 50 Fame XP claim use the existing hobby-milestone ledger: guests pay locally and accounts settle on the server. No arbitrary client score or repeat payout. No new external assets.

Claude began the journal and panel implementation; Codex finished the physical interactions, accessible UI, permanent save and account reward integration, and tests.

## Screenshots

![room-city-at-264-4-16](room-city-at-264-4-16.jpg)

*room-city-at-264-4-16*

![room-museum](room-museum.jpg)

*room-museum*
