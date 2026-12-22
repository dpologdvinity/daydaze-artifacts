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