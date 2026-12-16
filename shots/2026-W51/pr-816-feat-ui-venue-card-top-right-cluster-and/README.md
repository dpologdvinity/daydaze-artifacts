# [#816 feat(ui): venue card, top-right cluster and the tile Menu](https://github.com/dpologdvinity/daydaze/pull/816)

https://github.com/dpologdvinity/daydaze/pull/816

Merged 2026-12-16 08:05 UTC as `d6025cb`. [All weeks](../../../README.md)

Issues: [#786](https://github.com/dpologdvinity/daydaze/issues/786), [#788](https://github.com/dpologdvinity/daydaze/issues/788)

Previous: [#814 perf(city): cull low-tier interiors outside the camera view](../../2026-W51/pr-814-perf-city-cull-low-tier-interiors-outsid/README.md) | Next: [#819 feat(ui): horizontal action bar, More popover and sheet, mood on the chat bar](../../2026-W51/pr-819-feat-ui-horizontal-action-bar-more-popov/README.md)

## What this PR did

Phase 2 of the UI redesign (spec `docs/specs/2026-12-14-ui-redesign-design.md`).

- **Venue card** (`VenueCard.tsx`): serif name (still `aria-live`), up to two dim lines, a coin chip (`.coins`, "N coins") and a level chip (the "Your level" group, 64 px bar). On a phone it is one line (name and coins); a tap expands it for 4 s (`venueCard.ts`, Node-tested).
- **Top-right cluster**: Dressing room, City map (city only) and Menu in one glass bar; icon-only 44 px on a phone, with `aria-label`s equal to the labels.
- **Menu** (`GameMenu.tsx`): a kit `Sheet` of icon tiles, 3 per row, with a Settings tile that opens a second pane in the same dialog (name tag title select and the Camera control). Esc, focus restore, "Menu" and "Close menu" are unchanged. City map is still a tile.
- Tests: the "city screen keeps only the essentials" test counts one more button (City map), so 5 becomes 6.

Shared lines touched outside my files, each one additive hunk: `Dressing.tsx` (the toggle is portaled into the cluster through a `toggleHost` prop, same name, `aria-expanded` and focus handling) and the Menu tiles in the Overlay menu children (icons, the Camera control moved to the Settings pane, `LadderPanel` no longer holds the title select).

Deviation from the spec: only one select (name tag title) moved to Settings. The weekly board select stays beside its leaderboard in the menu body; it is not separable from the list.

Closes [#788](https://github.com/dpologdvinity/daydaze/issues/788)
Refs [#786](https://github.com/dpologdvinity/daydaze/issues/786)

## Screenshots

![city-menu](city-menu.jpg)

*city-menu*

![closet-mirror](closet-mirror.jpg)

*closet-mirror*

![closet-wardrobe](closet-wardrobe.jpg)

*closet-wardrobe*

![hud-menu-settings](hud-menu-settings.jpg)

*hud-menu-settings*

![hud-mobile-menu](hud-mobile-menu.jpg)

*hud-mobile-menu*

![menu-ladders](menu-ladders.jpg)

*menu-ladders*
