# [#1613 feat(city): add upcoming rotating car meet schedule board](https://github.com/dpologdvinity/daydaze/pull/1613)

https://github.com/dpologdvinity/daydaze/pull/1613

Merged 2026-12-27 21:50 UTC as `e3b96ee`. [All weeks](../../../README.md)

Issues: [#1492](https://github.com/dpologdvinity/daydaze/issues/1492)

Previous: [#1614 feat(garden): display arranged bouquets in placed apartment vases](../../2026-W52/pr-1614-feat-garden-display-arranged-bouquets-in/README.md) | Next: [#1608 fix(avatar): bring far twins of locs, box braids and braided crown curls within far-hair budget](../../2026-W52/pr-1608-fix-avatar-bring-far-twins-of-locs-box-b/README.md)

## What this PR did

Refs [#1492](https://github.com/dpologdvinity/daydaze/issues/1492)

#### Summary
- Add pure `upcomingMeets(now, count, journal?)` helper in `src/game/city/carMeets.ts` returning upcoming rotating meet slots with `starts`, `ends`, `stationId`, `stationName`, `theme`, and `attended` status.
- Upgrade `CarMeetPanel.tsx` and `carMeet.css` to display a 4-slot meet schedule board (current live slot + next 3 upcoming slots) showing station, theme, time window, countdown, and attended status using existing UI kit components (`Panel`, `Button`, `Chip`) and design tokens.
- Keep existing `recordCarMeet`, `mergeCarMeetJournal`, and guest XP behavior unchanged (authoritative online Fame stays deferred until PR [#1605](https://github.com/dpologdvinity/daydaze/issues/1605) merges).
- Add unit tests in `src/game/city/carMeets.test.ts` covering `count <= 0`/non-finite inputs, rotation boundaries, station/theme wrap-around, and journal attendance markers.

#### Verification
- `node --experimental-strip-types --test src/game/city/carMeets.test.ts` (8/8 pass)
- `npx prettier --write src/game/city/carMeets.ts src/game/city/carMeets.test.ts src/client/city/CarMeetPanel.tsx src/client/city/carMeet.css`
- `npx eslint src/game/city/carMeets.ts src/game/city/carMeets.test.ts src/client/city/CarMeetPanel.tsx` (0 errors, 0 warnings)
- `npm run lint:deps` (0 violations)

Shots: auto

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1613-feat-car-meet-board-1492/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
