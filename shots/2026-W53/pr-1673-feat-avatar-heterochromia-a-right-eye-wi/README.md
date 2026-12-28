# [#1673 feat(avatar): heterochromia, a right eye with its own color](https://github.com/dpologdvinity/daydaze/pull/1673)

https://github.com/dpologdvinity/daydaze/pull/1673

Merged 2026-12-28 18:07 UTC as `9ec04ba`. [All weeks](../../../README.md)

Issues: [#1193](https://github.com/dpologdvinity/daydaze/issues/1193), [#1672](https://github.com/dpologdvinity/daydaze/issues/1672)

Previous: [#1671 fix(avatar): paint brows as hair, not scribbles](../../2026-W53/pr-1671-fix-avatar-paint-brows-as-hair-not-scrib/README.md) | Next: [#1670 feat(avatar): any skin color, not only the catalog tones](../../2026-W53/pr-1670-feat-avatar-any-skin-color-not-only-the/README.md)

## What this PR did

From [#1193](https://github.com/dpologdvinity/daydaze/issues/1193) (face likeness): both eyes shared one iris color. Now the right eye can have its own.

- The face code gains an optional second `|` segment for the right eye's color (the left segment may be empty when the left eye wears a catalog color). Codes without one decode as before, both eyes alike.
- Both eyeballs are one mesh with one material, so the eye shader samples a second iris texture on the right side (the vertex's model x below zero, read before skinning) when a right color is set; the pupil-size and bloodshot effects apply to both. The second texture comes from the shared iris cache.
- The mirror's Eyes group gets a **Right eye** choice: same as left, or its own color with its own picker.
- A "Heterochromia" appearance case joins the eye-color gallery; the `face` field's wire limit is 64 so the longest code (two custom irises, every slider) fits.

Stacked on [#1670](https://github.com/dpologdvinity/daydaze/issues/1670) (base `feat/skin-color`); GitHub retargets as the stack merges.

Closes [#1672](https://github.com/dpologdvinity/daydaze/issues/1672). Refs [#1193](https://github.com/dpologdvinity/daydaze/issues/1193).

Shots: shot=eyetile&eye2=3f7a4a&hair=bald&lineup=1 shot=face&eye2=3f7a4a&hair=bald&lineup=1

## Screenshots

![shot-eyetile-eye2-3f7a4a-hair-bald](shot-eyetile-eye2-3f7a4a-hair-bald.jpg)

*shot-eyetile-eye2-3f7a4a-hair-bald*

![shot-face-eye2-3f7a4a-hair-bald](shot-face-eye2-3f7a4a-hair-bald.jpg)

*shot-face-eye2-3f7a4a-hair-bald*
