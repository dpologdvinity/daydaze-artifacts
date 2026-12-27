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