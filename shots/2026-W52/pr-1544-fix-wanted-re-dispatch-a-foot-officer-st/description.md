Closes [#1519](https://github.com/dpologdvinity/daydaze/issues/1519)

A foot officer that sees the player but moves under 25% of its step for 2 s is dropped and re-dispatched through `findPursuitSpawn`, which needs a clear approach. Pure helper `stallMs` in `src/game/wanted/pursuitSpawn.ts`, with tests.

Checked: `node --test src/game/wanted/pursuitSpawn.test.ts` passes; typecheck left to CI.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1544-fix-pursuit-stall/README.md)