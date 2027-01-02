# [#2580 feat(events): annual festival registry, clock, calendar and previews](https://github.com/dpologdvinity/daydaze/pull/2580)

https://github.com/dpologdvinity/daydaze/pull/2580

Merged 2027-01-02 11:54 UTC as `5f0bbab`. [All weeks](../../../README.md)

Issues: [#2370](https://github.com/dpologdvinity/daydaze/issues/2370)

Previous: [#2590 feat(city): give City Trust a circular medallion facade accent](../../2026-W53/pr-2590-feat-city-give-city-trust-a-circular-med/README.md) | Next: [#2613 feat(city): add physical secret clue chain and journal](../../2026-W53/pr-2613-feat-city-add-physical-secret-clue-chain/README.md)

## What this PR did

Implement [#2370](https://github.com/dpologdvinity/daydaze/issues/2370) following the approved annual festival spec (#2420). The typed registry contains all 40 planned festival definitions, 49 annual occurrences including quarterly repeats, and their existing venue candidates and reserved sessions. None are enabled before their individual content slices ship.

Civil dates use America/New_York, real midnight boundaries, deterministic DST gap/repeat handling and shared verified Chinese New Year anchors (2025–2035). Enabled live schedules and references filter tier, location, version and verified occurrence identity. Dev date/time previews are marked and use a separate schedule read path. The existing weekly, quick and derby clocks retain their behavior; a pure stage resolver provides the future hosted-session precedence contract.

The City map retains its weekly list and shows annual rows when available, with full local dates, session times and accessible countdowns. The existing dev Season/date control also previews a festival time and resets both pins. Calendar-dependent weather and dressings read the same shared server-adjusted date.

Closes [#2370](https://github.com/dpologdvinity/daydaze/issues/2370).

## Screenshots

![annual-festival-calendar](annual-festival-calendar.jpg)

*annual-festival-calendar*

**event-calendar**

| Before | After |
| --- | --- |
| <a href="event-calendar-before.jpg"><img src="event-calendar-before.jpg" width="320" alt="event-calendar"></a> | <a href="event-calendar.jpg"><img src="event-calendar.jpg" width="320" alt="event-calendar"></a> |
