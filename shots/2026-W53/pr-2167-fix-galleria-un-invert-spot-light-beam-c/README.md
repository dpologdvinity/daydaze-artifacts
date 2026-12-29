# [#2167 fix(galleria): un-invert spot-light beam cones](https://github.com/dpologdvinity/daydaze/pull/2167)

https://github.com/dpologdvinity/daydaze/pull/2167

Merged 2026-12-29 20:39 UTC as `85e46bf`. [All weeks](../../../README.md)

Issues: [#2057](https://github.com/dpologdvinity/daydaze/issues/2057)

Previous: [#2166 fix(studio): point piano mic stand booms toward piano](../../2026-W53/pr-2166-fix-studio-point-piano-mic-stand-booms-t/README.md) | Next: [#2168 fix(galleria): alternate truss diagonals by loop index](../../2026-W53/pr-2168-fix-galleria-alternate-truss-diagonals-b/README.md)

## What this PR did

Fixes [#2057](https://github.com/dpologdvinity/daydaze/issues/2057).

Removes the `[Math.PI, 0, 0]` rotation from spot-light beam cones in `galleria/windows.ts` so the apex sits at the lamp.

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2167-fix-2057-galleria-spot-beams/README.md)

## Screenshots

**galleria-arch**

| Before | After |
| --- | --- |
| <a href="galleria-arch-before.jpg"><img src="galleria-arch-before.jpg" width="320" alt="galleria-arch"></a> | <a href="galleria-arch.jpg"><img src="galleria-arch.jpg" width="320" alt="galleria-arch"></a> |
