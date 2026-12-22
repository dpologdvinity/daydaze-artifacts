# [#1197 fix(rooms): map Clay Day wheel seat through room transform](https://github.com/dpologdvinity/daydaze/pull/1197)

https://github.com/dpologdvinity/daydaze/pull/1197

Merged 2026-12-22 02:06 UTC as `e97f69d`. [All weeks](../../../README.md)

Issues: [#1115](https://github.com/dpologdvinity/daydaze/issues/1115)

Previous: [#1123 feat(avatar): archive four hairstyles beyond saving](../../2026-W52/pr-1123-feat-avatar-archive-four-hairstyles-beyo/README.md) | Next: [#1214 fix(city): drop resolved food-bistro-rue exception from KNOWN\_BLOCKED](../../2026-W52/pr-1214-fix-city-drop-resolved-food-bistro-rue-e/README.md)

## What this PR did

Closes [#1115](https://github.com/dpologdvinity/daydaze/issues/1115)

#### Summary
- Add `src/client/rooms/pottery/seat.ts` with `wheelSeatWorld(matrixWorld, outPos)` to transform Clay Day's wheel seat position and facing yaw from room-local coordinates into world space (handles translation, Y rotation, and walk-in inset scale).
- Update `src/client/rooms/Pottery.tsx` to attach a `<group ref={room} />`, update its world matrix when a throw starts, and map `player.seat` through `wheelSeatWorld` (same `localToWorld` pattern used by `Museum.tsx` and `SealShow.tsx` after [#874](https://github.com/dpologdvinity/daydaze/issues/874)).
- Note on cleanup: `PlayerController.tsx` never writes `player.seat.position` back to `player.pos`, so clearing `player.seat = null` leaves the player at her standing position in Clay Day.

#### Audit of other rooms
Checked every `player.seat =` and `placePlayer(` call in `src/client/rooms/`:
- `Museum.tsx` and `aquarium/SealShow.tsx` already use `localToWorld`.
- `Pottery.tsx` was the only walk-in room setting `player.seat` in room-local coordinates.
- Other callers (`Fishing`, `Catwalk`, `Gym`, `SurfShack`, `AmusementPark`, `CurlingSheet`, `Skatepark`, `Courtside`, `IceRink`, `SlideRace`, `ReefDive`) are standalone (non-walk-in) rooms.

#### Tests
- `node --experimental-strip-types --test src/client/rooms/pottery/seat.test.ts src/client/rooms/pottery/session.test.ts src/game/city/walkInSeats.test.ts` (6/6 passed).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1197-fix-clay-day-wheel-seat/README.md)

## Screenshots

**clay-day**

| Before | After |
| --- | --- |
| <a href="clay-day-before.jpg"><img src="clay-day-before.jpg" width="320" alt="clay-day"></a> | <a href="clay-day.jpg"><img src="clay-day.jpg" width="320" alt="clay-day"></a> |
