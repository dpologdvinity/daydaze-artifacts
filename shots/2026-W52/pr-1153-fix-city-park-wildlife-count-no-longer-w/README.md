# [#1153 fix(city): park wildlife count no longer waits on the animals' models](https://github.com/dpologdvinity/daydaze/pull/1153)

https://github.com/dpologdvinity/daydaze/pull/1153

Merged 2026-12-21 16:31 UTC as `d04b4bd`. [All weeks](../../../README.md)

Issues: [#1093](https://github.com/dpologdvinity/daydaze/issues/1093)

Previous: [#1125 fix(avatar): sweep long-straight and mid-wavy hair back off the eyes](../../2026-W52/pr-1125-fix-avatar-sweep-long-straight-and-mid-w/README.md) | Next: [#1161 feat(avatar): keep a refit hair's own textures; hime-cut and straight-bangs at full detail](../../2026-W52/pr-1161-feat-avatar-keep-a-refit-hair-s-own-text/README.md)

## What this PR did

The park's wildlife flaked on loaded CI shards (#1093). Root cause: `ParkWildlife` sat inside the city's big park `Suspense` (trees, furniture, crowds, El line). When the player came near the park its animals' GLB models suspended and hid the whole boundary, and the `data-wildlife` count (set in an effect) waited with them. `data-wildlife` is only the count of animals to draw, so it should never wait on models or on unrelated siblings. Now `ParkWildlife` mounts outside the shared boundary and the creatures have their own `Suspense`. This also stops trees and furniture blinking out when the player first comes near the park.

Closes [#1093](https://github.com/dpologdvinity/daydaze/issues/1093)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
