# [#1691 feat(dialogue): Sloane's runway-theme lines and a {theme} token](https://github.com/dpologdvinity/daydaze/pull/1691)

https://github.com/dpologdvinity/daydaze/pull/1691

Merged 2026-12-28 20:25 UTC as `7915f2b`. [All weeks](../../../README.md)

Issues: [#861](https://github.com/dpologdvinity/daydaze/issues/861)

Previous: [#1690 feat(city): replace trashcan.glb with Quaternius CC0 model](../../2026-W53/pr-1690-feat-city-replace-trashcan-glb-with-quat/README.md) | Next: [#1684 feat(art): dress up the Catwalk with downloaded props and lighting](../../2026-W53/pr-1684-feat-art-dress-up-the-catwalk-with-downl/README.md)

## What this PR did

Plan task 8 of [#211](https://github.com/dpologdvinity/daydaze/issues/211): Sloane, the Catwalk host, talks about this week's runway theme.

- New `{theme}` placeholder (filled with the theme label, with `?theme=` honored; falls back to "the theme") and a `runway-theme` situation, tests first in `pick.test.ts`.
- Twelve handwritten lines in the coat-check bank, all `when: { venue: "catwalk" }`, five naming the theme and all readable for any of the eight themes.
- Sloane greets with them and taps draw from them (`TalkingNpc`'s `greet` now also accepts a situation id; existing callers pass a boolean as before).
- `content.test.ts` allows `{theme}` and checks the Catwalk lines (10+, venue-tagged, 4+ with the token).

Closes [#861](https://github.com/dpologdvinity/daydaze/issues/861)

## Screenshots

![catwalk-sloane](catwalk-sloane.jpg)

*catwalk-sloane*
