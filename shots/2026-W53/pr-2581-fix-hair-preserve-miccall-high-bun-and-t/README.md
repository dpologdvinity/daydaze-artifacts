# [#2581 fix(hair): preserve Miccall high bun and tail source sculpt](https://github.com/dpologdvinity/daydaze/pull/2581)

https://github.com/dpologdvinity/daydaze/pull/2581

Merged 2027-01-02 11:41 UTC as `5f0f0da`. [All weeks](../../../README.md)

Issues: [#1109](https://github.com/dpologdvinity/daydaze/issues/1109), [#1126](https://github.com/dpologdvinity/daydaze/issues/1126), [#1127](https://github.com/dpologdvinity/daydaze/issues/1127)

Previous: [#2417 feat(avatar): restore full-quality Continuum curls and curly bob](../../2026-W53/pr-2417-feat-avatar-restore-full-quality-continu/README.md) | Next: [#2590 feat(city): give City Trust a circular medallion facade accent](../../2026-W53/pr-2590-feat-city-give-city-trust-a-circular-med/README.md)

## What this PR did

Refs [#1127](https://github.com/dpologdvinity/daydaze/issues/1127), [#1109](https://github.com/dpologdvinity/daydaze/issues/1109), [#1126](https://github.com/dpologdvinity/daydaze/issues/1126).

Refit Miccall's High bun and tail on both bodies using the source pack's common head frame. The ponytail's own crown bounds include its high rear locks, causing the previous independent fitting to misplace the crown and fringe. The shared Straight bangs reference is shifted by the source scene's exact row offset. Each near export retains all **4,084 original source triangles** and byte-identical original 512 px baked diffuse PNG, plus a fitted 680-triangle scalp layer for the source's open crown. The UV-correspondence shape audit confirmed the original sculpt's edge proportions remain at 1.0× after uniform fitting. The source colors remain selectable and tintable. Hair motion and the pony attachment point are retained.

The distant variants each have 2,711 triangles. Both body anchors and the source-color chooser tile were regenerated. The CC-BY 4.0 original is archived on `original-assets` at 274d8375f2ba113647e217df901aa209cb7a2124.

## Screenshots

![hb-f](hb-f.jpg)

*hb-f*

![hb-m](hb-m.jpg)

*hb-m*

![high-bun-pony-far](high-bun-pony-far.jpg)

*high-bun-pony-far*

![high-bun-pony-near](high-bun-pony-near.jpg)

*high-bun-pony-near*
