Offline fashion show in the Runway Walk (plan task 3 of [#211](https://github.com/dpologdvinity/daydaze/issues/211), spec `docs/specs/2026-12-19-catwalk-fashion-show-design.md`).

- The card shows this week's theme (`?theme=<id>` pins one) and a two-word read of the current outfit before a walk.
- When the music ends, an NPC crowd verdict and a fit score show on the card (`data-fit-score`) and the score is paid as a `fit-check` prize next to the runway prize.
- The prize desk queues scores, so the runway and fit-check awards both post. The second waits until the first card is dismissed (the review note on [#865](https://github.com/dpologdvinity/daydaze/issues/865)).
- `routineSession` gets optional `onStart`/`onOver`/`onLeave` hooks; the gym, rink and aquarium pass none and are unchanged.
- App mirrors `save.look` into a small `ownLook` store so panels can read the outfit.

Left for the next tasks: crowd reaction and Runway night bonus (#857), Sloane's lines (#861), online voting (#858-[#860](https://github.com/dpologdvinity/daydaze/issues/860)).

Closes [#856](https://github.com/dpologdvinity/daydaze/issues/856)