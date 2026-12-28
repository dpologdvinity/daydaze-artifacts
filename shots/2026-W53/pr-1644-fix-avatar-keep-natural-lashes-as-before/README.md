# [#1644 fix(avatar): keep natural lashes as before, release them, make bold, puppy and dark edge distinct](https://github.com/dpologdvinity/daydaze/pull/1644)

https://github.com/dpologdvinity/daydaze/pull/1644

Merged 2026-12-28 08:38 UTC as `533c23f`. [All weeks](../../../README.md)

Issues: [#1642](https://github.com/dpologdvinity/daydaze/issues/1642)

Previous: [#1647 feat(ui): refine photo booth session edge cases and visual details](../../2026-W53/pr-1647-feat-ui-refine-photo-booth-session-edge/README.md) | Next: [#1661 feat(art): add Meshy decor to Haunted House](../../2026-W53/pr-1661-feat-art-add-meshy-decor-to-haunted-hous/README.md)

## What this PR did

Leftovers from the [#1192](https://github.com/dpologdvinity/daydaze/issues/1192) code review:

- The lash clump offset drifted from 1.5 to 1.6 when lash styles arrived, so every doll's natural lash card shifted a little. Back to 1.5 via `(perClump - 1) / 2`.
- The lash material's starting texture (`acquireLashes("natural")`) was never released; the body cleanup now gives it back.
- Bold liner is now heavy with no flick instead of a thicker winged; puppy droops visibly (lift -0.9); dark-edge lips keep a wider dark rim (center radius 0.30).

The waterline liner is checked in the eye close-ups below (the owner reported it did not show before [#1192](https://github.com/dpologdvinity/daydaze/issues/1192) moved it below the lid edge).

Closes [#1642](https://github.com/dpologdvinity/daydaze/issues/1642)

Shots: shot=eyetile&makeup=01000400000000000000001000&hair=bald&lineup=1 shot=eyetile&makeup=71000400000000000000000000&hair=bald&lineup=1 shot=eyetile&makeup=51000400000000000000000000&hair=bald&lineup=1 shot=eyetile&makeup=21000400000000000000000000&hair=bald&lineup=1

## Screenshots

![shot-eyetile-makeup-01000400000000000000001000-hair-bald](shot-eyetile-makeup-01000400000000000000001000-hair-bald.jpg)

*shot-eyetile-makeup-01000400000000000000001000-hair-bald*

![shot-eyetile-makeup-21000400000000000000000000-hair-bald](shot-eyetile-makeup-21000400000000000000000000-hair-bald.jpg)

*shot-eyetile-makeup-21000400000000000000000000-hair-bald*

![shot-eyetile-makeup-51000400000000000000000000-hair-bald](shot-eyetile-makeup-51000400000000000000000000-hair-bald.jpg)

*shot-eyetile-makeup-51000400000000000000000000-hair-bald*

![shot-eyetile-makeup-71000400000000000000000000-hair-bald](shot-eyetile-makeup-71000400000000000000000000-hair-bald.jpg)

*shot-eyetile-makeup-71000400000000000000000000-hair-bald*
