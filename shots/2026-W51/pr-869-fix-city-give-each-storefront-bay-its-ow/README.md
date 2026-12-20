# [#869 fix(city): give each storefront bay its own shop interior photo](https://github.com/dpologdvinity/daydaze/pull/869)

https://github.com/dpologdvinity/daydaze/pull/869

Merged 2026-12-20 02:11 UTC as `2fd7a80`. [All weeks](../../../README.md)

Issues: [#795](https://github.com/dpologdvinity/daydaze/issues/795)

Previous: [#810 feat(city): plan-box stand-ins beyond the low tier's facade radius](../../2026-W51/pr-810-feat-city-plan-box-stand-ins-beyond-the/README.md) | Next: [#953 feat(city): cop career: Precinct patrol shift, Police ranks, Street XP](../../2026-W51/pr-953-feat-city-cop-career-precinct-patrol-shi/README.md)

## What this PR did

Every storefront window showed the same CLOSED sign and shelf. The shop glass vertex color's blue channel (which the shader hashes to pick one of ten photographed interiors in the atlas) was always 0, so every bay hashed to the same cells. `paneTint` now takes a per-bay photo key (blue), and the shader hashes it unquantized (the color is linearized, so the old `floor(b*50)` would have collapsed most keys).

Closes [#795](https://github.com/dpologdvinity/daydaze/issues/795)

## Screenshots

![city-day](city-day.jpg)

*city-day*
