# [#1445 feat(audio): play recorded vehicle impact and scrape sounds](https://github.com/dpologdvinity/daydaze/pull/1445)

https://github.com/dpologdvinity/daydaze/pull/1445

Merged 2026-12-24 08:26 UTC as `e4694f2`. [All weeks](../../../README.md)

Issues: [#1392](https://github.com/dpologdvinity/daydaze/issues/1392)

Previous: [#1416 feat(physics): add solid collisions, climbing, multi-tier cars, and auto-sit](../../2026-W52/pr-1416-feat-physics-add-solid-collisions-climbi/README.md) | Next: [#1497 feat(avatar): show 3D FaceMask when coldDesk.cold.masked is on](../../2026-W52/pr-1497-feat-avatar-show-3d-facemask-when-coldde/README.md)

## What this PR did

Closes [#1392](https://github.com/dpologdvinity/daydaze/issues/1392). Vehicle contacts now play six fresh CC0 recordings, with two variants each for low-energy bumper impacts, heavy crashes and sideways scrapes. The strongest meaningful parked or moving-car contact is consumed once per rendered frame, and ambient traffic and chase crashes attenuate with distance. The shared SFX bus handles mute and volume, and city preloads still begin after audio unlock. Both Ogg and MP3 files ship.

The unchanged source files and checksums are in `original-assets` at `bb962038a`. The source car crash was already archived there. The runtime credits match `docs/assets.md`.

## Screenshots

![city-day](city-day.jpg)

*city-day*
