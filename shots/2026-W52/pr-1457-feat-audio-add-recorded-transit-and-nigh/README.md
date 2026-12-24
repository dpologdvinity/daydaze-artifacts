# [#1457 feat(audio): add recorded transit and night market sounds](https://github.com/dpologdvinity/daydaze/pull/1457)

https://github.com/dpologdvinity/daydaze/pull/1457

Merged 2026-12-24 10:22 UTC as `8b45321`. [All weeks](../../../README.md)

Issues: [#1394](https://github.com/dpologdvinity/daydaze/issues/1394)

Previous: [#1497 feat(avatar): show 3D FaceMask when coldDesk.cold.masked is on](../../2026-W52/pr-1497-feat-avatar-show-3d-facemask-when-coldde/README.md) | Next: [#1380 feat(city): add textured street food carts and vans](../../2026-W52/pr-1380-feat-city-add-textured-street-food-carts/README.md)

## What this PR did

Closes [#1394](https://github.com/dpologdvinity/daydaze/issues/1394). Replace the previous bus and ice-cream truck sounds with recorded door-open, door-close, brake, idle and moving engine sounds, plus a public-domain ice-cream jingle. Add a low-volume night-market crowd bed and frying-pan sizzle when the scheduled market is open and the player is nearby. Door effects follow actual stop transitions, so boarding and walking near a waiting bus do not replay them. Loops use the shared SFX bus and fade out when the source closes, leaves earshot or unmounts. All eight recordings ship in Ogg and MP3, with the unchanged sources already on `original-assets/audio/transit/`.

## Screenshots

![city-day](city-day.jpg)

*city-day*
