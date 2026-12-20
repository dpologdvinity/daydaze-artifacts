# [#874 feat(city): the Arts District shops, gallery, museum, aquarium and dealership are walk-ins](https://github.com/dpologdvinity/daydaze/pull/874)

https://github.com/dpologdvinity/daydaze/pull/874

Merged 2026-12-20 06:55 UTC as `40429a2`. [All weeks](../../../README.md)

Issues: [#663](https://github.com/dpologdvinity/daydaze/issues/663), [#671](https://github.com/dpologdvinity/daydaze/issues/671)

Previous: [#937 fix(city): spot shots stand on the sidewalk, square to the door, clear of poles](../../2026-W51/pr-937-fix-city-spot-shots-stand-on-the-sidewal/README.md) | Next: [#863 feat(city): flash mob and celebrity sighting as joinable city events](../../2026-W51/pr-863-feat-city-flash-mob-and-celebrity-sighti/README.md)

## What this PR did

Moves the Blowout Bar, Clay Day, Gallery 44, Dog-Ear Books, Daydaze Motors, the Uptown Aquarium and the Museo ng Little Manila into their city buildings: walk through the door, no fade or teleport. Part of [#663](https://github.com/dpologdvinity/daydaze/issues/663).

- Shells and lots for the seven venues (`walkInShells.ts`, `walkIns.ts`); pottery's and the aquarium's floors move to `clubFloors.ts` to avoid a cycle with `layout.ts`.
- The dealership's lot widens from 22 to 26 m for its 24.6 m shell.
- The threshold strip now reaches the sidewalk on fronts set back from it (Arts District 2 m, museum 3 m).
- Rooms' NPCs skip the street greeting when embedded; the seal show no longer clears other camera holders.
- Tests that expected teleport doors for these venues are removed.
- Not in this PR: the other Arts District fronts (arcade bar, catwalk, vinyl vault and so on) and the jail (stays a trip); windows on the new shells (they are lit doorways like the clubs).

## Screenshots

**aquarium**

| Before | After |
| --- | --- |
| <a href="aquarium-before.jpg"><img src="aquarium-before.jpg" width="320" alt="aquarium"></a> | <a href="aquarium.jpg"><img src="aquarium.jpg" width="320" alt="aquarium"></a> |

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
