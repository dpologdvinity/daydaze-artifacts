# [#1497 feat(avatar): show 3D FaceMask when coldDesk.cold.masked is on](https://github.com/dpologdvinity/daydaze/pull/1497)

https://github.com/dpologdvinity/daydaze/pull/1497

Merged 2026-12-24 09:16 UTC as `e5fdd4a`. [All weeks](../../../README.md)

Previous: [#1445 feat(audio): play recorded vehicle impact and scrape sounds](../../2026-W52/pr-1445-feat-audio-play-recorded-vehicle-impact/README.md) | Next: [#1457 feat(audio): add recorded transit and night market sounds](../../2026-W52/pr-1457-feat-audio-add-recorded-transit-and-nigh/README.md)

## What this PR did

Connects `coldDesk.cold.masked` (PR [#1360](https://github.com/dpologdvinity/daydaze/issues/1360)) directly to `<FaceMask />` (PR [#1440](https://github.com/dpologdvinity/daydaze/issues/1440)) inside `HumanDoll.tsx` when `own` is true, so toggling the mask in `ColdHud` or the dev panel shows/hides the fitted 3D medical face mask in real time with zero allocations in `useFrame`.

## Screenshots

![plaza](plaza.jpg)

*plaza*
