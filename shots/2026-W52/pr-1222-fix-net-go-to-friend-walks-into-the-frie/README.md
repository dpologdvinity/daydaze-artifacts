# [#1222 fix(net): Go to friend walks into the friend's venue when already in the city](https://github.com/dpologdvinity/daydaze/pull/1222)

https://github.com/dpologdvinity/daydaze/pull/1222

Merged 2026-12-22 05:30 UTC as `0379aaf`. [All weeks](../../../README.md)

Issues: [#1120](https://github.com/dpologdvinity/daydaze/issues/1120)

Previous: [#1203 fix(avatar): fit curled high pony to its source mannequin](../../2026-W52/pr-1203-fix-avatar-fit-curled-high-pony-to-its-s/README.md) | Next: [#1227 fix(client): prevent DressingStudio data-studio from staying stuck on loading](../../2026-W52/pr-1227-fix-client-prevent-dressingstudio-data-s/README.md)

## What this PR did

Closes [#1120](https://github.com/dpologdvinity/daydaze/issues/1120)

#### Summary
- Extract pure `friendTrip(here, at, venue)` in `src/net/friends.ts` so clicking **Go to friend** when already in the friend's room still switches copy and travels to the friend's walk-in doorway spawn when they are inside a walk-in venue.
- Update `FriendsPanel.tsx` to use `friendTrip` and wait for `switchCopy` to resolve `ok` before travelling.
- Add unit tests in `src/net/friends.test.ts` covering remote rooms, same-room walk-ins, street/same-room copy-only switches, and standalone rooms sharing a walk-in id.

#### Note
Opened from the existing `feat/friend-trip-same-room` branch referenced in [#1120](https://github.com/dpologdvinity/daydaze/issues/1120) (clean merge with `origin/main`).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1222-feat-friend-trip-same-room/README.md)

## Screenshots

**friends-panel**

| Before | After |
| --- | --- |
| <a href="friends-panel-before.jpg"><img src="friends-panel-before.jpg" width="320" alt="friends-panel"></a> | <a href="friends-panel.jpg"><img src="friends-panel.jpg" width="320" alt="friends-panel"></a> |
