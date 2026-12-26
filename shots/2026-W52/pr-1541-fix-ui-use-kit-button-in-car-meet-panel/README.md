# [#1541 fix(ui): use kit Button in car meet panel](https://github.com/dpologdvinity/daydaze/pull/1541)

https://github.com/dpologdvinity/daydaze/pull/1541

Merged 2026-12-26 09:13 UTC as `d3c8d4b`. [All weeks](../../../README.md)

Issues: [#1526](https://github.com/dpologdvinity/daydaze/issues/1526)

Previous: [#1537 feat(dev): add view presets, turntable, HUD hide, hi-res shot & 3D overlays](../../2026-W52/pr-1537-feat-dev-add-view-presets-turntable-hud/README.md) | Next: [#1539 feat(city): let venue staff, room crowds and queues catch, sneeze and cough colds](../../2026-W52/pr-1539-feat-city-let-venue-staff-room-crowds-an/README.md)

## What this PR did

Closes [#1526](https://github.com/dpologdvinity/daydaze/issues/1526)

The Car meets launcher and the board's buttons were raw `<button>`s (unstyled white box). They now use the UI kit `Button`.

Checked: eslint and prettier on the file; the existing `tests/client.spec.ts` locator is by role and name, so it is unaffected. Screenshot review to follow from the PR shots.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1541-fix-car-meets-button/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
