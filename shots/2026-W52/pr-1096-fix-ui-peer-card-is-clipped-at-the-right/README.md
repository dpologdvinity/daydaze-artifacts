# [#1096 fix(ui): peer card is clipped at the right edge of a 1280px viewport](https://github.com/dpologdvinity/daydaze/pull/1096)

https://github.com/dpologdvinity/daydaze/pull/1096

Merged 2026-12-21 05:52 UTC as `cf2bd58`. [All weeks](../../../README.md)

Issues: [#1089](https://github.com/dpologdvinity/daydaze/issues/1089)

Previous: [#1099 fix(city): pin the clock in the dev panel storm skip test](../../2026-W52/pr-1099-fix-city-pin-the-clock-in-the-dev-panel/README.md) | Next: [#1076 fix(city): keep spot shots clear of corner street-name poles and street props](../../2026-W52/pr-1076-fix-city-keep-spot-shots-clear-of-corner/README.md)

## What this PR did

Wraps the peer card's button rows and lets buttons shrink, so long labels and the emote row stay inside the card.

Refs [#1089](https://github.com/dpologdvinity/daydaze/issues/1089) (cause inferred from CSS; verifying with the `peer-card` shot).

#### Summary by Sourcery

Bug Fixes:
- Keep the peer card’s do-together button row within the card by allowing it to wrap, preventing clipping at the viewport edge.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1096-fix-peer-card-clip/README.md)

## Screenshots

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |
