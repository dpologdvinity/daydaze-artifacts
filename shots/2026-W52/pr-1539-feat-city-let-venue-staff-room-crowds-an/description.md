Owner: every NPC should be able to catch the cold, and NPCs should cough. Only street walkers and club-queue bystanders joined the cold sim before.

- New `ColdNpc` (src/client/world/ColdNpc.tsx), mounted by every `TalkingNpc` (venue staff, named NPCs) and `CrowdFigure` (room crowds): reads her live world position each frame (no allocation), registers her in the cold sim, and lets a sick NPC sneeze **or cough** on a nearby player, with masks and elbow covers, indoor droplets.
- Queue bystanders gain coughs and masks via the shared `npcSneezeOrCough`; street walkers use the shared `npcCoughsInstead` rule.
- Dev "heal nearest" and the reach overlay now include every registered NPC.
- Pure rules `npcSneezeDue`, `npcSneezeCooldown`, `npcCoughsInstead` are test-first in src/game/cold.ts.

Not in this PR: the speedway crowd, city flash-mob dancers and the far instanced crowd, and idle movement for every NPC (rest of [#1531](https://github.com/dpologdvinity/daydaze/issues/1531)).