# [#1680 feat(catwalk): offline fashion show in the Runway Walk](https://github.com/dpologdvinity/daydaze/pull/1680)

https://github.com/dpologdvinity/daydaze/pull/1680

Merged 2026-12-28 18:09 UTC as `a7377a9`. [All weeks](../../../README.md)

Issues: [#856](https://github.com/dpologdvinity/daydaze/issues/856)

Previous: [#1670 feat(avatar): any skin color, not only the catalog tones](../../2026-W53/pr-1670-feat-avatar-any-skin-color-not-only-the/README.md) | Next: [#1690 feat(city): replace trashcan.glb with Quaternius CC0 model](../../2026-W53/pr-1690-feat-city-replace-trashcan-glb-with-quat/README.md)

## What this PR did

Offline fashion show in the Runway Walk (plan task 3 of [#211](https://github.com/dpologdvinity/daydaze/issues/211), spec `docs/specs/2026-12-19-catwalk-fashion-show-design.md`).

- The card shows this week's theme (`?theme=<id>` pins one) and a two-word read of the current outfit before a walk.
- When the music ends, an NPC crowd verdict and a fit score show on the card (`data-fit-score`) and the score is paid as a `fit-check` prize next to the runway prize.
- The prize desk queues scores, so the runway and fit-check awards both post. The second waits until the first card is dismissed (the review note on [#865](https://github.com/dpologdvinity/daydaze/issues/865)).
- `routineSession` gets optional `onStart`/`onOver`/`onLeave` hooks; the gym, rink and aquarium pass none and are unchanged.
- App mirrors `save.look` into a small `ownLook` store so panels can read the outfit.

Left for the next tasks: crowd reaction and Runway night bonus (#857), Sloane's lines (#861), online voting (#858-[#860](https://github.com/dpologdvinity/daydaze/issues/860)).

Closes [#856](https://github.com/dpologdvinity/daydaze/issues/856)

## Screenshots

![catwalk-theme](catwalk-theme.jpg)

*catwalk-theme*
