# [#1218 fix(ui): give smoking prompt buttons full row and stop repeating vending title](https://github.com/dpologdvinity/daydaze/pull/1218)

https://github.com/dpologdvinity/daydaze/pull/1218

Merged 2026-12-22 04:18 UTC as `d6be09b`. [All weeks](../../../README.md)

Issues: [#1064](https://github.com/dpologdvinity/daydaze/issues/1064)

Previous: [#1206 fix(ui): style mirror's Open Character Lab link and clear the tab bar](../../2026-W52/pr-1206-fix-ui-style-mirror-s-open-character-lab/README.md) | Next: [#1204 fix(rooms): brighten Glow Bowl shoe counter and wall on low tier](../../2026-W52/pr-1204-fix-rooms-brighten-glow-bowl-shoe-counte/README.md)

## What this PR did

Closes [#1064](https://github.com/dpologdvinity/daydaze/issues/1064)

#### Summary
- Move the spot label above `.game-row` in `src/client/city/SmokingPrompt.tsx` so the joint/vape action buttons get the full 320px panel width instead of wrapping one word per line.
- Change `Vending machine · {coins} coins` to `{coins} coins` in `src/client/vending/VendingMenu.tsx` so it doesn't repeat the Panel title.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1218-fix-smoking-vending-ui/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**vending-menu**

| Before | After |
| --- | --- |
| <a href="vending-menu-before.jpg"><img src="vending-menu-before.jpg" width="320" alt="vending-menu"></a> | <a href="vending-menu.jpg"><img src="vending-menu.jpg" width="320" alt="vending-menu"></a> |
