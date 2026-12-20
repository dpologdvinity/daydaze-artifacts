Moves the Blowout Bar, Clay Day, Gallery 44, Dog-Ear Books, Daydaze Motors, the Uptown Aquarium and the Museo ng Little Manila into their city buildings: walk through the door, no fade or teleport. Part of [#663](https://github.com/dpologdvinity/daydaze/issues/663).

- Shells and lots for the seven venues (`walkInShells.ts`, `walkIns.ts`); pottery's and the aquarium's floors move to `clubFloors.ts` to avoid a cycle with `layout.ts`.
- The dealership's lot widens from 22 to 26 m for its 24.6 m shell.
- The threshold strip now reaches the sidewalk on fronts set back from it (Arts District 2 m, museum 3 m).
- Rooms' NPCs skip the street greeting when embedded; the seal show no longer clears other camera holders.
- Tests that expected teleport doors for these venues are removed.
- Not in this PR: the other Arts District fronts (arcade bar, catwalk, vinyl vault and so on) and the jail (stays a trip); windows on the new shells (they are lit doorways like the clubs).