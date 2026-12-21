Closes [#1009](https://github.com/dpologdvinity/daydaze/issues/1009)

The test read the wall clock right after the skip, so a slot boundary or a slow runner could fail it. It now mocks `Date` with `node:test` `mock.timers`.

Checked: `node --test src/client/city/eventClocks.test.ts` passes (11/11), prettier and eslint clean. Test-only change; no screenshots affected.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1099-fix-storm-skip-test/README.md)