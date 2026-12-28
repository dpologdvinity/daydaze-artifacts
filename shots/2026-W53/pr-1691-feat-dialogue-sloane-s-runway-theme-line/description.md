Plan task 8 of [#211](https://github.com/dpologdvinity/daydaze/issues/211): Sloane, the Catwalk host, talks about this week's runway theme.

- New `{theme}` placeholder (filled with the theme label, with `?theme=` honored; falls back to "the theme") and a `runway-theme` situation, tests first in `pick.test.ts`.
- Twelve handwritten lines in the coat-check bank, all `when: { venue: "catwalk" }`, five naming the theme and all readable for any of the eight themes.
- Sloane greets with them and taps draw from them (`TalkingNpc`'s `greet` now also accepts a situation id; existing callers pass a boolean as before).
- `content.test.ts` allows `{theme}` and checks the Catwalk lines (10+, venue-tagged, 4+ with the token).

Closes [#861](https://github.com/dpologdvinity/daydaze/issues/861)