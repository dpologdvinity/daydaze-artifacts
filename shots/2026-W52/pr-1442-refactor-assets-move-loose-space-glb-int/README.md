# [#1442 refactor(assets): move loose space-\*.glb into public/models/space/ (#1297)](https://github.com/dpologdvinity/daydaze/pull/1442)

https://github.com/dpologdvinity/daydaze/pull/1442

Merged 2026-12-24 04:16 UTC as `8376785`. [All weeks](../../../README.md)

Issues: [#1297](https://github.com/dpologdvinity/daydaze/issues/1297)

Previous: [#1462 refactor(assets): move loose doll-\*.png into public/models/doll/textures/ (#1296)](../../2026-W52/pr-1462-refactor-assets-move-loose-doll-png-into/README.md) | Next: [#1468 refactor(game): group karaoke songbook under karaoke](../../2026-W52/pr-1468-refactor-game-group-karaoke-songbook-und/README.md)

## What this PR did

Closes [#1297](https://github.com/dpologdvinity/daydaze/issues/1297). Moves `space-planet.glb` and `space-stars.glb` into `public/models/space/` and updates their two `useGLTF` URLs in `src/client/rooms/Orbit.tsx`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1442-refactor-space-models/README.md)

## Screenshots

**city-horizon-night**

| Before | After |
| --- | --- |
| <a href="city-horizon-night-before.jpg"><img src="city-horizon-night-before.jpg" width="320" alt="city-horizon-night"></a> | <a href="city-horizon-night.jpg"><img src="city-horizon-night.jpg" width="320" alt="city-horizon-night"></a> |

**city-night**

| Before | After |
| --- | --- |
| <a href="city-night-before.jpg"><img src="city-night-before.jpg" width="320" alt="city-night"></a> | <a href="city-night.jpg"><img src="city-night.jpg" width="320" alt="city-night"></a> |

**orbit**

| Before | After |
| --- | --- |
| <a href="orbit-before.jpg"><img src="orbit-before.jpg" width="320" alt="orbit"></a> | <a href="orbit.jpg"><img src="orbit.jpg" width="320" alt="orbit"></a> |
