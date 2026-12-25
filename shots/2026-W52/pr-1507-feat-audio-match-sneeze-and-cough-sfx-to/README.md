# [#1507 feat(audio): match sneeze and cough SFX to female/male characters](https://github.com/dpologdvinity/daydaze/pull/1507)

https://github.com/dpologdvinity/daydaze/pull/1507

Merged 2026-12-25 21:45 UTC as `d80731a`. [All weeks](../../../README.md)

Previous: [#1498 feat(photos): add city photography assignments and framed prints](../../2026-W52/pr-1498-feat-photos-add-city-photography-assignm/README.md) | Next: [#1512 fix(avatar): keep hair GLBs under the Workers 25 MiB asset limit](../../2026-W52/pr-1512-fix-avatar-keep-hair-glbs-under-the-work/README.md)

## What this PR did

Adds 3 CC0/CC-BY female cold recordings (`sneeze-f-b.ogg`, `cough-mild-f.ogg`, `cough-severe-f.ogg`, 39 KB total), splits `playSneeze` and `playCough` into male/female pools, and passes `female` from every caller (`App.tsx`, `Pedestrians.tsx`, `QueueCrowd.tsx`, `DevPanel.tsx` via `coldDesk.isFemale`). Credits added in `docs/assets.md` and `src/game/credits.ts`, author names added to `cspell-words.txt`.

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1507-feat-voiced-cold-sfx/README.md)

## Screenshots

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |
