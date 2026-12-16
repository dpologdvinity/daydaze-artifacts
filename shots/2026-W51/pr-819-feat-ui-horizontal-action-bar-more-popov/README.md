# [#819 feat(ui): horizontal action bar, More popover and sheet, mood on the chat bar](https://github.com/dpologdvinity/daydaze/pull/819)

https://github.com/dpologdvinity/daydaze/pull/819

Merged 2026-12-16 10:34 UTC as `94ca41d`. [All weeks](../../../README.md)

Issues: [#786](https://github.com/dpologdvinity/daydaze/issues/786), [#789](https://github.com/dpologdvinity/daydaze/issues/789)

Previous: [#816 feat(ui): venue card, top-right cluster and the tile Menu](../../2026-W51/pr-816-feat-ui-venue-card-top-right-cluster-and/README.md) | Next: [#825 fix(camera): keep the city's wide shot on the player, not the plaza](../../2026-W51/pr-825-fix-camera-keep-the-city-s-wide-shot-on/README.md)

## What this PR did

Phase 3 of the UI redesign (spec: `docs/specs/2026-12-14-ui-redesign-design.md`): the dock becomes a row of kit controls.

- Action bar (`.dock-actions`, group "Room actions"): up to three actions in a row (two on a phone), the first `primary`, the rest `secondary`, then "More actions" with a `Count` badge. More is a popover above the bar on a desktop and a `Sheet` on a phone. Ranking is the new pure `layoutActions` / `dockSlots` in `src/game/dockActions.ts`.
- Mood (`MoodSwitch.tsx`, radiogroup "Mood") is an icon-and-label control attached to the left end of the chat bar; the dance and hold pickers open above it.
- Chat bar: glass, max 520 px, "Say" is a `primary` button. On a phone it is a 44 px speech button right of the mood control; a tap opens the input over the action bar, Enter or Say sends and collapses it (`chatState.ts`).
- Venue nav (the room's games and shops, `venue-games`) is compact chips stacked up the bottom right; the Menu button stays beside it until phase 2 moves it.
- Safe-area insets on the bottom edges; tokens only.

Shared-file touches, each small: `dressing.css` loses its phone `.dock`, `.dock-modes`, `.dock-actions`, `.chat` overrides (they would beat the new dock rules); `ui/README.md` gains rows for the new files; `tests/client.spec.ts` updates the "city dock shows one action" test, whose contract (exactly one action in the bar) is the thing this PR changes; `ChatBar` draws into a slot in the Overlay via a portal, so `App.tsx` is untouched.

Behavior notes: the chat bar now lives in the dock, so it hides while driving with the rest of the dock (it stayed up before). `HoldPicker` lives in `DancePicker.tsx`, so there is no separate file.

Closes [#789](https://github.com/dpologdvinity/daydaze/issues/789)
Refs [#786](https://github.com/dpologdvinity/daydaze/issues/786)

## Screenshots

![hud-city](hud-city.jpg)

*hud-city*

![hud-el-more](hud-el-more.jpg)

*hud-el-more*

![hud-mobile-chat](hud-mobile-chat.jpg)

*hud-mobile-chat*

![hud-mobile-dance](hud-mobile-dance.jpg)

*hud-mobile-dance*

![hud-mobile](hud-mobile.jpg)

*hud-mobile*

![hud-venue-nav](hud-venue-nav.jpg)

*hud-venue-nav*
