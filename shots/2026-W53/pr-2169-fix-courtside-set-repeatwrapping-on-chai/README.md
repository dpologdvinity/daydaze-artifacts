# [#2169 fix(courtside): set RepeatWrapping on chain-link WIRE map](https://github.com/dpologdvinity/daydaze/pull/2169)

https://github.com/dpologdvinity/daydaze/pull/2169

Merged 2026-12-29 20:39 UTC as `aa4b2cc`. [All weeks](../../../README.md)

Issues: [#2052](https://github.com/dpologdvinity/daydaze/issues/2052)

Previous: [#2168 fix(galleria): alternate truss diagonals by loop index](../../2026-W53/pr-2168-fix-galleria-alternate-truss-diagonals-b/README.md) | Next: [#2131 fix(rooms): address activity room audit findings](../../2026-W53/pr-2131-fix-rooms-address-activity-room-audit-fi/README.md)

## What this PR did

Fixes [#2052](https://github.com/dpologdvinity/daydaze/issues/2052).

Sets `wrapS` and `wrapT` to `THREE.RepeatWrapping` on the courtside chain-link `WIRE` texture map (`wireMaterial` in `real/outdoor.ts` already has it).

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2169-fix-2052-courtside-wire-repeat/README.md)

## Screenshots

**courtside**

| Before | After |
| --- | --- |
| <a href="courtside-before.jpg"><img src="courtside-before.jpg" width="320" alt="courtside"></a> | <a href="courtside.jpg"><img src="courtside.jpg" width="320" alt="courtside"></a> |
