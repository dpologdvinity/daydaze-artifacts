# [#2425 feat(avatar): add source-textured Kinky Puff hairstyle](https://github.com/dpologdvinity/daydaze/pull/2425)

https://github.com/dpologdvinity/daydaze/pull/2425

Merged 2027-01-02 11:39 UTC as `ac281ea`. [All weeks](../../../README.md)

Issues: [#1147](https://github.com/dpologdvinity/daydaze/issues/1147)

Previous: [#2417 feat(avatar): restore full-quality Continuum curls and curly bob](../../2026-W53/pr-2417-feat-avatar-restore-full-quality-continu/README.md) | Next: [#2581 fix(hair): preserve Miccall high bun and tail source sculpt](../../2026-W53/pr-2581-fix-hair-preserve-miccall-high-bun-and-t/README.md)

## What this PR did

Adds MotionStudioArts' CC-BY 4.0 Brown Kink Hairs 08 as Kinky Puff on both body types. Both close-range models retain all 181,544 authored triangles (180,302 hair plus 1,242 scalp), original source maps and authored normals. The original source package is archived on `original-assets`. The 1024 px twins preserve geometry for texture detail selection; both 2,774-triangle crowd variants preserve the original scalp and use simplified curl geometry to meet the distant-render budget. The distant silhouette is visibly simpler than the full-detail close-up.

Refs [#1147](https://github.com/dpologdvinity/daydaze/issues/1147)

## Screenshots

![kp-f-angle](kp-f-angle.jpg)

*kp-f-angle*

![kp-far](kp-far.jpg)

*kp-far*

![kp-m-angle](kp-m-angle.jpg)

*kp-m-angle*

![kp-near](kp-near.jpg)

*kp-near*
