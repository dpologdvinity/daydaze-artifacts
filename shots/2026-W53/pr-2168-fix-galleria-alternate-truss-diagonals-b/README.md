# [#2168 fix(galleria): alternate truss diagonals by loop index](https://github.com/dpologdvinity/daydaze/pull/2168)

https://github.com/dpologdvinity/daydaze/pull/2168

Merged 2026-12-29 20:39 UTC as `1a7e28d`. [All weeks](../../../README.md)

Issues: [#2056](https://github.com/dpologdvinity/daydaze/issues/2056)

Previous: [#1724 fix(avatar): root the mesh lashes on the lid margin](../../2026-W53/pr-1724-fix-avatar-root-the-mesh-lashes-on-the-l/README.md) | Next: [#2169 fix(courtside): set RepeatWrapping on chain-link WIRE map](../../2026-W53/pr-2169-fix-courtside-set-repeatwrapping-on-chai/README.md)

## What this PR did

Fixes [#2056](https://github.com/dpologdvinity/daydaze/issues/2056).

Alternates truss diagonal orientation in `galleria/shop.ts` by loop index instead of `Math.floor(z) % 4 === 0`.

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2168-fix-2056-galleria-truss-diagonals/README.md)

## Screenshots

**galleria-arch**

| Before | After |
| --- | --- |
| <a href="galleria-arch-before.jpg"><img src="galleria-arch-before.jpg" width="320" alt="galleria-arch"></a> | <a href="galleria-arch.jpg"><img src="galleria-arch.jpg" width="320" alt="galleria-arch"></a> |
