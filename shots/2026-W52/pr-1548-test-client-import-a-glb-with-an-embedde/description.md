Covers the browser-only second item of [#1525](https://github.com/dpologdvinity/daydaze/issues/1525): a real GLB with an embedded PNG goes through `loadLocalGlb` in Chromium, so the `LoadingManager` URL modifier runs and lets the `blob:` texture through.

Checked: `browser-test.yml` with grep `embedded texture` passes (1 passed). Test-only change, no screenshots.

Not done: the `setDevWeather` item (needs a DEV-aware runner such as Vitest; a separate decision) and the default-argument branches in `shop.ts` / `kit.ts`, which have no reachable caller.

Refs [#1525](https://github.com/dpologdvinity/daydaze/issues/1525)

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1548-test-browser-only-1525/README.md)