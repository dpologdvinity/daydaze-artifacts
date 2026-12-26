Concurrent same-player saves kept crop mastery but let ordinary plots, groceries and produce fall to last-writer. Each harvest now leaves a receipt keyed by its planting (plot + planted time), kept in `farm.harvests` / `garden.harvests` (newest 32, validated on load). `mergeCropRecords` (used by tab adoption, cloud load, upload and the server) now:
- pays each unseen receipt's yield into groceries/produce once and clears the harvested plot;
- converges two harvests of the same planting on the larger yield (no double reward, order independent);
- adopts a planting or watering the other side saw, unless it is already harvested or older than a settled receipt;
- treats anything at or below a full ledger's oldest receipt as settled, so old devices cannot replay.

Fired-pot identity from the [#1408](https://github.com/dpologdvinity/daydaze/issues/1408) comment is not in this PR; it already has its own receipt checkpoints.