# [#804 feat(ui): tokens, webfonts, the kit primitives and the stylesheet split](https://github.com/dpologdvinity/daydaze/pull/804)

https://github.com/dpologdvinity/daydaze/pull/804

Merged 2026-12-15 04:54 UTC as `9d56fbd`. [All weeks](../../../README.md)

Issues: [#786](https://github.com/dpologdvinity/daydaze/issues/786), [#787](https://github.com/dpologdvinity/daydaze/issues/787)

Previous: [#808 fix(city): draw cars' full bodies near the camera on the low tier](../../2026-W51/pr-808-fix-city-draw-cars-full-bodies-near-the/README.md) | Next: [#814 perf(city): cull low-tier interiors outside the camera view](../../2026-W51/pr-814-perf-city-cull-low-tier-interiors-outsid/README.md)

## What this PR did

Phase 1 of the UI redesign (spec: `docs/specs/2026-12-14-ui-redesign-design.md`).

- `src/client/ui/tokens.css`: every token from the spec, reduced-motion times, and the old eight variables kept as aliases.
- Self-hosted Inter (variable) and Instrument Serif (regular and italic) as `woff2` in `public/fonts/`, `font-display: swap`, recorded in `docs/assets.md` and `src/game/credits.ts`. `viewport-fit=cover` added to `index.html`.
- `src/client/ui/kit/`: `Button`, `Panel`, `Sheet`, `Chip`, `Count`, with pure Node-tested helpers (label truncation, phone breakpoint, contrast). Styled from tokens only in `styles/kit.css`. Not mounted anywhere yet; exported from `kit/index.ts` (a Knip entry).
- `styles.css` (4294 lines) is now an index of `@import` lines; its rules moved verbatim into `ui/styles/{base,hud,dock,panels,menu,dressing,closet,games,motion}.css`. Rules that share a class keep their original relative order across files. Five color literals that equal old tokens became `var(--plum)`, `var(--velvet)`, `var(--accent)` and `var(--amber)`.

No visible change expected except the typeface (Inter and Instrument Serif replace the system stacks).

## Screenshots

![hud-city](hud-city.jpg)

*hud-city*
