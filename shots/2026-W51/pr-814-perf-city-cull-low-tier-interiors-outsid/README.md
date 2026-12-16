# [#814 perf(city): cull low-tier interiors outside the camera view](https://github.com/dpologdvinity/daydaze/pull/814)

https://github.com/dpologdvinity/daydaze/pull/814

Merged 2026-12-15 07:11 UTC as `0517d88`. [All weeks](../../../README.md)

Issues: [#807](https://github.com/dpologdvinity/daydaze/issues/807)

Previous: [#804 feat(ui): tokens, webfonts, the kit primitives and the stylesheet split](../../2026-W51/pr-804-feat-ui-tokens-webfonts-the-kit-primitiv/README.md) | Next: [#816 feat(ui): venue card, top-right cluster and the tile Menu](../../2026-W51/pr-816-feat-ui-venue-card-top-right-cluster-and/README.md)

## What this PR did

Nightlife Row submits Pulse’s interior meshes even when its only opening is behind the camera. In a local SwiftShader capture, Pulse accounted for 65 of 257 draw calls in that view.

On the low tier, a mounted walk-in draws when the camera is inside its shell or can see a door or window. The renderer uses the final camera for each draw. The near clip can pass through an opening without hiding the room behind it. Existing placement, interaction, and material warmup still run.

Closes [#807](https://github.com/dpologdvinity/daydaze/issues/807). Unblocks the city render-budget guard in [#805](https://github.com/dpologdvinity/daydaze/issues/805).

## Screenshots

![city-day](city-day.jpg)

*city-day*
