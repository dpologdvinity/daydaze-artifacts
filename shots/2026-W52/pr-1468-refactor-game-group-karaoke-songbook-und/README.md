# [#1468 refactor(game): group karaoke songbook under karaoke](https://github.com/dpologdvinity/daydaze/pull/1468)

https://github.com/dpologdvinity/daydaze/pull/1468

Merged 2026-12-24 04:31 UTC as `3e41d8b`. [All weeks](../../../README.md)

Issues: [#1281](https://github.com/dpologdvinity/daydaze/issues/1281)

Previous: [#1442 refactor(assets): move loose space-\*.glb into public/models/space/ (#1297)](../../2026-W52/pr-1442-refactor-assets-move-loose-space-glb-int/README.md) | Next: [#1465 fix(art): preserve fitted jacket seam precision in meshopt](../../2026-W52/pr-1465-fix-art-preserve-fitted-jacket-seam-prec/README.md)

## What this PR did

Closes [#1281](https://github.com/dpologdvinity/daydaze/issues/1281). Relocate the six songbook files and their guide under `src/game/karaoke/book/`. Update the songbook imports, documentation links, screenshot-selection rule and its test. Song data is byte-for-byte identical except for updated source/import path text.

## Screenshots

**karaoke-songbook-genres**

| Before | After |
| --- | --- |
| <a href="karaoke-songbook-genres-before.jpg"><img src="karaoke-songbook-genres-before.jpg" width="320" alt="karaoke-songbook-genres"></a> | <a href="karaoke-songbook-genres.jpg"><img src="karaoke-songbook-genres.jpg" width="320" alt="karaoke-songbook-genres"></a> |
