# [#2357 feat(pottery): support a shelf of up to 8 pots](https://github.com/dpologdvinity/daydaze/pull/2357)

https://github.com/dpologdvinity/daydaze/pull/2357

Merged 2027-01-02 09:20 UTC as `8035203`. [All weeks](../../../README.md)

Issues: [#215](https://github.com/dpologdvinity/daydaze/issues/215), [#889](https://github.com/dpologdvinity/daydaze/issues/889)

Previous: [#2360 feat(avatar): add realistic fabric surfaces and secondary cloth motion](../../2026-W53/pr-2360-feat-avatar-add-realistic-fabric-surface/README.md) | Next: [#2418 feat(avatar): add full-quality Victorian Afro hairstyle](../../2026-W53/pr-2418-feat-avatar-add-full-quality-victorian-a/README.md)

## What this PR did

Closes [#889](https://github.com/dpologdvinity/daydaze/issues/889)
Part of [#215](https://github.com/dpologdvinity/daydaze/issues/215)

Slice 7 of the cozy loops: Clay Day now tracks a full apartment shelf of up to `SHELF_CAP = 8` pots, asks before replacing anything when full, and renders every saved pot on the apartment shelf.

##### Summary
- **`src/game/minigames/pottery.ts`**: added pure, non-mutating `addPotToShelf` (appends under `SHELF_CAP`, returns `null` when full) and `replacePotOnShelf` (removes the chosen slot and appends the newly fired pot last so `save.pottery` mirroring `pots.at(-1)` stays consistent; rejects non-integer / out-of-range indices). Kept `SHELF_CAP = 8`, `cleanPot`, and `cleanPots` intact; did not touch `src/game/save.ts` or `server/`.
- **`src/client/rooms/activities/pottery/session.ts` & `src/client/App.tsx`**: synced `pots: save.pots` alongside `saved: save.pottery`, switched `commit` to persist `(pots)` plus mirrored `pottery: pots.at(-1) ?? null`, added `"full"` phase with `pendingPot`, `replaceShelfPot`, and `skipPendingPot`. Firing still pays `award("pottery", score)` exactly once; replacing or skipping never double-pays or destroys an existing pot without an explicit tap.
- **`src/client/rooms/activities/Pottery.tsx`**: clears `pendingPot` on room unmount.
- **`src/client/rooms/activities/pottery/PotteryPanel.tsx` & `pottery.css`**: shows `Shelf: n/8` in idle/done/full states, keeps existing idle/throw/glaze/firing labels intact, and renders a full-shelf choice list with the incoming pot summary, a labeled `Replace slot N (...)` button for all 8 shelf pots, and `Don't keep this pot` (hiding `Leave the wheel` during `"full"` so the cancel action is unambiguous).
- **`src/client/rooms/home/Apartment.tsx`**: `PotteryShelf` now renders every pot in `pots` across 1 or 2 `wall-shelf` tiers between the back window curtain (`x = 0.0`) and poster (`x = 1.05`), flush to the brick wall (`z = -2.8`), scaled to `0.17` so widest bowls (`0.204 m`) fit inside the `0.22 m` slot spacing and tallest vases (`0.204 m`) clear the upper shelf. Publishes `data-pottery-piece` and `data-shelf-pots`.
- **`e2e/apartment-civic.spec.ts`**: asserts `data-shelf-pots="1"` alongside `data-pottery-piece="bowl"`.

##### Note on `potter.ts` `action-nothing-to-sell`
In [#939](https://github.com/dpologdvinity/daydaze/issues/939) (`94137d440`), `src/game/dialogue/potter.ts`'s `action-nothing-to-sell` bank was written with empty-shelf lines (e.g. `"Looks like your kiln shelf is empty right now."`, `"Empty hands today!"`) instead of full-shelf Gallery 44 nudges. Displaying those when the shelf has 8/8 pots would contradict the state, so `PotteryPanel.tsx` shows an accurate UI status nudge pointing to Gallery 44 instead, and `potter.ts` is left untouched for a separate dialogue follow-up.

##### Tests
- `src/game/minigames/pottery.test.ts`: `addPotToShelf` & `replacePotOnShelf` edge cases and immutability.
- `src/client/rooms/activities/pottery/session.test.ts`: firing under cap, firing when full (no overwrite, single award), `replaceShelfPot` (order + guards + no double-pay), `skipPendingPot`, `startPot` clearing `pendingPot`.
- `src/client/rooms/activities/pottery/PotteryPanel.test.ts`: shelf occupancy in idle/done, full-shelf prompt with all 8 Replace buttons and Gallery 44 guidance, `Don't keep this pot`, unrecognized glaze fallback.
- Targeted test run passed: **18/18** (`session.ts`: 100% lines/branches/funcs; all new/changed lines and branches in `pottery.ts` and `PotteryPanel.tsx` covered).

Shots: apartment

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/2357-feat-pottery-shelf-889/README.md)

## Screenshots

**apartment**

| Before | After |
| --- | --- |
| <a href="apartment-before.jpg"><img src="apartment-before.jpg" width="320" alt="apartment"></a> | <a href="apartment.jpg"><img src="apartment.jpg" width="320" alt="apartment"></a> |
