# [#1454 fix(net): version account progress responses across endpoint writes](https://github.com/dpologdvinity/daydaze/pull/1454)

https://github.com/dpologdvinity/daydaze/pull/1454

Merged 2026-12-24 08:05 UTC as `8de96d5`. [All weeks](../../../README.md)

Issues: [#1425](https://github.com/dpologdvinity/daydaze/issues/1425)

Previous: [#1483 feat(audio): play a recorded shop checkout cue](../../2026-W52/pr-1483-feat-audio-play-a-recorded-shop-checkout/README.md) | Next: [#1416 feat(physics): add solid collisions, climbing, multi-tier cars, and auto-sit](../../2026-W52/pr-1416-feat-physics-add-solid-collisions-climbi/README.md)

## What this PR did

Closes [#1425](https://github.com/dpologdvinity/daydaze/issues/1425)

Adds the committed `progress.rev` integer from the D1 `progress` row to all `/api/progress*` JSON replies and as `X-Daydaze-Progress-Rev` on `GET /api/save` and `PUT /api/save` (leaving `SaveV1` schema untouched), so clients adopt only the newest server revision for the active account regardless of server write ordering or delayed HTTP replies.

##### Changes
- `server/src/progressStore.ts`: `updateProgress` returns `rev` (`from.rev` on no-op, `from.rev + 1` on commit); added `persistAccountSaveWithRev` returning `{ save, rev }` (with `persistAccountSave` wrapping it).
- `server/src/worker/index.ts`: include `rev` in `progressBody` across all progress endpoints and set `X-Daydaze-Progress-Rev` on `GET /api/save` and `PUT /api/save`.
- `src/net/progress.ts`: add optional `rev?: number` to `ServerProgress`, export `PROGRESS_REV_HEADER` and `parseProgressRev`, and reject invalid `rev` values in `parseProgress`.
- `src/net/client/api.ts`: read and validate `X-Daydaze-Progress-Rev` into optional `progressRev?: number` on `ApiResult` ok responses.
- `src/net/client/progressSync.ts`: add pure `createProgressRevisionGate()` (adopts `rev >= newestRev`, rejects older revisions, blocks unversioned regressions once versioned, resets on account switch).
- `src/client/net/progress.ts`, `src/client/net/cloudSave.ts`, `src/client/net/account.ts`: enforce the shared revision gate across progress writes, `reportTitle`, save `GET`/`PUT`, signup, login, and logout.
- Tests: `server/src/progressStore.test.ts`, `src/net/progress.test.ts`, `src/net/client/api.test.ts`, `src/net/client/progressSync.test.ts`.

##### Verification
- `prettier --write` clean on all 12 touched files
- `ESLINT_NO_TYPES=1 eslint` 0 errors / 0 warnings on all 12 touched files
- `node --experimental-strip-types --test src/net/progress.test.ts src/net/client/api.test.ts src/net/client/progressSync.test.ts server/src/progressStore.test.ts`: 61/61 passed

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1454-fix-progress-revision-1425/README.md)

## Screenshots

![friends-panel](friends-panel.jpg)

*friends-panel*

![peer-card](peer-card.jpg)

*peer-card*

![weekly-board](weekly-board.jpg)

*weekly-board*
