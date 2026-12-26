# [#1550 fix(save): reconcile concurrent farm and garden harvests with receipts](https://github.com/dpologdvinity/daydaze/pull/1550)

https://github.com/dpologdvinity/daydaze/pull/1550

Merged 2026-12-26 10:03 UTC as `c13ac07`. [All weeks](../../../README.md)

Issues: [#1424](https://github.com/dpologdvinity/daydaze/issues/1424)

Previous: [#1539 feat(city): let venue staff, room crowds and queues catch, sneeze and cough colds](../../2026-W52/pr-1539-feat-city-let-venue-staff-room-crowds-an/README.md) | Next: [#1548 test(client): import a GLB with an embedded texture in the character lab](../../2026-W52/pr-1548-test-client-import-a-glb-with-an-embedde/README.md)

## What this PR did

Concurrent same-player saves kept crop mastery but let ordinary plots, groceries and produce fall to last-writer. Each harvest now leaves a receipt keyed by its planting (plot + planted time), kept in `farm.harvests` / `garden.harvests` (newest 32, validated on load). `mergeCropRecords` (used by tab adoption, cloud load, upload and the server) now:
- pays each unseen receipt's yield into groceries/produce once and clears the harvested plot;
- converges two harvests of the same planting on the larger yield (no double reward, order independent);
- adopts a planting or watering the other side saw, unless it is already harvested or older than a settled receipt;
- treats anything at or below a full ledger's oldest receipt as settled, so old devices cannot replay.

Fired-pot identity from the [#1408](https://github.com/dpologdvinity/daydaze/issues/1408) comment is not in this PR; it already has its own receipt checkpoints.

## Screenshots

**menu-ladders**

| Before | After |
| --- | --- |
| <a href="menu-ladders-before.jpg"><img src="menu-ladders-before.jpg" width="320" alt="menu-ladders"></a> | <a href="menu-ladders.jpg"><img src="menu-ladders.jpg" width="320" alt="menu-ladders"></a> |

**rank-up**

| Before | After |
| --- | --- |
| <a href="rank-up-before.jpg"><img src="rank-up-before.jpg" width="320" alt="rank-up"></a> | <a href="rank-up.jpg"><img src="rank-up.jpg" width="320" alt="rank-up"></a> |
