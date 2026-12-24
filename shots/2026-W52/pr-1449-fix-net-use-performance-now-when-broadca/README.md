# [#1449 fix(net): use performance.now() when broadcasting player jump state](https://github.com/dpologdvinity/daydaze/pull/1449)

https://github.com/dpologdvinity/daydaze/pull/1449

Merged 2026-12-24 02:02 UTC as `6fea5d9`. [All weeks](../../../README.md)

Issues: [#1446](https://github.com/dpologdvinity/daydaze/issues/1446)

Previous: [#1384 fix(avatar): restore eleven further original MakeHuman hair textures](../../2026-W52/pr-1384-fix-avatar-restore-eleven-further-origin/README.md) | Next: [#1452 fix(avatar): preserve unlit original hair materials](../../2026-W52/pr-1452-fix-avatar-preserve-unlit-original-hair/README.md)

## What this PR did

Closes [#1446](https://github.com/dpologdvinity/daydaze/issues/1446)

`PlayerController.tsx` calls `startJump(performance.now(), ...)` and `jumping(performance.now())`, storing `jumpUntil` on the monotonic `performance.now()` clock. `OnlinePeers.tsx` was calling `jumping(Date.now())` (Unix epoch ms), which always returned `false`, so remote peers never saw local player jumps.

##### Change
- `src/client/net/OnlinePeers.tsx`: use `jumping(performance.now())` to match `PlayerController.tsx`.

##### Verification
- `prettier --check` clean on `src/client/net/OnlinePeers.tsx`
- `ESLINT_NO_TYPES=1 eslint` clean (0 errors / 0 warnings)
- `node --experimental-strip-types --test src/client/world/jump.test.ts` passed

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1449-fix-online-jump-clock/README.md)

## Screenshots

**friends-panel**

| Before | After |
| --- | --- |
| <a href="friends-panel-before.jpg"><img src="friends-panel-before.jpg" width="320" alt="friends-panel"></a> | <a href="friends-panel.jpg"><img src="friends-panel.jpg" width="320" alt="friends-panel"></a> |

**peer-card**

| Before | After |
| --- | --- |
| <a href="peer-card-before.jpg"><img src="peer-card-before.jpg" width="320" alt="peer-card"></a> | <a href="peer-card.jpg"><img src="peer-card.jpg" width="320" alt="peer-card"></a> |
