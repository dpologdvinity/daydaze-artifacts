# [#1539 feat(city): let venue staff, room crowds and queues catch, sneeze and cough colds](https://github.com/dpologdvinity/daydaze/pull/1539)

https://github.com/dpologdvinity/daydaze/pull/1539

Merged 2026-12-26 09:15 UTC as `237d0a8`. [All weeks](../../../README.md)

Issues: [#1531](https://github.com/dpologdvinity/daydaze/issues/1531)

Previous: [#1541 fix(ui): use kit Button in car meet panel](../../2026-W52/pr-1541-fix-ui-use-kit-button-in-car-meet-panel/README.md) | Next: [#1550 fix(save): reconcile concurrent farm and garden harvests with receipts](../../2026-W52/pr-1550-fix-save-reconcile-concurrent-farm-and-g/README.md)

## What this PR did

Owner: every NPC should be able to catch the cold, and NPCs should cough. Only street walkers and club-queue bystanders joined the cold sim before.

- New `ColdNpc` (src/client/world/ColdNpc.tsx), mounted by every `TalkingNpc` (venue staff, named NPCs) and `CrowdFigure` (room crowds): reads her live world position each frame (no allocation), registers her in the cold sim, and lets a sick NPC sneeze **or cough** on a nearby player, with masks and elbow covers, indoor droplets.
- Queue bystanders gain coughs and masks via the shared `npcSneezeOrCough`; street walkers use the shared `npcCoughsInstead` rule.
- Dev "heal nearest" and the reach overlay now include every registered NPC.
- Pure rules `npcSneezeDue`, `npcSneezeCooldown`, `npcCoughsInstead` are test-first in src/game/cold.ts.

Not in this PR: the speedway crowd, city flash-mob dancers and the far instanced crowd, and idle movement for every NPC (rest of [#1531](https://github.com/dpologdvinity/daydaze/issues/1531)).

## Screenshots

**city-boardwalk-crowd**

| Before | After |
| --- | --- |
| <a href="city-boardwalk-crowd-before.jpg"><img src="city-boardwalk-crowd-before.jpg" width="320" alt="city-boardwalk-crowd"></a> | <a href="city-boardwalk-crowd.jpg"><img src="city-boardwalk-crowd.jpg" width="320" alt="city-boardwalk-crowd"></a> |

**city-day**

| Before | After |
| --- | --- |
| <a href="city-day-before.jpg"><img src="city-day-before.jpg" width="320" alt="city-day"></a> | <a href="city-day.jpg"><img src="city-day.jpg" width="320" alt="city-day"></a> |

**city-walk-in-karaoke**

| Before | After |
| --- | --- |
| <a href="city-walk-in-karaoke-before.jpg"><img src="city-walk-in-karaoke-before.jpg" width="320" alt="city-walk-in-karaoke"></a> | <a href="city-walk-in-karaoke.jpg"><img src="city-walk-in-karaoke.jpg" width="320" alt="city-walk-in-karaoke"></a> |

**crowd-queue**

| Before | After |
| --- | --- |
| <a href="crowd-queue-before.jpg"><img src="crowd-queue-before.jpg" width="320" alt="crowd-queue"></a> | <a href="crowd-queue.jpg"><img src="crowd-queue.jpg" width="320" alt="crowd-queue"></a> |

**npc-returning**

| Before | After |
| --- | --- |
| <a href="npc-returning-before.jpg"><img src="npc-returning-before.jpg" width="320" alt="npc-returning"></a> | <a href="npc-returning.jpg"><img src="npc-returning.jpg" width="320" alt="npc-returning"></a> |
