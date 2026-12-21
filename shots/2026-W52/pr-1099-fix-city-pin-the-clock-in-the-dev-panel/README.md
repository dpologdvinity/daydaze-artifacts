# [#1099 fix(city): pin the clock in the dev panel storm skip test](https://github.com/dpologdvinity/daydaze/pull/1099)

https://github.com/dpologdvinity/daydaze/pull/1099

Merged 2026-12-21 05:37 UTC as `006053a`. [All weeks](../../../README.md)

Issues: [#1009](https://github.com/dpologdvinity/daydaze/issues/1009)

Previous: [#1101 fix(ui): zoom the closet camera on the head for the hair tab](../../2026-W52/pr-1101-fix-ui-zoom-the-closet-camera-on-the-hea/README.md) | Next: [#1096 fix(ui): peer card is clipped at the right edge of a 1280px viewport](../../2026-W52/pr-1096-fix-ui-peer-card-is-clipped-at-the-right/README.md)

## What this PR did

Closes [#1009](https://github.com/dpologdvinity/daydaze/issues/1009)

The test read the wall clock right after the skip, so a slot boundary or a slow runner could fail it. It now mocks `Date` with `node:test` `mock.timers`.

Checked: `node --test src/client/city/eventClocks.test.ts` passes (11/11), prettier and eslint clean. Test-only change; no screenshots affected.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1099-fix-storm-skip-test/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
