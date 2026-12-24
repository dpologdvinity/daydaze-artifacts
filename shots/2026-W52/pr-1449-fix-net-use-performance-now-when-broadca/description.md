Closes [#1446](https://github.com/dpologdvinity/daydaze/issues/1446)

`PlayerController.tsx` calls `startJump(performance.now(), ...)` and `jumping(performance.now())`, storing `jumpUntil` on the monotonic `performance.now()` clock. `OnlinePeers.tsx` was calling `jumping(Date.now())` (Unix epoch ms), which always returned `false`, so remote peers never saw local player jumps.

##### Change
- `src/client/net/OnlinePeers.tsx`: use `jumping(performance.now())` to match `PlayerController.tsx`.

##### Verification
- `prettier --check` clean on `src/client/net/OnlinePeers.tsx`
- `ESLINT_NO_TYPES=1 eslint` clean (0 errors / 0 warnings)
- `node --experimental-strip-types --test src/client/world/jump.test.ts` passed

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1449-fix-online-jump-clock/README.md)