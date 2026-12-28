# [#1671 fix(avatar): paint brows as hair, not scribbles](https://github.com/dpologdvinity/daydaze/pull/1671)

https://github.com/dpologdvinity/daydaze/pull/1671

Merged 2026-12-28 15:00 UTC as `962cf56`. [All weeks](../../../README.md)

Issues: [#1193](https://github.com/dpologdvinity/daydaze/issues/1193), [#1663](https://github.com/dpologdvinity/daydaze/issues/1663)

Previous: [#1665 feat(avatar): under-eye circles and bags, dimples and smile lines](../../2026-W53/pr-1665-feat-avatar-under-eye-circles-and-bags-d/README.md) | Next: [#1673 feat(avatar): heterochromia, a right eye with its own color](../../2026-W53/pr-1673-feat-avatar-heterochromia-a-right-eye-wi/README.md)

## What this PR did

Painted brows read as pen scribbles (#1663). `paintBrow` now draws two blurred ribbon fills (a single polygon per pass, so round-cap strokes no longer stack alpha into a solid bar, tapering to a point at the tail) under 260-480 fine tapered hairs (count scales with thickness; 0.65-0.95 px, alpha 0.22-0.55, grain upward at the head and sweeping along the tail, lighter and paler at the top edge, color varied around the brow ink). `thickness`, `arch`, `tail`, `peak`, `lift`, `reach` and `browColor` keep their meanings.
Also: the doll lab takes `?brows=<id>` (dev only) and carries [#1644](https://github.com/dpologdvinity/daydaze/issues/1644)'s `?hair=` for eye/lip tiles.

## Screenshots

![shot-eyetile-hair-bald-skin-3](shot-eyetile-hair-bald-skin-3.jpg)

*shot-eyetile-hair-bald-skin-3*

![shot-eyetile-hair-bald-skin-34](shot-eyetile-hair-bald-skin-34.jpg)

*shot-eyetile-hair-bald-skin-34*

![shot-face-hair-bald-skin-3](shot-face-hair-bald-skin-3.jpg)

*shot-face-hair-bald-skin-3*

![shot-face-hair-bald-skin-34](shot-face-hair-bald-skin-34.jpg)

*shot-face-hair-bald-skin-34*
