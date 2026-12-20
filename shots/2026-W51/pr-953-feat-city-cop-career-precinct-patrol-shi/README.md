# [#953 feat(city): cop career: Precinct patrol shift, Police ranks, Street XP](https://github.com/dpologdvinity/daydaze/pull/953)

https://github.com/dpologdvinity/daydaze/pull/953

Merged 2026-12-20 06:12 UTC as `451ecdb`. [All weeks](../../../README.md)

Issues: [#400](https://github.com/dpologdvinity/daydaze/issues/400)

Previous: [#869 fix(city): give each storefront bay its own shop interior photo](../../2026-W51/pr-869-fix-city-give-each-storefront-bay-its-ow/README.md) | Next: [#862 feat(events): game-show night with a buzzer-and-wheel round](../../2026-W51/pr-862-feat-events-game-show-night-with-a-buzze/README.md)

## What this PR did

Refs [#400](https://github.com/dpologdvinity/daydaze/issues/400). Adds the owner-approved first slice of the Police career: a standalone Precinct, eight-call nonviolent patrol shifts, five Police ranks, and Street XP. Supersedes [#852](https://github.com/dpologdvinity/daydaze/issues/852). Chases, open-city patrol and wanted-level interactions remain in [#400](https://github.com/dpologdvinity/daydaze/issues/400).

Repairs the failing checks by regenerating city infill around the new Precinct and using a supported NPC skin color. Window-ivy placement checks now handle ivy below 0.5 m on recessed facades. Patrol slips show Street XP, and consecutive patrols enforce a 10-second break. Worker support must ship before the client; shared paid-shift retry/idempotency limits are tracked in [#960](https://github.com/dpologdvinity/daydaze/issues/960).

## Screenshots

**careers-menu**

| Before | After |
| --- | --- |
| <a href="careers-menu-before.jpg"><img src="careers-menu-before.jpg" width="320" alt="careers-menu"></a> | <a href="careers-menu.jpg"><img src="careers-menu.jpg" width="320" alt="careers-menu"></a> |

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**hud-city**

| Before | After |
| --- | --- |
| <a href="hud-city-before.jpg"><img src="hud-city-before.jpg" width="320" alt="hud-city"></a> | <a href="hud-city.jpg"><img src="hud-city.jpg" width="320" alt="hud-city"></a> |

![menu-ladders](menu-ladders.jpg)

*menu-ladders*

![precinct](precinct.jpg)

*precinct*

**prize-card**

| Before | After |
| --- | --- |
| <a href="prize-card-before.jpg"><img src="prize-card-before.jpg" width="320" alt="prize-card"></a> | <a href="prize-card.jpg"><img src="prize-card.jpg" width="320" alt="prize-card"></a> |
