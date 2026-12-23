# [#1340 refactor(game): move karaoke files into src/game/karaoke/](https://github.com/dpologdvinity/daydaze/pull/1340)

https://github.com/dpologdvinity/daydaze/pull/1340

Merged 2026-12-23 05:55 UTC as `55ad2be`. [All weeks](../../../README.md)

Issues: [#1277](https://github.com/dpologdvinity/daydaze/issues/1277)

Previous: [#1264 fix(avatar): refit three miccall hairstyles with original textures](../../2026-W52/pr-1264-fix-avatar-refit-three-miccall-hairstyle/README.md) | Next: [#1358 feat(city): make all outdoor land walkable to shoreline](../../2026-W52/pr-1358-feat-city-make-all-outdoor-land-walkable/README.md)

## What this PR did

Closes [#1277](https://github.com/dpologdvinity/daydaze/issues/1277)

Moves `karaoke`, `karaokeDuet`, `karaokeGame`, `karaokeSongs`, and `karaokeTypes` (and matching `.test.ts` files) into `src/game/karaoke/`, updates imports across the repo, and adds `src/game/karaoke/README.md`. Unblocks [#1281](https://github.com/dpologdvinity/daydaze/issues/1281) (`karaokeBook/` -> `karaoke/book/`).

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1340-refactor-karaoke-1277/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**friends-panel**

| Before | After |
| --- | --- |
| <a href="friends-panel-before.jpg"><img src="friends-panel-before.jpg" width="320" alt="friends-panel"></a> | <a href="friends-panel.jpg"><img src="friends-panel.jpg" width="320" alt="friends-panel"></a> |

**karaoke-songbook-genres**

| Before | After |
| --- | --- |
| <a href="karaoke-songbook-genres-before.jpg"><img src="karaoke-songbook-genres-before.jpg" width="320" alt="karaoke-songbook-genres"></a> | <a href="karaoke-songbook-genres.jpg"><img src="karaoke-songbook-genres.jpg" width="320" alt="karaoke-songbook-genres"></a> |

**karaoke**

| Before | After |
| --- | --- |
| <a href="karaoke-before.jpg"><img src="karaoke-before.jpg" width="320" alt="karaoke"></a> | <a href="karaoke.jpg"><img src="karaoke.jpg" width="320" alt="karaoke"></a> |

**peer-card**

| Before | After |
| --- | --- |
| <a href="peer-card-before.jpg"><img src="peer-card-before.jpg" width="320" alt="peer-card"></a> | <a href="peer-card.jpg"><img src="peer-card.jpg" width="320" alt="peer-card"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |
