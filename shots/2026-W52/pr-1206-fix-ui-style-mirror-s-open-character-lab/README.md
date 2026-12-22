# [#1206 fix(ui): style mirror's Open Character Lab link and clear the tab bar](https://github.com/dpologdvinity/daydaze/pull/1206)

https://github.com/dpologdvinity/daydaze/pull/1206

Merged 2026-12-22 04:00 UTC as `32a56de`. [All weeks](../../../README.md)

Issues: [#1133](https://github.com/dpologdvinity/daydaze/issues/1133)

Previous: [#1214 fix(city): drop resolved food-bistro-rue exception from KNOWN\_BLOCKED](../../2026-W52/pr-1214-fix-city-drop-resolved-food-bistro-rue-e/README.md) | Next: [#1218 fix(ui): give smoking prompt buttons full row and stop repeating vending title](../../2026-W52/pr-1218-fix-ui-give-smoking-prompt-buttons-full/README.md)

## What this PR did

Closes [#1133](https://github.com/dpologdvinity/daydaze/issues/1133)

#### Summary
- Add `a.chip` rule in `src/client/ui/styles/closet.css`:
  - `display: inline-block; margin-bottom: 10px;` so the pill claims its full box height and sits cleanly above `.mirror-tabs`.
  - `color: var(--champagne); text-decoration: none;` to match the dark mirror theme and other pills instead of browser-default blue underlined link text.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1206-fix-mirror-lab-link/README.md)

## Screenshots

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |
