# [#1548 test(client): import a GLB with an embedded texture in the character lab](https://github.com/dpologdvinity/daydaze/pull/1548)

https://github.com/dpologdvinity/daydaze/pull/1548

Merged 2026-12-26 11:19 UTC as `8bd41ac`. [All weeks](../../../README.md)

Issues: [#1525](https://github.com/dpologdvinity/daydaze/issues/1525)

Previous: [#1550 fix(save): reconcile concurrent farm and garden harvests with receipts](../../2026-W52/pr-1550-fix-save-reconcile-concurrent-farm-and-g/README.md) | Next: [#1459 feat(assets): diversify named city collectibles](../../2026-W52/pr-1459-feat-assets-diversify-named-city-collect/README.md)

## What this PR did

Covers the browser-only second item of [#1525](https://github.com/dpologdvinity/daydaze/issues/1525): a real GLB with an embedded PNG goes through `loadLocalGlb` in Chromium, so the `LoadingManager` URL modifier runs and lets the `blob:` texture through.

Checked: `browser-test.yml` with grep `embedded texture` passes (1 passed). Test-only change, no screenshots.

Not done: the `setDevWeather` item (needs a DEV-aware runner such as Vitest; a separate decision) and the default-argument branches in `shop.ts` / `kit.ts`, which have no reachable caller.

Refs [#1525](https://github.com/dpologdvinity/daydaze/issues/1525)

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1548-test-browser-only-1525/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**rooftop-bar**

| Before | After |
| --- | --- |
| <a href="rooftop-bar-before.jpg"><img src="rooftop-bar-before.jpg" width="320" alt="rooftop-bar"></a> | <a href="rooftop-bar.jpg"><img src="rooftop-bar.jpg" width="320" alt="rooftop-bar"></a> |

**storefront-skylark**

| Before | After |
| --- | --- |
| <a href="storefront-skylark-before.jpg"><img src="storefront-skylark-before.jpg" width="320" alt="storefront-skylark"></a> | <a href="storefront-skylark.jpg"><img src="storefront-skylark.jpg" width="320" alt="storefront-skylark"></a> |
