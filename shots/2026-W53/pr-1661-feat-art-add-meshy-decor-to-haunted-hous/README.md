# [#1661 feat(art): add Meshy decor to Haunted House](https://github.com/dpologdvinity/daydaze/pull/1661)

https://github.com/dpologdvinity/daydaze/pull/1661

Merged 2026-12-28 09:25 UTC as `f450301`. [All weeks](../../../README.md)

Issues: [#873](https://github.com/dpologdvinity/daydaze/issues/873), [#899](https://github.com/dpologdvinity/daydaze/issues/899)

Previous: [#1644 fix(avatar): keep natural lashes as before, release them, make bold, puppy and dark edge distinct](../../2026-W53/pr-1644-fix-avatar-keep-natural-lashes-as-before/README.md) | Next: [#1662 feat(wardrobe): a tidier dressing room: grouped, collapsible controls and compact chips](../../2026-W53/pr-1662-feat-wardrobe-a-tidier-dressing-room-gro/README.md)

## What this PR did

Adds the archived Meshy Hour of Ivy astronomer's clock (against the east end of the entry hall's cross wall, clear of the escape's doors, curtains, furniture slots and rug; its body blocks) and The Burnished Pair mirror transom (laid on its side on a new dark lintel over the cross wall's doorless gap, above head height) to the Haunted House. Placement lives in `src/game/events/hauntedSets.ts` (`HALL_CLOCK`, `HALL_GAP`, `MIRROR_TRANSOM`, tested); the clock's blocker is added to the room in `rooms.ts`. Zero new Meshy credits; vendored under `public/models/meshy/haunted-house/` with checksums in `art/haunted-house/README.md`; `docs/assets.md` and `credits.ts` updated together. Each model loads in its own `AssetSlot`. Clue visibility, pickup positions and door clearance are unchanged.

Closes [#899](https://github.com/dpologdvinity/daydaze/issues/899) (part of [#873](https://github.com/dpologdvinity/daydaze/issues/873)).

## Screenshots

![haunted-clock](haunted-clock.jpg)

*haunted-clock*

![haunted-house](haunted-house.jpg)

*haunted-house*

![haunted-transom](haunted-transom.jpg)

*haunted-transom*
