# [#1535 feat(dev): add go history, bookmarks, share URL, timescale & schedule controls](https://github.com/dpologdvinity/daydaze/pull/1535)

https://github.com/dpologdvinity/daydaze/pull/1535

Merged 2026-12-26 06:11 UTC as `ac990a3`. [All weeks](../../../README.md)

Previous: [#1495 feat(city): give NPCs daily routines and personal space](../../2026-W52/pr-1495-feat-city-give-npcs-daily-routines-and-p/README.md) | Next: [#1534 feat(dev): add render diagnostics, sparkline, fog, shadows & DPR controls](../../2026-W52/pr-1534-feat-dev-add-render-diagnostics-sparklin/README.md)

## What this PR did

#### Summary
Adds PR 2 Go / World controls to the dev panel:
- **`src/client/world/dev/goHistory.ts` & `goHistory.test.ts`**: Pure, validated `localStorage` helpers for recent jumps (max 8, deduplicated, newest first), named bookmarks (add/remove/parse safely), shareable URL builder (`?room=&at=&yaw=&time=&weather=&cam=&timescale=&date=`), time scale clamping, hour formatting, and ISO date validation.
- **`src/client/world/dev/GoExtras.tsx`**: UI for recent jumps chips, bookmarks (save/jump/copy URL/delete), Share URL button, time scale slider (`0.1×`–`10×`) with presets + reset, season/date preview (`YYYY-MM-DD` + presets), and city schedule overrides (Farmers Market auto/open/closed, Band Shell live/pin seconds, El train freeze/speed).
- **Minimal dev-only hooks** (strictly gated by `import.meta.env?.DEV`, no-op in prod):
  - `src/client/timeScale.ts`: `getTimeScale` / `setDevTimeScale` / `subscribeTimeScale` (`TIME_SCALE` kept untouched).
  - `src/client/city/season.ts`: `setDevDate` / `getDevDate` / `subscribeDevDate`.
  - `src/client/city/FarmersMarket.tsx`: `setDevMarketOpen` / `getDevMarketOpen` / `subscribeDevMarket`.
  - `src/client/city/BandShell.tsx`: `setDevBandSeconds` / `getDevBandSeconds` / `subscribeDevBand`.
  - `src/client/city/elLayout.ts`: `setDevElSpeed` / `getDevElSpeed` / `setDevElFrozen` / `getDevElFrozen` / `subscribeDevEl`.
- **`src/client/world/dev/DevPanel.tsx`**: Minimal edit wiring `GoExtras` and recent jump recording into `GoSection`.

#### Test Plan
- `node --experimental-strip-types --test src/client/world/dev/goHistory.test.ts` (9/9 passed).
- Full lint/typecheck/build/browser checks will run in GitHub Actions.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1535-feat-dev-panel-go/README.md)

## Screenshots

![city-day](city-day.jpg)

*city-day*
