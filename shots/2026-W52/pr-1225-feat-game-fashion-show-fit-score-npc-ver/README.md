# [#1225 feat(game): fashion show fit score, NPC verdict and fit-check prize](https://github.com/dpologdvinity/daydaze/pull/1225)

https://github.com/dpologdvinity/daydaze/pull/1225

Merged 2026-12-22 08:24 UTC as `38f9e08`. [All weeks](../../../README.md)

Issues: [#855](https://github.com/dpologdvinity/daydaze/issues/855)

Previous: [#1219 feat(avatar): eight more face sliders (width, lip corners, lips, eyes, forehead, cheeks)](../../2026-W52/pr-1219-feat-avatar-eight-more-face-sliders-widt/README.md) | Next: [#1242 feat(avatar): allow any RGB color for eyeliner and eyelashes](../../2026-W52/pr-1242-feat-avatar-allow-any-rgb-color-for-eyel/README.md)

## What this PR did

Closes [#855](https://github.com/dpologdvinity/daydaze/issues/855)

Stacked on [#1224](https://github.com/dpologdvinity/daydaze/issues/1224) (`feat/fashion-show-themes`).

#### Summary
- Add `Verdict`, `fitScore(verdict, match, judges)` (50 crowd / 35 theme / 15 timing with three-voter floor), and deterministic 7-voter `npcVerdict(match, judges, seed)` to `src/game/fashionShow.ts`.
- Add `"fit-check"` to `PRIZE_GAMES` and `PRIZE_TABLES` (`label: "Fit check"`, `room: "catwalk"`, `grades: [85, 70, 55]`, `format: String`).
- Add `"fit-check": "fame"` to `GAME_LADDERS` (`src/game/progression/activities.ts`) and `GAME_LADDER` (`src/game/contracts.ts`).
- Skip Fame XP payout for `fit-check` in `applyScore` (`server/src/progressCore.ts`) while still recording the personal best and daily challenge.
- Add unit tests in `src/game/fashionShow.test.ts`, `src/game/prizes.test.ts`, and `server/src/progressCore.test.ts`.

#### Summary by Sourcery

Add fit-check scoring and prizes while withholding Fame XP for its client-computed results.

New Features:
- Add fit-check scoring based on audience verdicts, theme match and judge timing, with deterministic NPC votes for offline scoring.
- Add Fit check as a catwalk prize game with S/A/B thresholds of 85/70/55 and Fame progression classification.

Enhancements:
- Record fit-check personal bests and daily challenge progress without awarding Fame XP.

Tests:
- Add coverage for fit-check scoring, deterministic NPC verdicts, prize grading and server-side XP handling.

## Screenshots

**menu-ladders**

| Before | After |
| --- | --- |
| <a href="menu-ladders-before.jpg"><img src="menu-ladders-before.jpg" width="320" alt="menu-ladders"></a> | <a href="menu-ladders.jpg"><img src="menu-ladders.jpg" width="320" alt="menu-ladders"></a> |

**prize-card**

| Before | After |
| --- | --- |
| <a href="prize-card-before.jpg"><img src="prize-card-before.jpg" width="320" alt="prize-card"></a> | <a href="prize-card.jpg"><img src="prize-card.jpg" width="320" alt="prize-card"></a> |

**rank-up**

| Before | After |
| --- | --- |
| <a href="rank-up-before.jpg"><img src="rank-up-before.jpg" width="320" alt="rank-up"></a> | <a href="rank-up.jpg"><img src="rank-up.jpg" width="320" alt="rank-up"></a> |
