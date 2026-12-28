# [#1654 feat(farm): add farmhand NPC with handwritten lines at Sunny Acres](https://github.com/dpologdvinity/daydaze/pull/1654)

https://github.com/dpologdvinity/daydaze/pull/1654

Merged 2026-12-28 08:12 UTC as `1f70988`. [All weeks](../../../README.md)

Issues: [#913](https://github.com/dpologdvinity/daydaze/issues/913)

Previous: [#1625 fix(avatar): rebuild slick-pony with full source geometry and matching root cap](../../2026-W53/pr-1625-fix-avatar-rebuild-slick-pony-with-full/README.md) | Next: [#1647 feat(ui): refine photo booth session edge cases and visual details](../../2026-W53/pr-1647-feat-ui-refine-photo-booth-session-edge/README.md)

## What this PR did

Closes [#913](https://github.com/dpologdvinity/daydaze/issues/913)

#### What
- Added handwritten dialogue bank `src/game/dialogue/farmhand.ts` (all 13+, venue-tagged to `farm`) with 10+ lines across `greeting-first`, `greeting-regular`, `tapped`, `idle`, `morning`, `afternoon`, `evening`, `weather`, and `goodbye` for first-visit tips and crop chatter.
- Registered `"farmhand"` in `ROLE_IDS` (`src/game/dialogue/types.ts`) and `LINE_BANKS` (`src/game/dialogue/index.ts`).
- Added `FARMHAND_POS` (`[6.8, 12.2]`) on the gravel apron beside the farm stand in `src/game/venues/outdoors/farm.ts`.
- Placed `TalkingNpc` (`Tess`, `role="farmhand"`, `greet={true}`, `context={{ venue: "farm" }}`) in `src/client/rooms/activities/Farm.tsx`.
- Added targeted tests in `src/game/dialogue/content.test.ts` and `src/game/venues/outdoors/farm.test.ts` verifying 10+ venue lines per required situation and that `FARMHAND_POS` is inside `BOUNDS` and clear of every blocker.

Shots: room=farm

Screenshots: [README.md](https://github.com/dpologdvinity/daydaze/tree/screenshots/1654-feat-farmhand-npc-913/README.md)

## Screenshots

![room-farm](room-farm.jpg)

*room-farm*
