# [#1538 feat(dev): add Audio tab, Net filter, Player extras, CommandPalette & opacity](https://github.com/dpologdvinity/daydaze/pull/1538)

https://github.com/dpologdvinity/daydaze/pull/1538

Merged 2026-12-26 05:38 UTC as `8d83436`. [All weeks](../../../README.md)

Previous: [#1478 feat(assets): display plated home cooking recipes](../../2026-W52/pr-1478-feat-assets-display-plated-home-cooking/README.md) | Next: [#1503 feat(museum): add ordered city field trails and exhibits](../../2026-W52/pr-1503-feat-museum-add-ordered-city-field-trail/README.md)

## What this PR did

#### Summary
Adds PR 5 dev panel upgrades in dedicated modules so `DevPanel.tsx` changes stay minimal:

1. **Audio tab** (`src/client/world/dev/AudioTab.tsx`):
   - Shared `AudioBus` mixer controls (master volume slider, master/music/SFX mute toggles, AudioContext unlock button + live state).
   - Procedural Web Audio SFX test board using existing `worldSounds.ts` and `coldSounds.ts` exports.
2. **Net tab upgrades** (`src/client/world/dev/NetExtras.tsx`, `src/client/net/devNetLog.ts`):
   - Message payload/type search filter.
   - Pause stream toggle (freezes displayed snapshot while counting incoming/outgoing frames).
   - Clear log button wired to new `clearNetLog()` helper (+ unit test).
   - Copy full filtered log JSON button.
3. **Player extras** (`src/client/world/dev/PlayerExtras.tsx`):
   - Direct coin set input (`onCoins(target - current)`).
   - Live cold energy slider (`0–100%`) wired to `coldDesk.onDebugSetEnergy`.
   - Safely guarded test triggers for `daydazeStepOut(5)`, `daydazeKnockWalker(9)`, and `daydazeReact("trip-fall")` (with `react("trip-fall")` fallback).
   - Two-click save tools: Reset onboarding (`onboarded: false`) and Wipe save (`localStorage.removeItem(SAVE_KEY)`).
4. **Command palette** (`src/client/world/dev/CommandPalette.tsx`, `commandSearch.ts`, `commandSearch.test.ts`):
   - Fuzzy/substring command palette triggered by `Ctrl+K` / `Cmd+K` or header search icon when the dev panel is open.
   - Searches rooms (`ROOMS`), city spots (`BUILDINGS`), minigames (`MINIGAME_IDS`), club nights (`CLUB_NIGHTS`), dev events (`DEV_EVENTS` + `dance-off`), tabs, and panel actions.
5. **Panel opacity slider** (`store.ts`, `store.test.ts`, `devPanel.css`, `DevPanel.tsx`):
   - Persisted `opacity` pref (`0.4`–`1.0`) applied via `--dp-opacity` CSS custom property on `[data-dev-panel]`.

#### Test plan

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1538-feat-dev-panel-ux/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*

![friends-panel](friends-panel.jpg)

*friends-panel*

![peer-card](peer-card.jpg)

*peer-card*
