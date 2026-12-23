# [#1385 feat(city): pedestrians keep daily schedules](https://github.com/dpologdvinity/daydaze/pull/1385)

https://github.com/dpologdvinity/daydaze/pull/1385

Merged 2026-12-23 18:03 UTC as `303cb1f`. [All weeks](../../../README.md)

Issues: [#224](https://github.com/dpologdvinity/daydaze/issues/224)

Previous: [#1387 feat(rooms): add adult-only private home grow hobby](../../2026-W52/pr-1387-feat-rooms-add-adult-only-private-home-g/README.md) | Next: [#1389 feat(city): add timed smuggling courier contracts](../../2026-W52/pr-1389-feat-city-add-timed-smuggling-courier-co/README.md)

## What this PR did

Closes [#224](https://github.com/dpologdvinity/daydaze/issues/224). The city clock drives commuter and nightlife activity, bus rider frequency, outdoor vendor hours, and staffed shop services. Players can still explore venues, use the wardrobe catalog, and complete current activities after closing. Off-duty food trucks no longer block traffic. Rush-hour commuters carry briefcases and the bus uses proximity-based engine and door audio; higher-quality replacement audio is tracked in [#1394](https://github.com/dpologdvinity/daydaze/issues/1394).

Two newly sourced transit fixtures (fare kiosks and ticket terminals) have full-detail models close to the player and lower-detail variants at a distance. Their source archives, along with the commuter briefcase source, are preserved in [original-assets/transit](https://github.com/dpologdvinity/daydaze/tree/original-assets/transit). Both new models are credited in the asset ledger and in-game credits.

Design: `docs/specs/2026-12-23-daily-street-schedules.md`.

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**cook-off-invite**

| Before | After |
| --- | --- |
| <a href="cook-off-invite-before.jpg"><img src="cook-off-invite-before.jpg" width="320" alt="cook-off-invite"></a> | <a href="cook-off-invite.jpg"><img src="cook-off-invite.jpg" width="320" alt="cook-off-invite"></a> |

**spot-patisserie**

| Before | After |
| --- | --- |
| <a href="spot-patisserie-before.jpg"><img src="spot-patisserie-before.jpg" width="320" alt="spot-patisserie"></a> | <a href="spot-patisserie.jpg"><img src="spot-patisserie.jpg" width="320" alt="spot-patisserie"></a> |

![transit-kiosk-close](transit-kiosk-close.jpg)

*transit-kiosk-close*

![transit-terminal-close](transit-terminal-close.jpg)

*transit-terminal-close*

**weed-shop-panel**

| Before | After |
| --- | --- |
| <a href="weed-shop-panel-before.jpg"><img src="weed-shop-panel-before.jpg" width="320" alt="weed-shop-panel"></a> | <a href="weed-shop-panel.jpg"><img src="weed-shop-panel.jpg" width="320" alt="weed-shop-panel"></a> |
