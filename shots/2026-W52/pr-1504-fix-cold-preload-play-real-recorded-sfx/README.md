# [#1504 fix(cold): preload/play real recorded SFX and fix Sick nearest NPC + labels](https://github.com/dpologdvinity/daydaze/pull/1504)

https://github.com/dpologdvinity/daydaze/pull/1504

Merged 2026-12-25 16:59 UTC as `22e58c9`. [All weeks](../../../README.md)

Previous: [#1509 feat(city): add rotating car meets and parked-car check-ins](../../2026-W52/pr-1509-feat-city-add-rotating-car-meets-and-par/README.md) | Next: [#1499 feat(city): add rooftop telescope and sky journal](../../2026-W52/pr-1499-feat-city-add-rooftop-telescope-and-sky/README.md)

## What this PR did

Fixes two issues:\n1. **Old synthetic SFX playing:** exports `COLD_SOUND_IDS` / `preloadColdSounds()` (called from `App.tsx`) and routes uncached browser plays through `playSoundFile()` instead of falling back to the old synthesized puff/burst sounds.\n2. **`Sick nearest NPC` & `COLD` labels:** registers nearby standing `QueueCrowd` bystanders in `mountedBystanders`, searches both walkers and standing bystanders in `infectNearestNpc()`, updates walker positions with fleeing offsets (`outX, outZ`), uses monotonic `forceNearestNpcSickAt` + `forcedSickNpcId`, guarantees a real uncovered sneeze on the forced target, and renders floating `COLD` labels above sick queue bystanders when `showColdLabels` is enabled.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1504-fix-cold-sfx-and-sick-npc/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
