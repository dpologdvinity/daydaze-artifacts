# [#2160 fix(open-water): flip seabed triangle winding](https://github.com/dpologdvinity/daydaze/pull/2160)

https://github.com/dpologdvinity/daydaze/pull/2160

Merged 2026-12-29 20:38 UTC as `9f9bd8b`. [All weeks](../../../README.md)

Issues: [#2068](https://github.com/dpologdvinity/daydaze/issues/2068)

Previous: [#1724 fix(avatar): root the mesh lashes on the lid margin](../../2026-W53/pr-1724-fix-avatar-root-the-mesh-lashes-on-the-l/README.md) | Next: [#2161 fix(aquarium): arch shark-tunnel glass half-pipe over aisle](../../2026-W53/pr-2161-fix-aquarium-arch-shark-tunnel-glass-hal/README.md)

## What this PR did

Fixes [#2068](https://github.com/dpologdvinity/daydaze/issues/2068).

Flips seabed triangle winding in `OpenWater.tsx` from `(a, a+2, a+1, a+1, a+2, a+3)` to `(a, a+1, a+2, a+1, a+3, a+2)` so normals point upward.

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2160-fix-2068-open-water-seabed-winding/README.md)

## Screenshots

**open-water**

| Before | After |
| --- | --- |
| <a href="open-water-before.jpg"><img src="open-water-before.jpg" width="320" alt="open-water"></a> | <a href="open-water.jpg"><img src="open-water.jpg" width="320" alt="open-water"></a> |
