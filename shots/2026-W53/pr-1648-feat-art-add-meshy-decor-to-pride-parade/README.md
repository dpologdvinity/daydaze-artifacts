# [#1648 feat(art): add Meshy decor to Pride parade float](https://github.com/dpologdvinity/daydaze/pull/1648)

https://github.com/dpologdvinity/daydaze/pull/1648

Merged 2026-12-28 11:20 UTC as `215bfaa`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#897](https://github.com/dpologdvinity/daydaze/issues/897)

Previous: [#1660 feat(art): add Meshy decor to Sugar Rush](../../2026-W53/pr-1660-feat-art-add-meshy-decor-to-sugar-rush/README.md) | Next: [#1668 feat(avatar): skin texture, blemishes and scars](../../2026-W53/pr-1668-feat-avatar-skin-texture-blemishes-and-s/README.md)

## What this PR did

Adds the archived Meshy Sunrise Pride Float (`fairground-pride-celestial-float`) to the Pride parade as a celestial trailer towed behind the lead float's pickup truck, on a drawbar, along the existing straight boardwalk lane (`TOWED_FLOAT` in `src/game/city/events/parade.ts`). Zero new Meshy credits; vendored under `public/models/meshy/pride-parade-float/` with checksum in `art/pride-parade-float/README.md`; `docs/assets.md` and `credits.ts` updated together. Loaded through `AssetSlot` so a failed load leaves the rest of the parade rolling.

Closes [#897](https://github.com/dpologdvinity/daydaze/issues/897) (part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)).

## Screenshots

**city-parade-float**

| Before | After |
| --- | --- |
| <a href="city-parade-float-before.jpg"><img src="city-parade-float-before.jpg" width="320" alt="city-parade-float"></a> | <a href="city-parade-float.jpg"><img src="city-parade-float.jpg" width="320" alt="city-parade-float"></a> |

![city-parade-towed-float](city-parade-towed-float.jpg)

*city-parade-towed-float*
