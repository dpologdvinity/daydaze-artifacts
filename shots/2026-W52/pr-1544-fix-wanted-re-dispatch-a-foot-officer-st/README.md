# [#1544 fix(wanted): re-dispatch a foot officer stalled on an obstacle](https://github.com/dpologdvinity/daydaze/pull/1544)

https://github.com/dpologdvinity/daydaze/pull/1544

Merged 2026-12-26 18:04 UTC as `2e928a0`. [All weeks](../../../README.md)

Issues: [#1519](https://github.com/dpologdvinity/daydaze/issues/1519)

Previous: [#1459 feat(assets): diversify named city collectibles](../../2026-W52/pr-1459-feat-assets-diversify-named-city-collect/README.md) | Next: [#1610 perf(city): disable transmission pass on instanced city props](../../2026-W52/pr-1610-perf-city-disable-transmission-pass-on-i/README.md)

## What this PR did

Closes [#1519](https://github.com/dpologdvinity/daydaze/issues/1519)

A foot officer that sees the player but moves under 25% of its step for 2 s is dropped and re-dispatched through `findPursuitSpawn`, which needs a clear approach. Pure helper `stallMs` in `src/game/wanted/pursuitSpawn.ts`, with tests.

Checked: `node --test src/game/wanted/pursuitSpawn.test.ts` passes; typecheck left to CI.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1544-fix-pursuit-stall/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
